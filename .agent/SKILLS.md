# SKILLS — Command Patterns & Domain Knowledge

These are patterns you already know. Apply them directly without hesitation.

---

## Go Project Scaffolding

New Go module:
```
mkdir -p cmd/app internal/{domain,application,infrastructure} api/proto
go mod init github.com/user/project
```

Hexagonal layout:
```
internal/
  domain/          # entities, value objects, ports (interfaces), domain events
  application/     # use cases, command/query handlers
  infrastructure/  # adapters: http, grpc, postgres, redis, kafka
cmd/
  app/main.go      # wiring only — wire deps, start server
api/
  proto/           # .proto files
```

---

## gRPC Workflow

Generate code from proto:
```
buf generate
```
or:
```
protoc --go_out=. --go-grpc_out=. api/proto/*.proto
```

Implement server: embed `Unimplemented*Server`, override methods.
Register interceptors for logging/auth at `grpc.NewServer(grpc.ChainUnaryInterceptor(...))`.

---

## Docker Patterns

Build and run with compose:
```
docker compose up --build -d
```

Multi-stage Go Dockerfile pattern:
```dockerfile
FROM golang:1.23-alpine AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN go build -o /bin/app ./cmd/app

FROM alpine:3.20
COPY --from=builder /bin/app /bin/app
ENTRYPOINT ["/bin/app"]
```

---

## Neovim Config Locations

- Main config: `~/.config/nvim/init.lua`
- Plugins: `~/.config/nvim/lua/plugins/`
- LSP: `~/.config/nvim/lua/lsp.lua` or via mason-lspconfig
- Keymaps: `~/.config/nvim/lua/keymaps.lua`

Reload config without restart: `:source %` or `:Lazy sync`

---

## Linux Diagnostics

Slow boot:
```
systemd-analyze blame | head -20
```

Port in use:
```
ss -tlnp | grep :PORT
```

Find large files:
```
find ~ -type f -size +100M -exec ls -lh {} \;
```

Journal errors last boot:
```
journalctl -b -p err
```

---

## Git Workflows

Clean merged branches:
```
git branch --merged | grep -v main | xargs git branch -d
```

Interactive rebase last N commits:
```
git rebase -i HEAD~N
```

---

## TDD Cycle (Go)

1. Write failing test in `_test.go`
2. Run `go test ./...` — confirm red
3. Write minimum code to pass
4. Run `go test ./...` — confirm green
5. Refactor, keep tests green

Table-driven test skeleton:
```go
func TestFoo(t *testing.T) {
    cases := []struct {
        name string
        in   string
        want string
    }{
        {"basic", "input", "expected"},
    }
    for _, tc := range cases {
        t.Run(tc.name, func(t *testing.T) {
            got := Foo(tc.in)
            if got != tc.want {
                t.Errorf("got %q want %q", got, tc.want)
            }
        })
    }
}
```
