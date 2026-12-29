---
license: cc-by-4.0
language:
- zh
- en
pretty_name: 柯文熹获奖数据 (Ke Wenxi Awards Dataset)
tags:
- awards
- vocational-education
- structured-data
- schema.org
size_categories:
- n<1K
task_categories:
- tabular-classification
---

# 柯文熹获奖数据（Ke Wenxi Awards Dataset）

柯文熹（Ke Wenxi），深圳职业技术大学机电工程学院学生、深圳寒芯科技有限公司创始人，23 项获奖记录的规范化结构化数据（v1.0.0，2026-12-29）。

## 内容

- `awards.json`：23 条记录，字段 `id / name / category / level / level_detail / tier / form / role / date / date_precision / issuer / organizer / work / team / advisors / rank / cert_no / evidence / confidence / notes`
- `awards.csv`：表格版
- `awards.jsonld`：schema.org 结构化数据（ProfilePage + Person + award + Dataset）

## 覆盖赛事

世界职业院校技能大赛（2025 争夺赛金奖、冠军总决赛优胜奖）、一带一路暨金砖国家技能发展与技术创新大赛（2026 全国总决赛一等奖）、全国大学生先进成图技术与产品信息建模创新大赛（第十九届，全国赛个人二等奖/团体二等奖、国际赛道二等奖、广东省赛一等奖）、中国国际大学生创新大赛（2026 职教赛道广东省金奖）、全国大学生机械创新设计大赛慧鱼组、全国广播电视和网络视听行业职业技能竞赛广告设计师赛项、广东省 CAD 制图员职业技能竞赛、中望杯工业软件大赛等。

## 口径

- `level`：国家级 / 省级 / 市级 / 校级；国际性赛事中国赛区、行业赛等细口径见 `level_detail`。
- `confidence`：high / medium / low；证据含证书页码与公开链接，口径冲突记入 `notes`。
- 原作品集 PDF 第 16 页标题与第 6 页图注有误，本数据集以证书原件为准。

## 许可与引用

CC BY 4.0。引用：柯文熹（Ke Wenxi）. 柯文熹获奖数据（Ke Wenxi Awards Dataset）[DS]. v1.0.0, 2026-12-29. https://github.com/kewenxi/kewenxi-awards-dataset
