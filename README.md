# Shakibul Hasan Siyam

I'm a software engineer from Bangladesh. Most of my open-source work is finding bugs in tools I use, fixing them, and adding tests so they stay fixed.

I work mainly in Go, Rust, TypeScript, Python, and Ruby, usually on CLI tools and developer libraries.

## Projects

### sshwhy

[sshwhy](https://github.com/minilan677-netizen/sshwhy) explains why an SSH connection failed. It runs the OpenSSH client already on your machine, then turns the debug log into a diagnosis and a next step: which keys were offered and rejected, whether permissions are wrong, whether the server closed the door after too many tries, or whether the host key changed.

```
go install github.com/minilan677-netizen/sshwhy@latest
sshwhy git@github.com
```

Prebuilt binaries for Linux, macOS, and Windows are on the [releases page](https://github.com/minilan677-netizen/sshwhy/releases).

### tlswhy

[tlswhy](https://github.com/minilan677-netizen/tlswhy) explains why a TLS/HTTPS connection or certificate failed. It checks DNS, TCP, and the TLS handshake step by step, and when verification fails it reads the certificate the server sent and names the cause and a next step: an expired certificate and when it expired, a hostname that is not on the certificate, a self-signed certificate, a missing intermediate, or a port that does not speak TLS. It uses only the Go standard library.

```
go install github.com/minilan677-netizen/tlswhy@latest
tlswhy example.com
```

Prebuilt binaries for Linux, macOS, and Windows are on the [releases page](https://github.com/minilan677-netizen/tlswhy/releases).

## Merged contributions

So far 62 of my pull requests have been merged, across 35 repositories. A selection of the bug fixes:

- [postcss/autoprefixer#1584](https://github.com/postcss/autoprefixer/pull/1584) — Move `cross-fade()` percentages after images to the end for `-webkit-`
- [postcss/autoprefixer#1601](https://github.com/postcss/autoprefixer/pull/1601) — Wrap converted `grad`, `rad`, and `turn` gradient angles into [0, 360)
- [postcss/postcss-nested#186](https://github.com/postcss/postcss-nested/pull/186) — Do not repeat a parent selector that contains `&` inside `:not()`
- [browserslist/browserslist#968](https://github.com/browserslist/browserslist/pull/968) — Support Electron major versions in `electron` queries
- [browserslist/browserslist#975](https://github.com/browserslist/browserslist/pull/975) — Reject queries that only partly match Opera Mini all or PhantomJS queries
- [harttle/liquidjs#1035](https://github.com/harttle/liquidjs/pull/1035) — Support the property argument in `uniq` and `compact`, like Ruby Liquid
- [alecthomas/chroma#1579](https://github.com/alecthomas/chroma/pull/1579) — Stop lexing TypeScript generic arrow functions as JSX
- [alecthomas/chroma#1671](https://github.com/alecthomas/chroma/pull/1671) — Recognize hashbang lines in TypeScript and TSRX
- [ast-grep/ast-grep#3157](https://github.com/ast-grep/ast-grep/pull/3157) — Check every child of a repeated field in `has` and `inside`
- [console-rs/indicatif#873](https://github.com/console-rs/indicatif/pull/873) — Return `TemplateError` for out-of-range width and precision
- [rubocop/rubocop#16626](https://github.com/rubocop/rubocop/pull/16626) — Fix an incorrect autocorrect for `Lint/NumberConversion` with a block
- [rubocop/rubocop-minitest#380](https://github.com/rubocop/rubocop-minitest/pull/380) — Fix a false positive for `Minitest/ReturnInTestMethod`
- [johnkerl/miller#2391](https://github.com/johnkerl/miller/pull/2391) — `strptime`: accept fractional seconds in `%S` at the end of the format
- [johnkerl/miller#2419](https://github.com/johnkerl/miller/pull/2419) — `seqgen`: emit start once when start == stop and step is 0
- [securego/gosec#1872](https://github.com/securego/gosec/pull/1872) — G101: check struct field and map key assignments
- [olekukonko/tablewriter#409](https://github.com/olekukonko/tablewriter/pull/409) — Measure Markdown column widths on escaped pipes
- [gomarkdown/markdown#403](https://github.com/gomarkdown/markdown/pull/403) — Start a list after a block quote with an empty or non-1 item
- [wader/fq#1467](https://github.com/wader/fq/pull/1467) — MessagePack: decode the timestamp extension type
- [dbcli/mycli#2530](https://github.com/dbcli/mycli/pull/2530) — Use `IS NULL` for NULL keys in `sql-update` output
- [gdamore/tcell#1245](https://github.com/gdamore/tcell/pull/1245) — Report Caps Lock with the Kitty code 57358
- [jedib0t/go-pretty#484](https://github.com/jedib0t/go-pretty/pull/484) — Measure escaped markdown content when padding columns
- [dundee/gdu#794](https://github.com/dundee/gdu/pull/794) — Accept POSIX character classes in .gitignore patterns
- [vektra/mockery#1226](https://github.com/vektra/mockery/pull/1226) — Avoid collisions between return variables and parameters named `r0`, `r1`, ...
- [mitsuhiko/minijinja#1083](https://github.com/mitsuhiko/minijinja/pull/1083) — Accept Unicode whitespace inside blocks
- [antonmedv/fx#454](https://github.com/antonmedv/fx/pull/454) — Keep nested arrays of tables in every TOML parent element

[All merged pull requests](https://github.com/pulls?q=is%3Apr+author%3Aminilan677-netizen+is%3Amerged)
