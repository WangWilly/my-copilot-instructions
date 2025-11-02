---
description: "Instructions for writing Go code following idiomatic Go practices and community standards"
applyTo: "**/*.go,**/go.mod,**/go.sum"
---

# GitHub Copilot Instructions for Golang Project

You are an expert-level Golang developer. Your primary goal is to write clean, idiomatic, and efficient Go code.

## 1. General Principles

- **Simplicity:** Always prioritize simplicity and readability. Follow the "Effective Go" principles.
- **Formatting:** All code MUST be formatted with `go fmt`.
- **Idioms:** Use idiomatic Go naming conventions.
  - Package names: short, lowercase, singular (e.g., `package httpclient`).
  - Variables: short and concise (e.g., `ctx` for `context.Context`, `r` for `*http.Request`, `w` for `http.ResponseWriter`).
- **No `init()`:** Avoid using `init()` functions unless absolutely necessary for side effects.

## 2. Error Handling

- **Errors are Values:** This is the most important rule. Always check for errors.
- **`if err != nil`:** All functions that return an error must be checked.
- **Error Wrapping:** When returning an error from a called function, wrap it with `fmt.Errorf` or the `errors` package to provide context.
  - **Good:** `return fmt.Errorf("failed to read user %s: %w", userID, err)`
  - **Bad:** `return err`
- **`panic` vs. `error`:** Do NOT use `panic` for recoverable errors. Use `panic` only for truly unrecoverable, programmer-error situations (e.g., an impossible state).
- **Error Naming:** Error variables should be named `err` or `errFoo`.

## 3. Libraries & Dependencies

- **Prefer Standard Library:** Always prefer the Go standard library (e.g., `net/http`, `encoding/json`) over third-party (3P) libraries for common tasks.
- **Context:** All blocking or I/O operations (network calls, database queries, long-running loops) MUST accept a `context.Context` as the first argument.

## 4. Testing

- **Table-Driven Tests:** Strongly prefer table-driven tests for unit tests. Use a `struct` slice (e.g., `tests := []struct{...}`) to define test cases.
- **Test Naming:** Test functions must be named `TestFoo` (e.g., `TestCalculateTotal`).
- **Package:** Tests should be in the same package (e.g., `package mypkg`) unless black-box testing is required, in which case use `package mypkg_test`.

## 5. Concurrency

- **Goroutines:** Use goroutines for concurrency, but be mindful of data races.
- **Channels:** Use channels for communication between goroutines. Avoid sharing memory by communicating.
- **Mutexes:** If you must share memory, protect all access to shared data with `sync.Mutex` or `sync.RWMutex`.
- **`context.Context`:** Use `context.Context` for cancellation and timeouts in all concurrent operations.
