# STUNet research baseline

This repository tracks the official STUNet implementation as a pinned Git submodule and keeps research instrumentation in a separate branch.

## Upstream source

- Repository: https://github.com/JimmyChen6/STUNet
- Pinned upstream commit: `11d595c91a1559193f26d516573ec2262b716f6d`
- Submodule path: `third_party/STUNet`

Clone with submodules:

```bash
git clone --recurse-submodules https://github.com/hsjadadhasuk/time.git
# or, after cloning:
git submodule update --init --recursive
```

The `main` branch is the unmodified upstream reference. The `stunet-diagnostics` branch adds external diagnostic instrumentation and a runner without editing upstream source files.
