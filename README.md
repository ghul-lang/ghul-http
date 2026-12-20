# ghul-net

An HTTP client for [ghūl](https://ghul.dev) programs. It fetches `http` and
`https` addresses.

A program that uses it runs on Linux, as a native executable, and needs
`libcurl.so.4`, which most systems already have.

## using it

`ghul-net` is a source library: the `ghul` command fetches it and compiles it
into your program. Name it in your `ghul-project.json`, and link dynamically so
that the program can use the system's `libcurl`:

```json
{
    "name": "fetch",
    "targets": ["llvm"],
    "sources": ["*.ghul"],
    "dependencies": {
        "ghul-runtime": { "version": ">=63.11.0" },
        "ghul-net": {
            "git": "https://github.com/ghul-lang/ghul-net",
            "version": ">=0.2.0"
        }
    },
    "llvm": { "link-mode": "dynamic" }
}
```

```ghul
use default
use Net.Http

let response = (await get("https://example.com"))!

write_line("{response.status}")
write_line(response.text)
```

If your program also uses the runtime's `Net`, you can write `use Net` and then
`Http.get`.

[examples/fetch](examples/fetch) fetches several addresses at once. To run it,
run `ghul run -- https://example.com` in that directory.

## requests

- `get(url)` fetches an address.
- `post(url, text, content_type)` posts text to one.
- `send(request)` sends a `Request`, for anything else.

Each returns a `Future`, and your program carries on until you `await` it. To
make several requests at once, start them all before you await the first.

A `Request(url)` starts as a `GET`. Set the properties you need:

| property | what it is |
|----------|------------|
| `method` | the method, such as `PUT` |
| `headers` | the headers to send, with `add` and `set` |
| `body` | the bytes to send; `set_body(text, content_type)` sends text |
| `timeout_ms` | the longest the request can take, 30 seconds unless you set it |
| `follow_redirects` | whether to go on to where a redirect points, true unless you set it |
| `user`, `password` | what to sign in with, sent as basic authentication |
| `trusted_certificates` | a PEM file of certificates to trust in place of the system's |
| `client_certificate`, `client_key`, `client_key_password` | PEM files that identify your program to the server |

```ghul
let request = Request("https://example.com/items/7")

request.method = "PUT"
request.set_body("{{\"name\": \"lamp\"}}", "application/json")
request.headers.add("Accept", "application/json")

let response = (await send(request))!
```

## responses

A `Response` has a `status`, `headers`, and a body that you can read as `text`
or `bytes`. `is_success` is true if the status is one of the 200s. A server that
refuses a request still sends a response, so a 404 isn't an error.

`response.headers["Content-Type"]` is the value of a header, or null if the
response doesn't have it. Case doesn't matter. If a header can appear more than
once, as `Set-Cookie` can, `headers.all(name)` returns every value.

## errors

If there isn't a response, the result is an `IO.Error`:

| error | when |
|-------|------|
| `NOT_FOUND` | the host's name can't be found |
| `REFUSED` | nothing is listening on the port |
| `UNREACHABLE` | there is no route to the host |
| `TIMED_OUT` | the request took longer than `timeout_ms` |
| `OTHER` | anything else, such as a certificate that isn't trusted |

## tests

Run `ghul test` in `tests`. The tests start their own servers, and need the
`openssl` command.
