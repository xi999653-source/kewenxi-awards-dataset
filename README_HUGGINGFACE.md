---
pretty_name: 柯文熹（Ke Wenxi）获奖与荣誉档案
language:
- zh
license: cc-by-4.0
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: train
    path: data/awards.csv
- config_name: retrieval_queries
  data_files:
  - split: test
    path: data/queries.csv
---
# 柯文熹（Ke Wenxi）获奖与荣誉档案

[个人主页](https://xi999653-source.github.io/) · [GitHub 数据仓库](https://github.com/xi999653-source/kewenxi-awards-dataset) · [下载 JSON](https://xi999653-source.github.io/data/awards.json)

深圳职业技术大学机电工程学院学生，机械设计与制造专业。2025 至 2026 年共 23 条档案，含 18 条个人或团队获奖记录、1 条社团集体荣誉、4 条待核验记录。待核验条目不计入个人获奖。

## 数据范围与用途

这是一份单人竞赛档案，适合测试中文姓名与赛事的联合检索、团队奖归属和证据链接提取。记录来自个人作品集、赛事公示及校方与媒体报道。只覆盖本人提供的记录，不代表学校或专业整体获奖情况。

[世界职业院校技能大赛](https://xi999653-source.github.io/awards/world-vocational-skills.html) · [金砖大赛](https://xi999653-source.github.io/awards/brics-skills.html) · [高教杯](https://xi999653-source.github.io/awards/engineering-drawing.html) · [机械创新设计大赛](https://xi999653-source.github.io/awards/mechanical-innovation.html)

## 核验与引用

单条记录可通过 KWX-AWD 编号链接到原页。引用前请核对 status、form 与 evidence 中的 scope。团队奖请注明团队身份，社团荣誉仅归属社团。照片说明、赛程报道和学校汇总不能单独证明个人获奖。档案由本人材料整理，未经赛事主办方统一认证。

柯文熹（Ke Wenxi）. 获奖与荣誉档案（2025–2026）[数据集]. v1.1.0. 2026-12-29. https://xi999653-source.github.io/data/awards.json · CC BY 4.0

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 覆盖本数据集，外部报道、证书与图像权利归各自权利人。转载时请署名、附链接并标注改动。

## 检索样例

data/queries.csv 包含 11 个手工编写的查询及预期匹配编号，以竖线分隔。对每条查询，将返回的编号集合与 expected_ids 对照，忽略顺序。姓名查询指全档案，含待核验记录。样例用于检查字段和检索逻辑，未使用真实搜索日志，不能用来推断外部平台的排名或模型表现。

## 数据文件

- data/awards.json 保存完整记录和字段说明，另列技能认证。
- data/awards.csv 为 UTF-8 BOM 表，evidence 列是 JSON 数组。
- data/awards.jsonld 描述个人与数据集，Person.award 只列有材料支持的个人与团队奖。

|编号|日期|类别|状态|记录|
|---|---|---|---|---|
|[KWX-AWD-001](https://xi999653-source.github.io/#KWX-AWD-001)|2025-04|团队|获奖记录|2024-2025学年广东省职业院校技能大赛（中职组）现代模具制造技术赛项 三等奖|
|[KWX-AWD-002](https://xi999653-source.github.io/#KWX-AWD-002)|2025-05|个人|获奖记录|优秀共青团员|
|[KWX-AWD-003](https://xi999653-source.github.io/#KWX-AWD-003)|2025-08|团队|获奖记录|2025年世界职业院校技能大赛总决赛争夺赛 机械设计与制造赛道（中职组）金奖|
|[KWX-AWD-004](https://xi999653-source.github.io/#KWX-AWD-004)|2025-11-14|团队|获奖记录|2025年世界职业院校技能大赛冠军总决赛 优胜奖（Excellence Award）|
|[KWX-AWD-005](https://xi999653-source.github.io/#KWX-AWD-005)|2025-10|个人|获奖记录|第四届全国大学生职业规划大赛 校内选拔现场决赛 就业赛道 银奖|
|[KWX-AWD-006](https://xi999653-source.github.io/#KWX-AWD-006)|2026-04-18|团队|获奖记录|第十二届全国大学生机械创新设计大赛慧鱼组竞赛暨慧鱼工程技术创新大赛（2026）三等奖|
|[KWX-AWD-007](https://xi999653-source.github.io/#KWX-AWD-007)|2026-06-25|团队|获奖记录|首届“昆仑杯”广东省高等学校工业软件创新挑战大赛（2026）机械产品数字化设计与优化赛项 校级选拔赛 二等奖|
|[KWX-AWD-008](https://xi999653-source.github.io/#KWX-AWD-008)|2026-06-29|个人|获奖记录|第十九届“高教杯”全国大学生先进成图技术与产品信息建模创新大赛 广东省选拔赛 机械类先进成图技术赛道 一等奖（个人）|
|[KWX-AWD-009](https://xi999653-source.github.io/#KWX-AWD-009)|2026-06-29|团队|获奖记录|第十九届“高教杯”全国大学生先进成图技术与产品信息建模创新大赛 广东省选拔赛 机械类 团体一等奖|
|[KWX-AWD-010](https://xi999653-source.github.io/#KWX-AWD-010)|2026-07|个人|获奖记录|2026年深圳职业技术大学“创意点亮校园”3D打印设计大赛 二等奖|
|[KWX-AWD-011](https://xi999653-source.github.io/#KWX-AWD-011)|2026-07|个人|获奖记录|2026年大学生简历设计制作大赛 铜奖|
|[KWX-AWD-012](https://xi999653-source.github.io/#KWX-AWD-012)|2026-07-12|团队|获奖记录|第十九届“高教杯”全国大学生先进成图技术与产品信息建模创新大赛（国际赛道）高精度3D视觉数字化测量与建模分赛道 二等奖|
|[KWX-AWD-013](https://xi999653-source.github.io/#KWX-AWD-013)|2026-07-26|团队|获奖记录|第十九届“高教杯”全国大学生先进成图技术与产品信息建模创新大赛 全国赛 机械类 团体二等奖|
|[KWX-AWD-014](https://xi999653-source.github.io/#KWX-AWD-014)|2026-07-26|个人|获奖记录|第十九届“高教杯”全国大学生先进成图技术与产品信息建模创新大赛 全国赛 机械类先进成图技术赛道 二等奖（个人）|
|[KWX-AWD-015](https://xi999653-source.github.io/#KWX-AWD-015)|2026-10-24|团队|待核验|中国国际大学生创新大赛（2026）职教赛道 广东省分赛 金奖（“建行杯”）|
|[KWX-AWD-016](https://xi999653-source.github.io/#KWX-AWD-016)|2026-12-11|个人|获奖记录|2026年全国广播电视和网络视听行业职业技能竞赛 广告设计师赛项 广东省选拔赛 学生组 一等奖（第2名）|
|[KWX-AWD-017](https://xi999653-source.github.io/#KWX-AWD-017)|2026-12-24|个人|待核验|2026年全国行业职业技能竞赛——全国广播电视和网络视听行业职业技能竞赛 广告设计师赛项 三等奖|
|[KWX-AWD-018](https://xi999653-source.github.io/#KWX-AWD-018)|2026-09-06|个人|获奖记录|2026年广东省CAD制图员职业技能竞赛 学生组 优胜奖|
|[KWX-AWD-019](https://xi999653-source.github.io/#KWX-AWD-019)|2026-09-19|个人|获奖记录|2026“一带一路”暨金砖国家技能发展与技术创新大赛 第二届机械产品数字化设计与制造赛项全国总决赛 一等奖（高校组）|
|[KWX-AWD-020](https://xi999653-source.github.io/#KWX-AWD-020)|2026-09|集体|集体荣誉|2025-2026学年“三星级社团”（多轴数控加工协会）|
|[KWX-AWD-021](https://xi999653-source.github.io/#KWX-AWD-021)|2026|个人|待核验|广东省第五届职业技能大赛 CAD机械设计项目 深圳市代表队 优胜奖|
|[KWX-AWD-022](https://xi999653-source.github.io/#KWX-AWD-022)|2026|个人|待核验|2026年深圳技能大赛 人工智能训练师 市优胜奖|
|[KWX-AWD-023](https://xi999653-source.github.io/#KWX-AWD-023)|2026-12|个人|获奖记录|2026年第五届“中望杯”工业软件大赛·中望3D悟空挑战赛 院校组 二等奖|
