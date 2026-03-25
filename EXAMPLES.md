# Examples

A reference of prompts you can run with `ai "..."`.

---

## Linux & System

```bash
ai "show what's eating the most CPU right now"
ai "find all files modified in the last 24 hours in current dir"
ai "free up RAM without rebooting"
ai "which process is using port 8080"
ai "show failed systemd services"
ai "show disk usage by folder sorted by size"
ai "list all open network connections"
ai "monitor CPU and memory usage in real time"
ai "show last 50 lines of system journal"
ai "check if a service is enabled on boot"
ai "kill all processes matching a name"
ai "show current user's running processes"
ai "list all environment variables"
ai "find files larger than 500MB in home"
ai "what is my local IP address"
ai "show slow boot services"
ai "check all failed systemd units"
```

---

## Files & Navigation

```bash
ai "move all .png files from Downloads to Pictures"
ai "rename all .jpeg files to .jpg in current dir"
ai "delete all .log files older than 7 days"
ai "find all empty directories in current path"
ai "count lines of code in all .go files recursively"
ai "create a folder structure src/cmd src/internal src/api"
ai "compress a folder into a tar.gz"
ai "extract a tar.gz file here"
ai "find all files containing the word TODO recursively"
ai "show the 10 largest files in current directory"
ai "copy folder to remote server via scp"
ai "sync two folders with rsync"
```

---

## Docker

```bash
ai "list all running containers"
ai "list all stopped containers"
ai "exec into a running container named api"
ai "watch logs of container api filtering by ERROR"
ai "show resource usage of all running containers"
ai "stop and remove all containers"
ai "prune all unused images volumes and networks"
ai "build and tag current Dockerfile as myapp:latest"
ai "inspect the network of container api"
ai "show all docker volumes"
ai "run a postgres container with a password on port 5432"
ai "run a redis container on port 6379"
ai "show docker compose services status"
ai "restart a specific docker compose service"
ai "build and start docker compose in detached mode"
ai "show environment variables of a running container"
ai "copy a file from container to host"
```

---

## Git

```bash
ai "undo last commit but keep changes staged"
ai "show pretty one-line git log for last 10 commits"
ai "delete all local branches already merged into main"
ai "stash only unstaged changes"
ai "show what changed in last commit"
ai "list all tags sorted by date"
ai "create a branch and switch to it"
ai "cherry pick a commit from another branch"
ai "show git log as a graph"
ai "discard all unstaged changes"
ai "find which commit introduced a string in code"
ai "show all files changed between two branches"
ai "rename the current branch"
ai "amend last commit message"
```

---

## Go

```bash
ai "run all tests with race detector and verbose output"
ai "show a Go table-driven test skeleton for a function that returns error"
ai "generate a Makefile with build test lint and run targets for a Go project"
ai "how do I wrap an error with context in Go"
ai "scaffold a main.go with graceful shutdown using context"
ai "show idiomatic Go error handling pattern"
ai "how do I cancel a goroutine with context"
ai "show a Go interface for a user repository"
ai "what is errgroup and when to use it"
ai "how do I benchmark a function in Go"
ai "run golangci-lint on current project"
ai "tidy and verify go modules"
ai "build Go binary for linux amd64"
ai "show how to use sync.Once in Go"
ai "generate mocks for an interface using mockgen"
```

---

## gRPC & Protobuf

```bash
ai "generate Go code from all proto files using buf"
ai "scaffold a buf.yaml and buf.gen.yaml for a Go gRPC project"
ai "show a unary gRPC server implementation in Go"
ai "how do I add a unary interceptor for logging in Go gRPC"
ai "what is the difference between unary and server streaming gRPC"
ai "how do I handle deadlines in a gRPC client call"
ai "show a proto3 service definition for a user CRUD"
ai "how do I propagate metadata in gRPC Go"
ai "scaffold a gRPC client connection with TLS"
ai "how do I implement bidirectional streaming in gRPC Go"
```

---

## DDD & Hexagonal Architecture

```bash
ai "scaffold hexagonal folder structure for a Go project"
ai "what goes in the domain layer vs application layer"
ai "show a Go aggregate root example"
ai "show a Go value object with validation"
ai "show a domain event definition in Go"
ai "what is the difference between domain service and application service"
ai "show a repository interface following DDD in Go"
ai "how do I implement a use case in hexagonal architecture Go"
ai "explain bounded context with a practical example"
ai "how do I wire dependencies in hexagonal architecture without a framework"
```

---

## TDD

```bash
ai "show the red green refactor cycle for a simple Go function"
ai "write a failing test for a CreateUser use case in Go"
ai "how do I mock a repository interface in Go without a library"
ai "show a table-driven test with subtests in Go"
ai "how do I test an HTTP handler in Go"
ai "how do I test a gRPC server in Go"
ai "what is the arrange act assert pattern"
ai "how do I run only one test by name in Go"
ai "how do I check test coverage in Go"
ai "when should I use a mock vs a fake in tests"
```

---

## Neovim

```bash
ai "how do I add a custom keymap in lua for nvim"
ai "install gopls via mason in neovim"
ai "show how to configure conform.nvim for Go formatting on save"
ai "what plugin handles Go imports auto-sort in neovim"
ai "how do I open a floating terminal in neovim"
ai "how do I configure telescope to search hidden files"
ai "show how to add a filetype autocmd in lua"
ai "how do I disable a plugin conditionally in lazy.nvim"
ai "show how to add diagnostics signs in neovim lua"
ai "how do I split and navigate between windows in neovim"
ai "how do I configure LSP hover keybind in neovim"
ai "show a minimal lazy.nvim bootstrap snippet"
```

---

## Network & Security

```bash
ai "scan open ports on localhost"
ai "show all listening TCP ports with process names"
ai "test if a remote port is reachable"
ai "monitor network traffic on interface eth0"
ai "show current firewall rules"
ai "generate a self-signed TLS certificate"
ai "test an HTTP endpoint with curl including headers"
ai "show DNS resolution for a domain"
ai "trace network route to a host"
ai "show current network interfaces and IPs"
```

---

## Quick Answers

```bash
ai "what does errors.As do in Go"
ai "difference between pointer and value receiver in Go"
ai "what is a context in Go and when to use it"
ai "explain CAP theorem briefly"
ai "what is the difference between a port and an adapter in hexagonal"
ai "when should I use an aggregate vs an entity in DDD"
ai "what does SIGTERM vs SIGKILL mean"
ai "what is inode in linux"
ai "difference between CMD and ENTRYPOINT in Dockerfile"
ai "what does go generate do"
```

---

## Error Debugging

Paste any error directly:

```bash
ai "what does this error mean: signal: killed"
ai "what does this error mean: context deadline exceeded"
ai "what does this error mean: too many open files"
ai "what does this error mean: no space left on device"
ai "what does this error mean: bind: address already in use"
```
