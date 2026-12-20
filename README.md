# ghul-net

HTTP, FTP and email clients for [ghūl](https://ghul.dev) programs:

- `Net.Http` fetches `http` and `https` addresses
- `Net.Ftp` lists, downloads and uploads the files on an FTP server
- `Net.Smtp` sends email through a mail server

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
            "version": ">=0.3.0"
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

Every call returns a `Future`, and your program carries on until you `await` it.

## HTTP requests

- `get(url)` fetches an address.
- `post(url, text, content_type)` posts text to one.
- `send(request)` sends a `Request`, for anything else.

To make several requests at once, start them all before you await the first.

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

## HTTP responses

A `Response` has a `status`, `headers`, and a body that you can read as `text`
or `bytes`. `is_success` is true if the status is one of the 200s. A server that
refuses a request still sends a response, so a 404 isn't an error.

`response.headers["Content-Type"]` is the value of a header, or null if the
response doesn't have it. Case doesn't matter. If a header can appear more than
once, as `Set-Cookie` can, `headers.all(name)` returns every value.

## FTP

```ghul
use default
use Net.Ftp

let client = use Client("ftp.example.com")

(await client.change_directory("pub"))!

for name in (await client.list())! do write_line(name) od

let bytes = (await client.download("readme.txt"))!
```

- `list()` and `list(path)` return the names in a directory.
- `download(path)` returns a file's bytes.
- `upload(path, bytes)` replaces a file, or makes a new one.
- `change_directory(path)` sets where later relative paths start from. A path
  that starts with `/` is a full path.

A `Client` keeps one connection until you dispose it, and makes its calls one at
a time. To transfer several files at once, use a client for each.

| property | what it is |
|----------|------------|
| `user`, `password` | what to sign in with, `anonymous` unless you set them |
| `security` | `NONE` unless you set it: see below |
| `port` | 21 unless you set it, or 990 if `security` is `TLS` |
| `timeout_ms` | the longest each call can take, 30 seconds unless you set it |
| `trusted_certificates` | a PEM file of certificates to trust in place of the system's |

## email

```ghul
use default
use Net.Smtp

let client = Client("mail.example.com")

client.user = "ann"
client.password = "secret"

let message = Message("Ann Lee <ann@example.com>", "bob@example.com", "Lunch", "At one?")

message.cc = ["cat@example.com"]
message.headers.add("Reply-To", "lunch@example.com")

(await client.send(message))!
```

To send a message to several addresses, pass an array of them in place of the
one. `cc` and `bcc` are arrays too. The text can have any characters in it.

A `Client` has the same properties as an FTP one, but `security` is `UPGRADE`
unless you set it. `port` is 587 for `UPGRADE`, 465 for `TLS` and 25 for `NONE`,
unless you set that too.

If the server refuses one of the addresses, the message isn't sent to the others.

## encrypted connections

An FTP or mail `Client` has a `security`:

| value | what the client does |
|-------|----------------------|
| `NONE` | doesn't encrypt the connection |
| `UPGRADE` | connects, then switches to TLS before it signs in, and fails if the server can't |
| `TLS` | uses TLS from the start |

An FTP client that has a password doesn't connect until you set `security`. If
the server can't encrypt, set it to `NONE` to send the password anyway.

## errors

If a call fails, its result is an `IO.Error`:

| error | when |
|-------|------|
| `NOT_FOUND` | the host's name can't be found, or an FTP server doesn't have the file or directory |
| `REFUSED` | the server's port refuses the connection |
| `UNREACHABLE` | the network can't reach the host |
| `TIMED_OUT` | the call took longer than `timeout_ms` |
| `PERMISSION_DENIED` | an FTP or mail server refuses the user name or password |
| `CLOSED` | you have disposed the FTP client |
| `OTHER` | anything else, with the server's reply if it refused something |

## tests

Run `ghul test` in `tests`. The tests start their own servers, and need the
`openssl` command.
