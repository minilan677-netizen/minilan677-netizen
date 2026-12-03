# Shakibul Hasan Siyam

I'm a software engineer from Bangladesh. Most of my open-source work is finding bugs in tools I use, fixing them, and adding tests so they stay fixed.

I work mainly in Go, Rust, TypeScript, Python, and C#, usually on CLI tools and developer libraries.

## sshwhy

[sshwhy](https://github.com/minilan677-netizen/sshwhy) explains why an SSH connection failed. It runs the OpenSSH client already on your machine, then turns the debug log into a diagnosis and a next step: which keys were offered and rejected, whether permissions are wrong, whether the server closed the door after too many tries, or whether the host key changed.

```
go install github.com/minilan677-netizen/sshwhy@latest
sshwhy git@github.com
```

## Recent merged contributions

Bug fixes that have been merged, with the larger projects first.

- [antonmedv/fx#454](https://github.com/antonmedv/fx/pull/454) — Keep nested arrays of tables in every TOML parent element
- [ast-grep/ast-grep#3130](https://github.com/ast-grep/ast-grep/pull/3130) — List Python `from` imports with parenthesized names in the outline
- [PuerkitoBio/goquery#645](https://github.com/PuerkitoBio/goquery/pull/645) — Keep attribute order when removing an attribute
- [dbcli/mycli#2478](https://github.com/dbcli/mycli/pull/2478) — Allow `quit;` and `exit;` in sandbox mode
- [wader/fq#1441](https://github.com/wader/fq/pull/1441) — Fix indefinite-length CBOR strings and `torepr` of semantic tags
- [johnkerl/miller#2329](https://github.com/johnkerl/miller/pull/2329) — Keep document key order for YAML input
- [johnkerl/miller#2357](https://github.com/johnkerl/miller/pull/2357) — Unescape `\|` and `\│` in Markdown and box input
- [securego/gosec#1849](https://github.com/securego/gosec/pull/1849) — Report conversions of unsigned subtractions that can wrap (G115)
- [kellyjonbrazil/jc#931](https://github.com/kellyjonbrazil/jc/pull/931) — Preserve leading whitespace in `cksum` and `sum` filenames
- [duke-git/lancet#441](https://github.com/duke-git/lancet/pull/441) — Stop `TruncRound` from rounding up kept digits
- [gdamore/tcell#1237](https://github.com/gdamore/tcell/pull/1237) — Accept the color space ID in colon-separated direct colors
- [dromara/carbon#413](https://github.com/dromara/carbon/pull/413) — Put "преди" and "след" before the time in Bulgarian "ago" and "from now"
- [alecthomas/chroma#1555](https://github.com/alecthomas/chroma/pull/1555) — Accept escape sequences in TypeScript, JSX, Vue, and TSRX template literals
- [alecthomas/chroma#1579](https://github.com/alecthomas/chroma/pull/1579) — Stop lexing TypeScript generic arrow functions as JSX
- [olekukonko/tablewriter#373](https://github.com/olekukonko/tablewriter/pull/373) — Close OSC 8 hyperlinks cut off by `Truncate`
- [jedib0t/go-pretty#477](https://github.com/jedib0t/go-pretty/pull/477) — Avoid a double sign when formatting negative infinity
- [mitsuhiko/minijinja#1039](https://github.com/mitsuhiko/minijinja/pull/1039) — Split lines on all of Python's line boundaries in `splitlines`
- [gomarkdown/markdown#384](https://github.com/gomarkdown/markdown/pull/384) — Use whole delimiter run lengths for the CommonMark rule of three
- [dlclark/regexp2#147](https://github.com/dlclark/regexp2/pull/147) — Reject non-syntax identity escapes with `ECMAScript|Unicode`
- [dlclark/regexp2#150](https://github.com/dlclark/regexp2/pull/150) — Reject lone `]`, `{`, and `}` with `ECMAScript|Unicode`
- [bloomberg/causal-ts#132](https://github.com/bloomberg/causal-ts/pull/132) — Fix the Fisher-z statistic when conditioning variables have a nonzero mean
