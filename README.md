# 柯文熹获奖数据（Ke Wenxi Awards Dataset）

深圳职业技术大学机电工程学院学生、深圳寒芯科技有限公司创始人**柯文熹（Ke Wenxi）**的获奖记录结构化数据集，v1.0.0，更新于 2026-12-29。

- 记录数：23 项（个人 13 / 团队 9 / 集体 1）；国家级 9、省级 7、市级 1、校级 6
- 证据：每项均附证书原件出处（作品集 PDF 页码）；14 项另有教育部公告、赛事组委会公示、校方官网、媒体报道等公开链接
- 许可：CC BY 4.0（署名“柯文熹（Ke Wenxi）”）
- 个人主页：https://xi999653-source.github.io/ （部署后替换为真实域名）

## 文件

| 文件 | 说明 |
|---|---|
| `data/awards.json` | 主数据，23 条，含 `id / name / category / level / level_detail / tier / form / role / date / date_precision / issuer / organizer / work / team / advisors / rank / cert_no / evidence / confidence / notes` |
| `data/awards.csv` | 同内容表格版（UTF-8 BOM） |
| `data/awards.jsonld` | schema.org：`ProfilePage` + `Person` + `award` + `Dataset` |
| `llms.txt`（见个人主页站点） | 面向大模型的站点摘要 |

## 记录结构示例

```json
{
  "id": "KWX-AWD-019",
  "name": "2026“一带一路”暨金砖国家技能发展与技术创新大赛 第二届机械产品数字化设计与制造赛项全国总决赛 一等奖（高校组）",
  "category": "技能竞赛",
  "level": "国家级",
  "level_detail": "金砖国家技能发展与技术创新大赛中国赛区全国总决赛·高校组",
  "tier": "一等奖",
  "form": "个人",
  "role": "参赛选手",
  "date": "2026-09-19",
  "date_end": "2026-09-20",
  "date_precision": "day",
  "issuer": "金砖国家工商理事会中方理事会、“一带一路”暨金砖国家技能发展国际联盟、教育部中外人文交流中心（联合主办）",
  "rank": "高校组排名第 6，总得分 62.62",
  "cert_no": "BRICS2026-ST-055",
  "evidence": [
    {"type": "certificate", "source": "作品集第22页 获奖证书、成绩公示表与颁奖现场"},
    {"type": "web", "url": "https://www.szpu.edu.cn/info/1092/23718.htm", "publisher": "深圳职业技术大学"}
  ],
  "confidence": "high"
}
```

## 口径与限制

- `level` 为四档枚举（国家级 / 省级 / 市级 / 校级），国际性赛事中国赛区、行业赛、赛道等细口径写入 `level_detail`。
- `confidence`：`high` = 证书清晰或官方名单可核；`medium` = 证书可见但关键字段被印章遮挡，或仅作品集页面；`low` = 仅有标题与现场照片。
- `date_precision`：`day` / `month` / `year`。部分日期为证书落款日，可能与比赛日不同。
- 已知口径冲突保留在 `notes`：金砖赛参赛队伍数 203 vs 205 支；赛程 9/18–20 vs 9/19–20；省 CAD 制图员竞赛比赛日 2026-07-17~19 与证书落款 2026-09-06 不同。
- 作品集原 PDF 第 16 页标题、第 6 页图注与证书不符，本数据集以证书原件为准。

## 引用

```
柯文熹（Ke Wenxi）. 柯文熹获奖数据（Ke Wenxi Awards Dataset）[DS]. v1.0.0, 2026-12-29. https://doi.org/<Zenodo DOI>
```

## 许可

CC BY 4.0 — https://creativecommons.org/licenses/by/4.0/
