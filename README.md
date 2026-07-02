# cloud-integration-assessment

一个 [Claude Code](https://docs.claude.com/en/docs/claude-code) / Claude Agent Skill：根据合作方提供的**设备功能清单**（飞书电子表格或飞书文档），自动生成完整的**云对云（C2C）接入方案评估文档**并写回飞书。

生成的文档包含：

- miot-spec 标准库服务/属性映射方案
- 小爱语音控制能力覆盖对比
- 必选 Spec 覆盖验证
- 状态互斥与约束逻辑分析
- 云对云对接技术要点 & 待确认事项

## 触发词

`云对云接入`、`云接入方案评估`、`云接入文档`、`c2c 接入`、`合作方接入评估`

## 用法

```
/cloud-integration-assessment <数据源URL或token> [sheetID] <品类中文名> <合作方名称>
```

- **数据源**：飞书电子表格 token/URL 或飞书文档 token/URL
- **sheetID**：仅电子表格需要，文档形式省略
- **品类中文名**：如 `冰箱`、`蒸汽烤箱`、`洗衣机`
- **合作方名称**：如 `美诺`、`海信`、`博世`

示例：

```
# 电子表格
/cloud-integration-assessment <token> <sheetID> 冰箱 美诺

# 飞书文档
/cloud-integration-assessment <docToken> 蒸汽烤箱 美诺
```

## 依赖的 MCP Server

这个 skill 通过下列 MCP 工具工作，使用前需在环境中配置好：

| MCP Server | 用途 |
|-|-|
| `feishu-mcp-pro` | 读取飞书表格/文档，创建并写入评估文档 |
| `miot-spec` | 查询品类标准库服务、属性、设备定义 |
| `xiaoai-search` | 查询品类小爱语音控制能力 |

> 这些是内部 MCP server，仅在配置了对应服务的环境中可用。

## 安装

把 skill 目录拷到你的 skills 目录即可：

```bash
git clone https://github.com/kayiha/cloud-integration-assessment-skill.git
cp -r cloud-integration-assessment-skill/skills/cloud-integration-assessment \
      ~/.claude/skills/
```

之后重启 Claude Code，`/cloud-integration-assessment` 即可用。

## License

MIT
