# pdfcpu API fork

This is a lightweight fork of [pdfcpu](https://pdfcpu.io/) for use as a Go API.
It is based on upstream [pdfcpu v0.4.1][upstream], commit
`0342a8327d29476d741255b959119f92c81d626c`.

## Changes from upstream

Alex Zhuravlev modified this fork in 2023. The fork changes the Go module path
and internal imports to `github.com/alexzh7/pdfcpu`, adjusts dependency versions
in `go.mod` and the corresponding checksums in `go.sum`, and omits the upstream
command-line entry point, many tests, and their PDF and font fixtures.
It adds a small PDF merge example and a Makefile.

## Run the merge example

```sh
make build
bin/example_merge
```

The example writes `cmd/example_merge/mergedPdf.pdf`.

## License

The forked pdfcpu code is distributed under [Apache License 2.0](LICENSE.txt).
The bundled Adobe Core 14 AFM files are covered by
[the accompanying Adobe license notice](internal/corefont/Core14_AFMs/MustRead.html).

[upstream]: https://github.com/pdfcpu/pdfcpu/tree/0342a8327d29476d741255b959119f92c81d626c
