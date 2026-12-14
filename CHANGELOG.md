# Changelog / 更新日志

All notable changes to this project are documented here.
本项目的所有重要变更均记录于此。

The format is based on Keep a Changelog, and this project adheres to
Semantic Versioning. 格式基于 Keep a Changelog，项目遵循语义化版本。

## [0.1.0] - 2026-12-14

### Added / 新增

- Initial public repository for the Literature Nobel-track topic
  'Ersi Sotiropoulos and contemporary Greek fiction: fragmented sensory prose,
  the Cavafy 1897 Paris subject, and the long Nobel track.' Born in Patras
  (1953 per German Wikipedia/Polirom; 1954 per Fondation Jan Michalski); studied
  philosophy and cultural anthropology in Florence; Greek cultural attaché in
  Rome; Iowa IWP; 2024 James Merrill House Fellow; 2026 Jan Michalski residency.
  Zigzag through the Bitter-Orange Trees (Greek 1999; Peter Green trans.,
  Interlink 2006) won both the Greek National Prize for Best Novel and the
  Diavazo National Critics Award in 2000; the 2007 Plevris censorship dispute
  and 2009 return to school libraries; Eva (2009; Athens Academy Prize 2011);
  What's Left of the Night (2015; Cavafy's 1897 Paris; Prix Méditerranée
  Étranger 2017; Karen Emmerich trans., 2019 ALTA National Translation Award);
  translated into 15+ languages; listed as a Nobel favorite in 2024/2025,
  never awarded.
  文学诺奖轨道课题「埃尔西·索特罗普洛斯与希腊当代小说：断裂感知散文、
  卡瓦菲斯 1897 巴黎题材与长期诺奖轨道」。生于帕特雷（德语维基/Polirom
  记 1953，Jan Michalski 基金会记 1954）；佛罗伦萨学哲学与文化人类学；
  曾任希腊驻罗马文化参赞；爱荷华 IWP；2024 James Merrill House 驻院；
  2026 Jan Michalski 驻留。《苦橙树丛间的之字形》（希语 1999，Peter Green
  英译 2006）2000 年同获希腊国家小说奖与 Diavazo 评论家奖；2007 年
  Plevris 审查争议、2009 年重回学校图书馆；《伊娃》（2009，2011 雅典学院
  最佳小说奖）；《夜之残余》（2015，卡瓦菲斯 1897 巴黎，2017 Prix
  Méditerranée Étranger，Karen Emmerich 译获 2019 ALTA 国家翻译奖）；
  译入 15+ 语言；2024/2025 列为诺奖热门，迄今未获奖。
- Chinese README.md and aligned English README.en.md.
  中文 README.md 与逐条对齐的英文版 README.en.md。
- Lean 4 open-problem stub Topic.lean (namespace NobelDaily; candidateStatement
  placeholder; `sorry` open goal, NOT proved). Literature has no mathematical
  formalization here; the stub is kept for repository consistency.
  Lean 4 开放命题存根 Topic.lean（namespace NobelDaily；candidateStatement
  占位；`sorry` 为开放目标，未完成证明）。文学无数学形式化，stub 仅为
  仓库一致性保留。
- lakefile.toml (lean_lib NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore, this CHANGELOG.md.
  lakefile.toml（lean_lib NobelDaily）、lean-toolchain
  （leanprover/lean4:v4.37.0-rc1）、.gitignore 与本 CHANGELOG.md。

### Honesty note / 诚实边界

'有望获奖' 是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；
云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
'Nobel-worthy' here is a topic-selection judgment based on public visibility and
influence; it is not a prize prediction and reports no original research. The
cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not
guaranteed, and `sorry` does not mean a proof has been completed.
