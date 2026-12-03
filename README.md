# pdfcpu: PDF tooling for Go and the command line

[![Test](https://github.com/w6xian/pdfcpu/workflows/Test/badge.svg)](https://github.com/w6xian/pdfcpu/actions)
[![Coverage Status](https://coveralls.io/repos/github/w6xian/pdfcpu/badge.svg?branch=master)](https://coveralls.io/github/w6xian/pdfcpu?branch=master)
[![Go Reference](https://pkg.go.dev/badge/github.com/w6xian/pdfcpu.svg)](https://pkg.go.dev/github.com/w6xian/pdfcpu)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub-%23fe8e86?logo=githubsponsors)](https://github.com/sponsors/hhrutter)

<p align="left">
  <a href="https://pdfcpu.io"><img src="resources/logoSmall.png" width="150"></a>
</p>

pdfcpu is a PDF processing library and command-line tool written in Go. It supports validation, optimization,
encryption, signing, document assembly, content extraction, and other common PDF operations.

pdfcpu supports PDF versions through PDF 2.0 (ISO 32000-2). PDF 2.0 validation support is basic and continuously
improving.

---

## 上游致谢 / Upstream

本项目是 [pdfcpu](https://github.com/pdfcpu/pdfcpu) 的分支，模块路径为 `github.com/w6xian/pdfcpu`。
特别感谢原作者 [Horst Rutter](https://github.com/hhrutter) 以及 [所有上游贡献者](https://github.com/pdfcpu/pdfcpu/graphs/contributors)，
正是他们奠定了这个优秀的 PDF 处理库。本项目遵循上游的 Apache License 2.0 许可继续维护。

原项目地址：https://github.com/pdfcpu/pdfcpu

<p align="left">
  <a href="https://pdfa.org"><img src="resources/pdfa.png" width="75" align="middle"></a>
  &nbsp; Horst Rutter, the maintainer of pdfcpu, is a member of the PDF Association.
</p>

---

## Installation

| Command-line interface | Go API |
| --- | --- |
| **[CLI Installation instructions](https://pdfcpu.io/getting_started/install_cli/?src=github-readme)** | **[API Installation instructions](https://pdfcpu.io/getting_started/install_api/?src=github-readme)** |

---

## Usage

### CLI

Validate a PDF:
```
pdfcpu validate input.pdf
```

Merge two PDFs:
```
pdfcpu merge merged.pdf in1.pdf in2.pdf
```

### Go API

See API documentation for usage examples.

### Local images in create and form input

Local images in `create`, `form fill`, and JSON/CSV `form multifill` are confined to
an allowed directory. <br>
API callers must set `conf.LocalImageRoot` to enable them. The CLI defaults to its working
directory and `localImageRoot` in `config.yml` selects another root.

See [local image access](https://pdfcpu.io/create/create/#local-image-access) for configuration examples, path
restrictions, migration instructions and security limitations.

---

## Features

* Validate, optimize, split, trim, and merge PDFs
* Extract and manipulate images, fonts, and metadata
* Encrypt and decrypt PDFs
* Resize and rotate pages
* Add and remove stamps and watermarks
* Validate signature integrity, report signature evidence, and remove signatures
* Manage attachments and portfolios

## Examples

Selected examples:

<p align="center">
  <kbd><a href="https://pdfcpu.io/generate/grid"><img src="resources/gridpdf.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/core/watermark"><img src="resources/wmi1abs.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/generate/nup"><img src="resources/nup9pdf.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/fonts/fonts"><img src="resources/cjkv.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/core/stamp"><img src="resources/4exp.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/form/form"><img src="resources/form.png" height="150"></a></kbd><br><br>
  <kbd><a href="https://pdfcpu.io/create/create"><img src="resources/table.png" height="100"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/core/stamp"><img src="resources/sti.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/core/watermark"><img src="resources/wmi4.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/create/create"><img src="resources/imagebox.png" height="100"></a></kbd>&nbsp;<br><br>
  <kbd><a href="https://pdfcpu.io/generate/booklet"><img src="resources/book2A4p1.png" height="150"></a></kbd>
  <kbd><a href="https://pdfcpu.io/core/stamp"><img src="resources/stp.png" height="150"></a></kbd>&nbsp;
  <kbd><a href="https://pdfcpu.io/generate/grid"><img src="resources/gridimg.png" height="150"></a></kbd>
  <kbd><a href="https://pdfcpu.io/core/stamp"><img src="resources/stRoundBorder.png" height="150"></a></kbd>
  <kbd><a href="https://pdfcpu.io/generate/booklet"><img src="resources/book4A4p1.png" height="150"></a></kbd>
</p>

---

## Commands

Complete list of supported commands:

| | | |
|---|---|---|
| [annotations](https://pdfcpu.io/annot/annot) | [attachments](https://pdfcpu.io/attach/attach) | [booklet](https://pdfcpu.io/generate/booklet) |
| [bookmarks](https://pdfcpu.io/bookmarks/bookmarks) | [boxes](https://pdfcpu.io/boxes/boxes) | [certificates](https://pdfcpu.io/core/certs) |
| [change owner password](https://pdfcpu.io/encrypt/change_opw) | [change user password](https://pdfcpu.io/encrypt/change_upw) | [collect](https://pdfcpu.io/core/collect) |
| [config](https://pdfcpu.io/config/config) | [create](https://pdfcpu.io/create/create) | [crop](https://pdfcpu.io/core/crop) |
| [cut](https://pdfcpu.io/generate/cut) | [decrypt](https://pdfcpu.io/encrypt/decryptpdf) | [encrypt](https://pdfcpu.io/encrypt/encryptpdf) |
| [extract](https://pdfcpu.io/extract/extract) | [fonts](https://pdfcpu.io/fonts/fonts) | [form](https://pdfcpu.io/form/form) |
| [grid](https://pdfcpu.io/generate/grid) | [images](https://pdfcpu.io/images/images) | [import](https://pdfcpu.io/generate/import) |
| [info](https://pdfcpu.io/info) | [keywords](https://pdfcpu.io/keywords/keywords) | [merge](https://pdfcpu.io/core/merge) |
| [ndown](https://pdfcpu.io/generate/ndown) | [nup](https://pdfcpu.io/generate/nup) | [optimize](https://pdfcpu.io/core/optimize) |
| [pagelayout](https://pdfcpu.io/pagelayout/pagelayout) | [pagemode](https://pdfcpu.io/pagemode/pagemode) | [pages](https://pdfcpu.io/pages/pages) |
| [permissions](https://pdfcpu.io/encrypt/perm_set) | [portfolio](https://pdfcpu.io/portfolio/portfolio) | [poster](https://pdfcpu.io/generate/poster) |
| [properties](https://pdfcpu.io/properties/properties) | [resize](https://pdfcpu.io/core/resize) | [rotate](https://pdfcpu.io/core/rotate) |
| [signatures](https://pdfcpu.io/core/sign) | [split](https://pdfcpu.io/core/split) | [stamp](https://pdfcpu.io/core/stamp) |
| [trim](https://pdfcpu.io/core/trim) | [validate](https://pdfcpu.io/core/validate) | [viewerpref](https://pdfcpu.io/viewerpref/viewerpref) |
| [watermark](https://pdfcpu.io/core/watermark) | [zoom](https://pdfcpu.io/core/zoom) | |

---

## Motivation

pdfcpu aims to provide comprehensive PDF processing capabilities implemented in Go for both individual files and
automated batch processing.

It focuses on correctness, robustness and independence from external dependencies.

---

## Focus

- comprehensive PDF processing functionality  
- minimal external dependencies  
- predictable and stable behavior  

---

## Documentation

* Project documentation: https://pdfcpu.io
* Changelog: https://pdfcpu.io/changelog
* [Contributing guidelines](CONTRIBUTING.md)
* [Security policy](SECURITY.md)

### CLI

* Command help: `pdfcpu [command] --help`

### Go API

* Package documentation: https://pkg.go.dev/github.com/w6xian/pdfcpu
* API documentation: https://pkg.go.dev/github.com/w6xian/pdfcpu/pkg/api
* Examples:

  * https://github.com/w6xian/pdfcpu/tree/master/pkg/api/test
  * https://github.com/w6xian/pdfcpu/tree/master/pkg/samples

---

## Contributing

Contributions are welcome. See the [contributing guidelines](CONTRIBUTING.md) and the
[complete list of contributors](https://github.com/w6xian/pdfcpu/graphs/contributors).

### Reporting PDF issues

For triage, we use Adobe Acrobat Reader and macOS Preview as practical compatibility references.
<br>
Reports are especially helpful when a PDF opens in either application but cannot be processed by pdfcpu, as these cases may
reveal opportunities to improve validation or parser compatibility.
<br>
If neither application can open the PDF, it is unlikely that pdfcpu will be able to process it reliably.

Start by validating the file:

```bash
pdfcpu validate -vv <file.pdf>
```

Include the command, its verbose output, and a sample PDF with the report.
<br>
Please submit only files that you have permission to share and that contain no confidential information or personal data.

---

## Security

Please do not report security vulnerabilities through public GitHub issues.
<br>
See the [security policy](SECURITY.md) for private reporting instructions.

---

## Code of Conduct

This project is released with a Contributor [Code of Conduct](CODE_OF_CONDUCT.md).
By participating, you agree to abide by its terms.

---
## Disclaimer

Use of pdfcpu assumes compliance with all applicable copyrights for any processed PDF content, including embedded resources such as fonts and images.

Gopher artwork by [Renee French](https://www.instagram.com/reneefrenchphoto)

---

## Fork patches

基于上游 `github.com/pdfcpu/pdfcpu` 的本地修改：

- **`pkg/pdfcpu/validate/font.go` `fixFontObjNr`**：字体在 relaxed 校验中被误判为
  "missing font" 时，不再把页面资源字典条目置 `null`，而是保留原引用。
  背景：部分数电票（电子发票）的 CID 字体其 CIDSystemInfo 指向结构损坏的间接对象，
  会被 relaxed 校验误判；原逻辑置 null 后，写出阶段把整条字体对象链当作不可达对象
  裁剪掉，内容流仍引用该字体，最终渲染乱码。保留原引用与源文件行为一致，由查看器
  自行处理。详见 `fixFontObjNr` 内注释。

---

## License

Apache License 2.0

---

<img referrerpolicy="no-referrer-when-downgrade" src="https://static.scarf.sh/a.png?x-pxid=592f747a-ac99-42e3-802a-80dbf2b94519" width="1" height="1" />
