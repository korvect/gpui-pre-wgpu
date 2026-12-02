# gpui-pre-wgpu 0.3.14

Source from [crates.io](https://crates.io/crates/gpui-pre-wgpu/0.3.14), based on Zed commit `f126950f9d3b62666f97437ae5d4ccac2272c4db`, under Apache 2.0.

The local patch in `src/cosmic_text_system.rs` keeps fonts without a lowercase
`m` available for explicit fallback on Linux. Primary font lookup still
requires `m` for measuring text. Fallback uses the symbol face's own style and
weight so a regular-only face such as Symbols Nerd Font also works in bold text.

Upstream tracks support for fonts without a Latin `m` in
[zed-industries/zed#67536](https://github.com/zed-industries/zed/pull/67536).
