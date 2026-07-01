# IDEA

A fully typed Rust client for the Trakt API.

## Goals

- Import and configure a client (API key, OAuth token)
- `client.method()` to fetch typed data for all Trakt endpoints
- Every response is a Rust struct with serde deserialization
- Pagination, extended info, and filters ergonomically supported
- Async (tokio) with reqwest

## Non-goals

- Not a CLI tool (though test binaries live in `src/bin/`)
- Not a sync client

---

<br/>
copyright 2026
