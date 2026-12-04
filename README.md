# Snippetbox

A Go web application project for creating and managing text snippets.

## Overview
This repository follows a structured Go web-application layout, with application code under `cmd/` and frontend templates/assets under `ui/`.

## Technologies
- Go
- Go standard library and project dependencies declared in `go.mod`

## Requirements
- Go installed (check the version declared in `go.mod`).

    go version

## Setup and run
Clone the repository and enter its directory:

    git clone https://github.com/So-Prince/snippetbox.git
    cd snippetbox

Inspect the application entry point under `cmd/`, then run the relevant package. For example, if the entry point is in `cmd/web`:

    go run ./cmd/web

The exact run command depends on the packages currently present in `cmd/`.

## Development checks
    go test ./...
    go vet ./...
    go build ./...

## Engineering topics
- Go project organisation
- HTTP server development
- HTML templates and static assets
- Request handling and application structure

## Further documentation
As the implementation is completed, document supported routes, configuration, persistence, error handling, and test coverage here.

## Author
Prince Ofuru Solomon — [GitHub](https://github.com/So-Prince)

*Project documentation reflects the repository layout; verify the entry point and implemented features in source before deployment.*