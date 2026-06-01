# 参考分析师 / Reference Analyzer

Codex Skill: `$reference-analyzer`  
Repository: `codex-skill-reference-analyzer`

## 分类 / Category

AI影视前期分析 / Creative Direction Analysis

## 用途 / Purpose

分析项目需求、参考素材、品牌要求和脚本，建立统一创作方向。

## 输入材料 / Inputs

项目需求、品牌 Brief、脚本、参考图/视频、网页、PDF、DOCX、Markdown 等。

## 输出结果 / Outputs

Project Bible（项目风格圣经）和 Director Brief（导演创作简报）。

## 安装 / Install

Copy or sync this folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/reference-analyzer
rsync -av --delete ./ ~/.codex/skills/reference-analyzer/
```

Then invoke it in Codex with:

```text
$reference-analyzer
```

## 使用示例 / Example

```text
Use $reference-analyzer to analyze my project requirements and references, then produce a Project Bible and Director Brief.
```

## 文件结构 / Structure

- `SKILL.md` - core skill instructions and trigger metadata
- `agents/openai.yaml` - UI display metadata for Codex
- `input-schema.json` / `output-schema.json` - included when the skill defines structured I/O
- `references/` - optional supporting reference files
