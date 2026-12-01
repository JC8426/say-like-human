# 取用说明

`hypo-exp/` 是 Hypo-Expression 技能目录的原样副本。

| 项目 | 内容 |
| --- | --- |
| 上游仓库 | https://github.com/HypoxanthineOvO/Hypo-Expression |
| 作者 | HypoxanthineOvO |
| 版本 | 1.3.0 |
| 提交 | 063ebe5f3a54647f2eb9b6d5aaf8ca8026c8e90d（2026-10-28） |
| 取用范围 | 上游的 `skills/hypo-exp/` 整个目录 |
| 许可 | MIT，全文见 `hypo-exp/LICENSE` |

## 与上游的差别

- `SKILL.md` 改名为 `UPSTREAM_SKILL.md`，避免被客户端当作第二个技能重复注册。文件内容没有改动。
- 加入了上游仓库根目录的 `LICENSE`。
- 其余文件未修改，目录结构保持不变，文件之间的相对链接照常可用。
- 上游的扫描脚本 `scripts/scan_expression.py`、文档和评测材料没有取用。

## 更新方法

从上游取新版本时，用新的 `skills/hypo-exp/` 整体替换本目录，重新执行上面的改名，并更新本表中的版本和提交号。不要在本目录内直接修改文件；Johnny 自己的规则写在上一级的 `layer1-conversation.md` 和 `layer2-*.md` 里。
