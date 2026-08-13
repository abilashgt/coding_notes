# Go Environment Variables

`GOROOT` and `GOPATH` are Go environment variables with different purposes.

| Variable | Purpose | Typical location |
|---|---|---|
| `GOROOT` | Location of the Go SDK and compiler | `/usr/local/go` |
| `GOPATH` | Workspace, module cache, and installed binaries | `~/go` |

## GOROOT

`GOROOT` points to Go's installation directory. It contains the Go compiler, standard library, and Go tools.

Usually, you should not set it manually. Check it with:

```bash
go env GOROOT
```

## GOPATH

`GOPATH` is used for the downloaded module cache and installed command-line tools.

Important locations include:

- `$GOPATH/pkg/mod` — downloaded module cache
- `$GOPATH/bin` — installed Go command-line tools
- `$GOPATH/src` — older, pre-module workspace convention

Check it with:

```bash
go env GOPATH
```

Install a tool with:

```bash
go install golang.org/x/tools/gopls@latest
```

The binary is typically placed in:

```bash
$(go env GOPATH)/bin
```

## Inspecting Go environment settings

Show all Go environment variables:

```bash
go env
```

Show the documentation for Go environment variables:

```bash
go help environment
```

Show one specific value:

```bash
go env GOPATH
```

## Modern Go modules

With Go modules, projects do not need to be located inside `$GOPATH/src`:

```bash
mkdir myapp
cd myapp
go mod init example.com/myapp
```

## Simple rule

- `GOROOT` = where Go itself is installed
- `GOPATH` = where Go-related cache, tools, and legacy workspace files live
