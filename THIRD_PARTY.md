# 第三方组件

腕问自己的代码是 MIT 许可。下面是用到的第三方组件。

## 手环端

| 组件 | 许可 | 用途 |
|---|---|---|
| [喵喵输入法 Vela_input_method](https://github.com/NEORUAA/Vela_input_method) | MIT | 全键盘（`src/components/InputMethod/`，带腕记的改动） |
| 腕记的九宫格拼音、词库、编辑页 | MIT（同一作者） | 打问题用的键盘和打字页（`src/pages/edit`、`src/common/` 里的 t9 / keyboard / dict 等） |

## 插件（Rust）

| 组件 | 许可 | 用途 |
|---|---|---|
| [waki](https://github.com/wacker-dev/waki) 0.5.1 | Apache-2.0 | 联网（`wasi:http`）。**`plugin/vendor/waki/` 是修改过的副本**（腕读加的时间、大小上限；腕问把等首个响应的时间改成可配置，模型回答要等得久） |
| [astrobox-ng-wit](https://crates.io/crates/astrobox-ng-wit) 0.3.1 | MIT，© 2026 AstralSight Studios | AstroBox 插件接口 |
| [serde_json](https://crates.io/crates/serde_json) 1 | MIT OR Apache-2.0 | JSON |
| [tracing](https://crates.io/crates/tracing) 0.1 | MIT | 日志 |

Apache-2.0 全文见 [licenses/Apache-2.0.txt](licenses/Apache-2.0.txt)。

## 数据

| 数据 | 许可 | 用途 |
|---|---|---|
| [OpenCC](https://github.com/BYVoid/OpenCC) 的 `TSCharacters.txt` | Apache-2.0 | 繁体转简体单字表，`plugin/src/t2s_table.rs` 由它生成 |
