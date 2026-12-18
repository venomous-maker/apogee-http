# Changelog

Every release of apogee-http, newest first. Each is a `vX.Y.Z` tag with a GitHub
release carrying its section; the `grav` line in `grav.toml` says which
compiler versions it builds with.

## Unreleased

## 0.5.0 (2026-12-18)

### Security

- `UploadedFile.store()` names the file by what it is, not by what the client called
  it: a GIF sent as `x.html` is stored as `.gif`, and text whose name a browser would
  run (`.html`, `.svg`, `.js`) as `.txt` unless its type says so too. Give `store()` a
  name to choose it yourself. (Part of apogee-view issue #3, reported by @Steiner-254.)

### Uploads

- `UploadedFile.detectedType()` and `detectedExtension()`: the MIME type and extension
  the bytes show. `mimeType()` and `extension()` are still the client's word.
- `FileType.sniff(bytes)`: the MIME type of images, PDF, ZIP, audio, video and markup
  from their first bytes ("" when they show none).

## 0.4.0 (2026-12-11)

### Requirements

- Needs grav 1.17.0 or later.

### Request

- `req.context()`: the request's `Context`, which ends at the server's request
  timeout or when the server stops; hand it to database, Redis and HTTP calls so
  they stop with the request.
- `req.traceId()`: the request's OpenTelemetry trace id when the server traces
  requests, else "".

## 0.3.1 (2026-12-09)

- Needs grav 1.15.0 or later: with 1.14, the standard library's `Pool` and
  `Locale` hid names of the packages' own.
- The library imports what it uses from other packages by name
  (`import { A, B } from "pkg"`), so a name a dependency adds in a later
  release cannot change what this package means (`grav lint`'s
  `explicit-imports`). Some checks read more plainly (`xs.isEmpty()`).
- Dependencies moved to their new releases: apogee-container 0.2.1.

## 0.3.0 (2026-11-25)

- `Request.matched`: the route the router matched (`MatchedRoute`: its pattern,
  name, methods, action and middleware), and `routeUri()`, its pattern
  ("/users/{id}"), for metrics and logs to group requests by.

## 0.2.0 (2026-11-20)

### Requirements

- Needs grav 1.9.0 or later, and uses the 0.2.0 releases of the packages it
  depends on.

## 0.1.0 (2026-11-19)

The first tagged release. Needs grav 1.7.0 or newer.

The HTTP layer of [Apogee](https://github.com/venomous-maker): `Request`, `Response`, HTTP errors, the middleware contract and pipeline, API resources with pagination, signed cookies, uploads, and a JSON writer. It sits on the standard library's HTTP server (`std/net`), which keeps the transport: event loops, keep-alive, TLS, compression.
