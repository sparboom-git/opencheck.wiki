# FAQ

**English** · [Dansk](OSS)

### Is OpenCheck free?

Yes. It is open source under MIT or Apache-2.0, also for commercial use.

### Is it a replacement for the commercial model checkers?

Not yet, and it may never cover everything. The aim is a model checker that
does the everyday checks well, that you can adapt to your own way of working,
and where you can see and change how every rule works.

### Can I rely on the results?

Not on their own. OpenCheck is under development and not yet ready for
production use, and no check is complete: it can miss clashes and other
errors, and a check without findings does not show that the models are free
of errors. Whoever uses OpenCheck is responsible for verifying the results
and for the decisions made from them. OpenCheck comes without warranty, and
the authors and contributors are not liable for loss or damage arising from
its use. See the [Disclaimer](Overview#disclaimer).

### Are my models uploaded anywhere?

No. The desktop program reads the files on your computer. The browser
version opens them in the browser; they never leave your machine. Only two
features you switch on yourself send anything: BCF Live sends issues (with
a picture and viewpoint, not the model) to the server you sign in to, such
as Dalux, and the [Claude connection](Claude-connection) lets Claude
Desktop read element names, types, systems, sizes and coordinates of the
findings, and pictures of them. See
[Security and privacy](Architecture#security-and-privacy) for exactly what
is sent.

### Which IFC versions work?

IFC2x3, IFC4 and IFC4x3.

### How large models can it handle?

The desktop program has been tested with the largest IFC files we could
find. The browser version is slower and has less memory, so do not expect it
to open IFC files of several hundred MB.

### What does it build on?

Rust. IFC parsing and geometry come from
[ifc-lite](https://github.com/LTplus-AG/ifc-lite); the 3D viewer is
OpenCheck's own renderer on wgpu (DirectX 12 or Vulkan on the desktop,
WebGPU in the browser); the interface is egui.

### Does it run on Mac or Linux?

The browser version runs anywhere with WebGPU. Ready-made downloads are for
Windows. On Linux you can build it yourself with `cargo build --release`
(the CI builds and tests it there). Mac has not been tried yet; reports are
welcome.

### Windows says "Windows protected your PC". Is it safe?

The program is not code-signed yet, so Windows does not recognise it. Click
**More info** and **Run anyway**. The source code and the build workflow are
public on GitHub.

### Can I write my own rules?

Yes. In the Ruleset Manager with forms, as TOML files, or as script rules
written by a language model. See
[ruleset-authoring.md](https://github.com/sparboom-git/opencheck/blob/main/docs/ruleset-authoring.md)
and [rule-scripts.md](https://github.com/sparboom-git/opencheck/blob/main/docs/rule-scripts.md).

### Which issue servers are supported?

BCF files work with any program that reads BCF 2.1. BCF Live works with
Dalux today; more servers are on the roadmap.

### I want to help but I cannot program.

Perfect, see [[How to help]]. Testing on real projects, bug reports and
rulesets are what the project needs most.
