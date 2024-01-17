# `safe-bootstrap` downloader

*Disclaimer: This is not an officially supported Google product.*

*License: Apache 2.0; see [`LICENSE`](LICENSE) for details.*

## Objective

Construct a command-line utility to safely download an (installation) script
from the Internet that verifies it with a cryptographic check-sum before running
it.

## Background

There is widespread malpractice of suggesting users to run a script, usually an
installation script, downloaded from the Internet. For
[example](https://www.rust-lang.org/tools/install):

```sh
curl https://sh.rustup.rs | sh
```

If such a website is compromised, it can easily be used to distribute malware to
users and go unnoticed for a long period of time.

There have also been security attacks on web-servers that modified the returned
content based on whether it's being supervised by a human or piped for
execution.

## Requirements

The main argument to the program is a
[magnet link](https://en.wikipedia.org/w/index.php?title=Magnet_URI_scheme&oldid=1189117009)
that identifies the content to be downloaded. An
`[xt](https://en.wikipedia.org/w/index.php?title=Magnet_URI_scheme&oldid=1189117009#Exact_Topic_(xt)`)
parameter with a hash is mandatory, other parameters are optional. Example:

```
safe-bootstrap magnet:?xt=urn:btih:c12fe1c06bba254a9dc9f519b335aa7c1367a88a
```

or

```
safe-bootstrap \
  magnet:?xt=urn:btih:c12fe1c06bba254a9dc9f519b335aa7c1367a88a&xs=https://foo/bar
```

-   **downloads** the content into a file, either from a provided HTTP(S) URL or
    [Bittorrent DHT](https://w.wiki/8qgV) network (depending on which parameters
    of the magnet link are set),
-   **verifies** the cryptographic hash,
-   marks the file as an executable and **runs** it.

Optionally the program is run
[without network access](https://unix.stackexchange.com/a/83348/22339) to ensure
that it doesn't download any more, possibly insecure content over the network.

## Design ideas

The program can be implemented as a thin C++ wrapper over
[https://aria2.github.io/manual/en/html/libaria2.html](https://aria2.github.io/manual/en/html/libaria2.html)
that downloads content into a suitable directory (such as
~/.cache/safe-bootstrap/<hash>) and executes it from there.

## Contributions

Please see [Code of Conduct](docs/code-of-conduct.md) and
[Contributing](docs/contributing.md).
