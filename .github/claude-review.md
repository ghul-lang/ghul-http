# Cloud code review brief

What this repository is, and what to watch for in it. Everything else - what PR
context is available, how to post a review, what makes a finding worth raising,
comment hygiene, PR-description shape, the versioning mechanism - comes from the
review workflow's runtime notes. Don't restate it here: this file is read first,
so a stale copy would silently override the current text.

## What this repo is

`ghul-net` is a ghūl source library: an HTTP client. A project names this
repository in its `ghul-project.json`, and `ghul` compiles the library's sources
into the program. There is no package. A release is a git tag.

It is for the llvm target on Linux, where it sends requests through the system's
libcurl.

## What to watch for here

- **Nothing curl-specific in a public name, signature or doc comment.** curl is
  one backend, kept in `src/curl.ghul`. A program is written against `get`,
  `post`, `send`, `Request`, `Response` and `Headers`.
- **Every namespace is inside `Net`, beside the runtime's own.** `Net.Http` here,
  `Net.Tcp` in the runtime. Nothing is declared directly in `Net`, and no type
  has the name of one of the runtime's there, such as `Address` or `Endpoint`:
  a program that uses both namespaces would get the wrong one.
- **No .NET.** No `System.*`, no `DllImport`, nothing that only a .NET build has.
- **Calls into C.** A variadic `curl_easy_setopt` call has to pass the C type its
  option takes: a `long`, a pointer, or a 64-bit size for options above 30000.
  Nothing checks it. The numbers are curl.h's, and an option has to exist in the
  oldest libcurl a supported distribution ships.
- **Callbacks run inside curl.** An exception that leaves one ends the program.
- **What a server or a caller can smuggle in.** A header, method or address with a
  line break is refused, and only `http` and `https` are fetched, redirects
  included.
- **Tests run without the network**, against servers the test program starts.
- **The README stays true.**

## Versioning

Major means a consumer's existing program stops compiling. Minor means
additions. Patch is a fix that a correct program can't tell apart.
