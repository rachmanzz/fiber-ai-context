# Skill: Logging

## Overview
Structured, leveled logging using Uber's Zap logger with support for multiple output destinations (terminal, file, custom providers). Initialized in `cmd/server/main.go` after environment config is loaded.

## Required Dependencies
```bash
go get go.uber.org/zap
go get go.uber.org/zap/zapcore
go get gopkg.in/natefinch/lumberjack.v2
```

## Directory Structure
```
project-root/
├── pkg/
│   └── logging/
│       ├── logger.go           # Core logger implementation
│       ├── config.go           # Logger configuration
│       ├── level.go            # Log level definitions
│       ├── output.go           # Output destinations
│       ├── trace.go            # Trace ID middleware
│       └── request.go          # Request logging middleware
├── config/
│   └── log.go                  # Logging env configuration
└── cmd/
    └── server/
        └── main.go             # Logger initialization
```

## Core Implementation

### Logger Configuration (`config/log.go`)
```go
package config

type LogConfig struct {
	Level        string `env:"LEVEL" envDefault:"info"`
	Format       string `env:"FORMAT" envDefault:"json"`
	Output       string `env:"OUTPUT" envDefault:"stdout"`
	LogFile      string `env:"FILE" envDefault:"logs/app.log"`
	MaxSize      int    `env:"MAX_SIZE" envDefault:"100"`
	MaxBackups   int    `env:"MAX_BACKUPS" envDefault:"3"`
	MaxAge       int    `env:"MAX_AGE" envDefault:"30"`
	Compress     bool   `env:"COMPRESS" envDefault:"true"`
}

func (c LogConfig) IsJSON() bool {
	return c.Format == "json"
}

func (c LogConfig) IsFileOutput() bool {
	return c.Output == "file"
}
```

### Logger Implementation (`pkg/logging/logger.go`)
```go
package logging

import (
	"io"
	"os"
	"sync"

	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
	"gopkg.in/natefinch/lumberjack.v2"
)

var (
	Logger *zap.Logger
	Sugar  *zap.SugaredLogger
	once   sync.Once
)

type Config struct {
	Level      string
	Format     string
	Output     string
	LogFile    string
	MaxSize    int
	MaxBackups int
	MaxAge     int
	Compress   bool
}

func Initialize(cfg *Config) error {
	var err error
	once.Do(func() {
		err = initializeLogger(cfg)
	})
	return err
}

func initializeLogger(cfg *Config) error {
	level, err := parseLevel(cfg.Level)
	if err != nil {
		return err
	}

	encoder := createEncoder(cfg.Format)
	writer := createWriter(cfg)

	core := zapcore.NewCore(encoder, zapcore.AddSync(writer), level)

	Logger = zap.New(core,
		zap.AddCaller(),
		zap.AddCallerSkip(1),
		zap.AddStacktrace(zapcore.ErrorLevel),
	)
	Sugar = Logger.Sugar()

	return nil
}

func parseLevel(levelStr string) (zapcore.Level, error) {
	var level zapcore.Level
	if err := level.Set(levelStr); err != nil {
		return zapcore.InfoLevel, err
	}
	return level, nil
}

func createEncoder(format string) zapcore.Encoder {
	encoderConfig := zapcore.EncoderConfig{
		TimeKey:        "time",
		LevelKey:       "level",
		NameKey:        "logger",
		CallerKey:      "caller",
		FunctionKey:    zapcore.OmitKey,
		MessageKey:     "msg",
		StacktraceKey:  "stacktrace",
		LineEnding:     zapcore.DefaultLineEnding,
		EncodeLevel:    zapcore.LowercaseLevelEncoder,
		EncodeTime:     zapcore.ISO8601TimeEncoder,
		EncodeDuration: zapcore.SecondsDurationEncoder,
		EncodeCaller:   zapcore.ShortCallerEncoder,
	}

	if format == "text" || format == "console" {
		encoderConfig.EncodeLevel = zapcore.CapitalColorLevelEncoder
		return zapcore.NewConsoleEncoder(encoderConfig)
	}

	return zapcore.NewJSONEncoder(encoderConfig)
}

func createWriter(cfg *Config) io.Writer {
	switch cfg.Output {
	case "stderr":
		return os.Stderr
	case "file":
		return &lumberjack.Logger{
			Filename:   cfg.LogFile,
			MaxSize:    cfg.MaxSize,
			MaxBackups: cfg.MaxBackups,
			MaxAge:     cfg.MaxAge,
			Compress:   cfg.Compress,
		}
	default:
		return os.Stdout
	}
}

func Sync() error {
	if Logger != nil {
		return Logger.Sync()
	}
	return nil
}
```

### Log Level (`pkg/logging/level.go`)
```go
package logging

import "go.uber.org/zap/zapcore"

type Level = zapcore.Level

const (
	DebugLevel = zapcore.DebugLevel
	InfoLevel  = zapcore.InfoLevel
	WarnLevel  = zapcore.WarnLevel
	ErrorLevel = zapcore.ErrorLevel
)

var LevelStrings = map[string]Level{
	"debug": DebugLevel,
	"info":  InfoLevel,
	"warn":  WarnLevel,
	"error": ErrorLevel,
}
```

### Output Destinations (`pkg/logging/output.go`)
```go
package logging

import (
	"io"
	"os"
)

type MultiOutput struct {
	writers []io.Writer
}

func NewMultiOutput(writers ...io.Writer) *MultiOutput {
	return &MultiOutput{writers: writers}
}

func (m *MultiOutput) Write(p []byte) (n int, err error) {
	for _, w := range m.writers {
		n, err = w.Write(p)
		if err != nil {
			return
		}
	}
	return len(p), nil
}
```

## Initialization (`cmd/server/main.go`)
```go
package main

import (
	"context"
	"log"

	"project/config"
	"project/pkg/logging"
	"go.uber.org/zap"
)

func main() {
	// 1. Load environment config FIRST
	config.MustParse()

	// 2. Initialize logging AFTER env loaded
	cfg := &logging.Config{
		Level:      config.Config.Log.Level,
		Format:     config.Config.Log.Format,
		Output:     config.Config.Log.Output,
		LogFile:    config.Config.Log.LogFile,
		MaxSize:    config.Config.Log.MaxSize,
		MaxBackups: config.Config.Log.MaxBackups,
		MaxAge:     config.Config.Log.MaxAge,
		Compress:   config.Config.Log.Compress,
	}

	if err := logging.Initialize(cfg); err != nil {
		log.Fatalf("Failed to initialize logger: %v", err)
	}
	defer logging.Sync()

	logging.Info("application starting",
		zap.String("app", config.Config.App.Name),
		zap.String("env", config.Config.App.Env),
	)
}
```

## Trace ID Middleware (`pkg/logging/trace.go`)
```go
package logging

import (
	"context"
	"crypto/rand"
	"encoding/hex"

	"github.com/gofiber/fiber/v3"
	"go.uber.org/zap"
)

type contextKey string

const (
	TraceIDKey   contextKey = "trace_id"
	LoggerKey    contextKey = "logger"
	TraceIDHeader           = "X-Trace-ID"
)

func GenerateTraceID() string {
	bytes := make([]byte, 16)
	rand.Read(bytes)
	return hex.EncodeToString(bytes)
}

func TraceMiddleware() fiber.Handler {
	return func(c fiber.Ctx) error {
		traceID := c.Get(TraceIDHeader)
		if traceID == "" {
			traceID = GenerateTraceID()
		}

		ctx := context.WithValue(c.Context(), TraceIDKey, traceID)
		ctx = context.WithValue(ctx, LoggerKey, Logger.With(zap.String("trace_id", traceID)))
		c.SetContext(ctx)
		c.Set(TraceIDHeader, traceID)

		return c.Next()
	}
}

func GetTraceID(ctx context.Context) string {
	if traceID, ok := ctx.Value(TraceIDKey).(string); ok {
		return traceID
	}
	return ""
}

func GetLogger(ctx context.Context) *zap.Logger {
	if logger, ok := ctx.Value(LoggerKey).(*zap.Logger); ok {
		return logger
	}
	return Logger
}
```

## Request Logging Middleware (`pkg/logging/request.go`)
```go
package logging

import (
	"time"

	"github.com/gofiber/fiber/v3"
	"go.uber.org/zap"
)

func RequestLoggerMiddleware() fiber.Handler {
	return func(c fiber.Ctx) error {
		start := time.Now()
		logger := GetLogger(c.Context())

		logger.Debug("request started",
			zap.String("method", c.Method()),
			zap.String("path", c.Path()),
		)

		err := c.Next()
		duration := time.Since(start)
		status := c.Response().StatusCode()

		if err != nil {
			logger.Error("request failed",
				zap.String("method", c.Method()),
				zap.String("path", c.Path()),
				zap.Int("status", status),
				zap.Duration("duration", duration),
				zap.Error(err),
			)
			return err
		}

		logger.Info("request completed",
			zap.String("method", c.Method()),
			zap.String("path", c.Path()),
			zap.Int("status", status),
			zap.Duration("duration", duration),
		)

		return nil
	}
}
```

## Usage in Layers

### Handler (`internal/handler/user_handler.go`)
```go
package handler

import (
	"github.com/gofiber/fiber/v3"
	"go.uber.org/zap"

	"project/pkg/logging"
)

func (h *UserHandler) GetByID(c fiber.Ctx) error {
	ctx := c.Context()
	logger := logging.GetLogger(ctx)

	logger.Info("fetching user",
		zap.String("user_id", c.Params("id")),
	)

	user, err := h.userService.GetByID(ctx, c.Params("id"))
	if err != nil {
		logger.Error("failed to fetch user",
			zap.Error(err),
			zap.String("user_id", c.Params("id")),
		)
		return err
	}

	return c.JSON(user)
}
```

### Service (`internal/service/user_service.go`)
```go
package service

import (
	"context"
	"go.uber.org/zap"

	"project/pkg/logging"
)

func (s *UserService) GetByID(ctx context.Context, id string) (*domain.User, error) {
	logger := logging.GetLogger(ctx)

	logger.Debug("service: fetching user", zap.String("user_id", id))

	user, err := s.repo.FindByID(ctx, id)
	if err != nil {
		logger.Error("service: database error",
			zap.Error(err),
			zap.String("operation", "FindByID"),
		)
		return nil, err
	}

	return user, nil
}
```

## Environment Configuration
```bash
# development
LOG_LEVEL=debug
LOG_FORMAT=text
LOG_OUTPUT=stdout

# production
LOG_LEVEL=info
LOG_FORMAT=json
LOG_OUTPUT=file
LOG_FILE=logs/app.log
LOG_MAX_SIZE=100
LOG_MAX_BACKUPS=10
LOG_MAX_AGE=30
LOG_COMPRESS=true
```

## Best Practices
- Initialize logging right after config load, before anything else
- Use `GetLogger(ctx)` instead of global `Logger` when context is available
- Include `trace_id` in all log entries via middleware
- Use structured fields (`zap.String`, `zap.Int`, `zap.Error`) instead of `fmt.Sprintf`
- Error logs must include `zap.Error(err)`
- Register middlewares in order: recover -> trace -> request logger -> others

## Related Skills
- fiber (web framework)
- sqlc (database queries)
- tern (migrations)
