# Cave Fetch

A small **synchronous HTTP/HTTPS client**, and Cave's first standalone Quarry
package. The whole package is ordinary Cave; the one native dependency — libcurl —
is bound by the built-in `http` transport in `std`, not by this package (see
[ADR 0044](https://github.com/cave-language/cave/blob/main/docs/adr/0044-cave-fetch-http-client.md)).

## Prerequisite: libcurl

Cave Fetch links **libcurl** (through `std`'s `http` transport). Install it before
building a program that uses Fetch:

| system | package |
|---|---|
| Debian / Ubuntu | `libcurl4-openssl-dev` |
| Fedora / RHEL | `libcurl-devel` |
| Arch | `curl` |
| macOS (Homebrew) | `curl` |

If libcurl is missing, the build fails with an actionable error naming the
library:

```
cave: error: linking failed: the native library `curl` was not found by the linker.
It is a system dependency this build needs — install it ...
```

libcurl is linked **only** when a program uses the transport, so ordinary Cave
programs that don't use Fetch build with no libcurl present.

## Using it from a Quarry project

Depend on the package by its source root in your app's `quarry.manifest`:

```
# my-app/quarry.manifest
dep:fetch=../fetch/src
entry:src/main.cave
```

Build it through Quarry (which forwards the libcurl requirement to the compiler):

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

That produces `my-app/quarry-out`. A failed build leaves any previous executable
untouched.

## GET

```cave
use fetch::get
use fetch::status
use fetch::body_len
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new() // zero or more "Key: Value" lines
    let opts = default_options()     // no timeout; system TLS trust store
    let url = "https://example.com/"
    match get(&url, &headers, &opts) {
        Ok(resp) => {
            print(status(&resp))   // the HTTP status (e.g. 200; a 404 is normal here)
            print(body_len(&resp)) // the response body length in bytes
        }
        Err(e) => {
            // transport/timeout/size failures are typed errors, not statuses
            match e {
                Transport => { print(0 - 1) }  // DNS/connection/TLS failure
                Timeout => { print(0 - 2) }
                TooLarge => { print(0 - 3) }    // response exceeded 8 MiB
                BadRequest => { print(0 - 4) }
            }
        }
    }
    return 0
}
```

An HTTP response — including a non-2xx status such as `404` — is a normal
`Ok(Response)`. Only a failure to obtain a response is an `Err`.

Header lines are checked before anything is sent: a line containing a CR, LF,
0 byte, another control byte other than tab, or DEL fails with `BadRequest`, so
a value built from untrusted input cannot inject extra headers. A URL or CA path
containing a 0 byte is `BadRequest` too.

## Binary POST

The request body is raw bytes (binary-safe: NULs and high bytes are fine). The
response body is owned; read it by reference with `body_len`, `body_byte`,
`copy_body`, or `body_eq`.

```cave
use fetch::post
use fetch::status
use fetch::copy_body
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new()
    let ct = "Content-Type: application/octet-stream"
    var h = to_bytes(ct)
    push(headers, h)

    var body: bytes = seq_new() // arbitrary binary payload
    push(body, 0)
    push(body, 255)
    push(body, 42)

    let opts = default_options()
    let url = "https://example.com/upload"
    match post(&url, &headers, &body, &opts) {
        Ok(resp) => {
            print(status(&resp))
            var out: bytes = seq_new()
            copy_body(&resp, &mut out) // take a copy of the response body
            print(len(out))
        }
        Err(e) => { print(0 - 1) }
    }
    return 0
}
```

## Response headers (opt-in)

`get`/`post` above don't expose headers. To read the final response's headers,
use `get_with_headers` / `post_with_headers`, which return an `Exchange` — the
status, the owned body, and the captured headers. Headers keep their received
order with repeated fields preserved (e.g. `Set-Cookie`); look them up
case-insensitively; values are bytes. Interim `1xx` headers are excluded. Header
storage is bounded separately from the body (64 KiB); exceeding it is a `TooLarge`
error.

```cave
use fetch::get_with_headers
use fetch::ex_status
use fetch::header_get
use fetch::header_count
use fetch::header_name_is
use fetch::header_value_at
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new()
    let opts = default_options()
    let url = "https://example.com/"
    let field = "content-type"       // looked up case-insensitively
    let cookie = "set-cookie"
    match get_with_headers(&url, &headers, &opts) {
        Ok(ex) => {
            print(ex_status(&ex))
            var value: bytes = seq_new()
            if header_get(&ex, &field, &mut value) {
                print(len(value))    // the Content-Type value's length
            }
            // repeated fields (e.g. Set-Cookie): walk all fields in order
            var f = 0
            while f < header_count(&ex) {
                if header_name_is(&ex, f, &cookie) {
                    var v: bytes = seq_new()
                    let g = header_value_at(&ex, f, &mut v)
                    print(len(v))
                }
                f = f + 1
            }
        }
        Err(e) => { print(0 - 1) }
    }
    return 0
}
```

## Redirects (opt-in, GET)

`get`/`get_with_headers` never follow redirects — a `3xx` is returned as-is. To
follow them, use `get_redirecting`, which follows up to `max_hops` **same-origin**
HTTP(S) redirects (resolving relative `Location` values) under one timeout budget
(`opts.timeout_ms`) for the whole chain, returning the final response as an
`Exchange`. A cross-origin `Location` is **not** followed (no request is made to
it) and the `3xx` is returned; so is a `3xx` reached at the hop limit, or one whose
`Location` changes scheme (e.g. an HTTPS→HTTP downgrade — a scheme change is not
same-origin). A non-HTTP(S) *starting* URL is different: it is an invalid request
and returns `BadRequest` without contacting the network (whereas a declined
redirect returns the `3xx` as a normal `Ok`).

```cave
use fetch::get_redirecting
use fetch::ex_status
use fetch::ex_body_len
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new()
    let opts = default_options()
    let url = "https://example.com/"
    match get_redirecting(&url, &headers, &opts, 5) { // follow up to 5 hops
        Ok(ex) => {
            print(ex_status(&ex))    // the FINAL response's status
            print(ex_body_len(&ex))  // and its body
        }
        Err(e) => { print(0 - 1) }   // Timeout if the chain exceeds the budget
    }
    return 0
}
```

### POST redirects (opt-in)

`post` never follows redirects. `post_redirecting(url, headers, body, opts,
max_hops)` opts in with status-specific rules (reusing the same-origin check, hop
limit, and whole-chain timeout budget as GET):

| Status | Behavior |
|---|---|
| `301`, `302` | returned for you to handle (not followed) |
| `303` | followed with `GET`, dropping the body and its body-related headers (`Content-Type`, `Content-Length`, `Transfer-Encoding`, `Expect`; other headers kept) |
| `307`, `308` | followed with `POST`, replaying the exact original body bytes |

> **Warning:** opting in can send your POST body **again**. Following a `307`/`308`
> replays the exact body bytes to the (same-origin) redirect target — once per hop.
> `post` never does this.

A cross-origin `Location` is not followed (no request is made to it); the 3xx is
returned, as it is for an unresolvable `Location` or at the hop limit.

```cave
use fetch::post_redirecting
use fetch::ex_status
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new()
    var body: bytes = seq_new()
    push(body, 65)
    push(body, 66)
    let opts = default_options()
    let url = "https://example.com/submit"
    match post_redirecting(&url, &headers, &body, &opts, 5) {
        Ok(ex) => { print(ex_status(&ex)) } // 301/302 come back here; 303/307/308 are followed
        Err(e) => { print(0 - 1) }
    }
    return 0
}
```

## Options

`Options { timeout_ms: i64, ca: bytes, insecure: bool }` configures a request:

- `timeout_ms` — a total timeout in milliseconds (`0` = none).
- `ca` — a CA-bundle path for TLS (empty = the system trust store).
- `insecure` — skip TLS verification (for testing against a self-signed cert).

`default_options()` returns the safe default (no timeout, system trust store,
verification on). To change a setting, start from `default_options()` and assign
the field (`Options` is a plain value; declare it `var` to set fields).

### Setting a timeout

`timeout_ms` bounds the whole request; if it is exceeded, the call fails with the
typed `Timeout` error (for a redirect chain it bounds the entire chain). Build the
options from the default and set the field:

```cave
use fetch::get
use fetch::status
use fetch::default_options

fn main() -> i32 {
    var headers: [bytes] = seq_new()
    var opts = default_options()
    opts.timeout_ms = 2000 // milliseconds (0, the default, means no timeout)
    let url = "https://example.com/"
    match get(&url, &headers, &opts) {
        Ok(resp) => { print(status(&resp)) }
        Err(e) => {
            match e {
                Timeout => { print(0 - 1) }    // the request took longer than 2000 ms
                Transport => { print(0 - 2) }
                TooLarge => { print(0 - 3) }
                BadRequest => { print(0 - 4) }
            }
        }
    }
    return 0
}
```

## Limits (first release)

Synchronous only; one request at a time. The response body is capped at **8 MiB**
(a larger response is a `TooLarge` error). No redirects, cookies, connection reuse,
or response-header access yet.
