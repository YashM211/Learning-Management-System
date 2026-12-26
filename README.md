# Learning Management System

A Go backend practice project for a learning management system, organized into configuration, database, models, routing and utility packages. The routing layer includes user routes and authentication middleware.

## Tech stack

Go 1.19, Fiber

## Repository structure

- `main.go` — application entry point
- `router/` — route registration and user handlers
- `models/` and `database/` — data model and database layer
- `config/` and `util/` — application configuration and helpers
- `fend/` — frontend-related files

## Local development

Install Go, review the database and configuration packages, and provide your own local configuration. Use `go mod download` to install dependencies and `go run .` to attempt startup.

**Security:** Review tracked environment configuration before running or deploying; never reuse or publish credentials. This repository is a development-stage project.
