# AGENTS.md

边狱巴士(Limbus Company)自动汉化工具:单文件 Python 脚本,扫描游戏韩文资源中
零协汉化组(LLC_zh-CN)未覆盖的内容,调用 OpenAI 兼容大模型 API 翻译为简体中文,
与零协译文合并成完整语言包输出到游戏 `Lang/ai/`。仅依赖 Python 3.10+ 标准库,
无任何第三方包。

## 常用命令

- 语法检查: `python -m py_compile limbus_loc.py`
- 命令总览: `python limbus_loc.py help`(help <命令> 看单命令详情)
- 连通测试: `python limbus_loc.py test`
- 扫描语料: `python limbus_loc.py scan`(清单写入 logs/scan_report.json)
- 翻译:     `python limbus_loc.py translate [--file 子串] [--dry-run]`
- 一键流程: `python limbus_loc.py run`(scan + translate + 自动合并零协包)
- 打包分发: `python limbus_loc.py pack [--out 路径]`(输出 dist/*.zip;
  zip 根目录即语言包内容,附《使用说明.txt》,发布用 `gh release create` 附上 zip;
  **Release 版本号一律用 YYYYMMDD 日期**(如 20260927),不用 v1.x,
  **标题只写日期本身**(如 `gh release edit 20260927 --title 20260927`),不加前置名称)
- 无 pip install;正式翻译前先 `--dry-run` 估算批次与费用

## 项目布局

- `limbus_loc.py` — 全部逻辑(单文件,约 1740 行)
- `glossary.json` — 用户术语表(131 条);`_invalidate_if_contains` 列出的废弃错译会触发缓存剔除
- `translatable_keys.json` — 可翻译字段白名单(49 个;`model`/`id` 永不翻译)
- `config.json` — 运行配置,**含明文 API key**(缺失时由 config.example.json 自动生成)
- `cache/translations.json` — 字符串级翻译缓存;`cache/glossary_official.json` — 从零协包自动抽取的译名表
- `untranslated/` — 语料副本;`logs/` — 各类报告;`dist/` — 分发包输出
- 游戏侧(经 Steam libraryfolders.vdf 自动探测):`kr/` 与 `Lang/LLC_zh-CN/` 只读,
  翻译输出到 `Lang/ai/`;游戏内把 `Lang/config.json` 的 `"lang"` 改为 `"ai"` 生效

## 硬性约束(改代码前必读)

1. **绝不写 `kr/` 与 `LLC_zh-CN/`** — 全程只读;零协译文不得被修改或转发
   (pack 会自动排除零协已完整覆盖的文件;零协包未安装时 scan/translate/pack
   自动降级为全量翻译,`locate_game_dirs(..., require_zh=False)` 返回 zh=None)
2. **零协译文永远优先于 AI 译文** — 落后文件条目级叠加(零协旧译保留,AI 只补缺);
   零协补齐后整体回填替换 AI 版
3. **`model`/`id` 是资源标识符,禁止翻译** — 仅白名单字段且值含韩文才送翻。
   白名单新增字段前**先对照官方包**:官方在 `LLC_zh-CN` 里翻译了它才能进白名单。
   实测案例:`relatedChapterText` 官方译作"第2次 瓦尔普吉斯之夜",是可翻文本;
   `ScenarioModelCodes-AutoCreated.json` 的 `id` 官方仍保留韩文(资源名),不能翻
4. 缓存键 = sha1(字段名 + 原文 + 命中的用户术语);改 glossary.json 相关条目自动失效,
   无需 `--force` 全量重翻
5. 译文必须过校验:标签/占位符/换行数与原文一致、无残留韩文;失败自动重试,仍败回退原文
6. 名称类字段(speaker/name 等)整条命中术语时直接套官方译名,不经模型

## 更新时序(游戏更新 + 零协跟进)

- scan 按 id/key 集合判定:缺失(新文件)与落后(缺条目);不看句子内容,
  零协改写旧句不会触发重翻,终态由零协更新后 merge 自动回填
- merge:官方完整文件整体采用零协版,落后文件条目级叠加;
  `untranslated/` 中零协已覆盖或韩文源已删除的文件自动清理
- 韩文源不含任何韩文字符串的空壳文件(如空 dataList)视为无可翻内容:
  scan 跳过并清理,不进 untranslated/、不进 pack

## 新内容波后质检(术语收敛)

新章节的全新专名首发时模型自由选词,可能同词异译(前例:뿌이 一词 7 种译法)。
`run` 完成后:

1. **结构校验(必做)**:对齐 `untranslated/` 与 `ai/` 的每个字段,断言
   残留韩文 0、空译文 0、`id`/`model` 未被改动、产物文件不缺失。脚本能独立写出,
   但它是翻译运行的产物,校验另走一遍才有意义
2. **漂移检测**:把同文件/跨文件同韩文原文的多译法列出来,忽略标点空白差异,
   逐条标注**该译文是官方还是 AI 产出**(与官方 `LLC_zh-CN` 同 id 字段比对;
   官方包不存在该文件即全部是 AI)。**官方内部的不一致(呼吸法/血囊/忧郁/仇怨
   等)按官方优先原则保留,不修**;只有含 AI 产出的才需要处理
3. **同批台词歧义**:`BattleSpeechBubbleDlg.json` 与 `BattleSpeechBubbleDlg-walpu10.json`
   等文件里相同角色/相同触发条件的短台词,若上一轮译法不同,要判断是同一句的漂移
   (需统一)还是**故意区分的不同内容**(不改)。这两种在 `src == dst` 层看是相同的
4. 漂移的专名补进 `glossary.json` → 含该词的缓存自动失效重翻,无需 `--force`;
   系统性用词问题(如"层数 vs 次数"、**序号格式**)写进 `build_system_prompt` 规则
5. 甄别责任:ai/ 中与零协官方文本一致的"错译"(呼吸法/挑衅值/错愕 等)是官方
   优先原则下的保留项,不是本工具产出(缓存中该词为 0 即干净),**不要去修**
6. 校验器只拦硬错误(占位符/标签/韩文残留);提示词规则 6~11 是软约束,靠抽查兜底;
   新增失效词前先确认官方包是否本来就那么译(前例:E.G.O觉醒=官方对 각성 的合法译法,
   把 `E.G.O 발동` 固定到术语表即可防 AI 另写"E.G.O发动")

### 已实证的漂移案例(2026-11-12 / 2026-12-10)

| 原文 | AI 曾写 | 统一为 |
|---|---|---|
| 파멜라 / 파멜리 | 帕梅拉 / 帕梅利 混用 | 帕梅菈 / 帕梅莉(是**两个不同敌人**,id 1584/1585;帕梅菈 系 2026-11-13 零协定稿) |
| 쐐기 사무소 | 楔事务所 | 楔子事务所 |
| 표시용 | 显示用 | 标记用(官方用词) |
| E.G.O 발동 | E.G.O发动 | E.G.O觉醒(官方 174 处全用此写法) |
| 제10회 발푸르기스의 밤 | 第十届 / 第10届 | 第10次 瓦尔普吉斯之夜(官方序号格式=阿拉伯数字+原单位) |
| 횟수(状态效果) | 次数增加 / 次数减少 | 层数增加 / 层数减少(官方 层数减少 1240 处 vs 次数减少 0 处) |
| 최종·코인·합·스킬 위력 | 最终强度 / 硬币强度 / 拼点强度 | 最终威力 / 硬币威力 / 拼点威力(官方对应写法 1176·1927·1483 处,「强度」写法均为 0) |
| 밀랍날개 | 蜡翅膀 | 蜡翼(与 E.G.O 名「不稳定开花 E.G.O::蜡翼」统一) |
| 사완 | 未统一 | 巳臂(官方 `glossary_official` 与零协文本一致) |
| 환상 해석 | 未统一 | 异想解析(官方 `LimtochessUI` 用词) |
| 흑수 사 / 흑수 오 | 黑兽-巳 / 黑兽-午(紧凑写法) | 黑兽 - 巳 / 黑兽 - 午(官方带空格;97/15 处,紧凑写法 0 处) |

## 代码风格

- 仅标准库;JSON 输出 `ensure_ascii=False, indent=2`(缓存 indent=1)+ 换行结尾
- 配置读取用 `utf-8-sig` 容错(BOM);缓存写盘 = 临时文件 + `os.replace` 原子替换,每批落盘
- 用户可见文案与注释均为简体中文
- Ctrl+C:保存缓存后 `os._exit(130)` 立即退出,不被线程池拖住

## 测试方式

- 无正式测试框架。改逻辑后:`py_compile` → 真实数据 `scan` 回归 → 需要时用沙盒模拟:
  import limbus_loc 后 monkeypatch `UNTRANSLATED_DIR` / `LOG_DIR` /
  `OFFICIAL_GLOSSARY_PATH` 到临时目录,配假游戏目录跑 cmd_scan/merge/pack,
  **严禁**让沙盒写入真实 cache/、logs/、untranslated/
- 真实游戏路径:`D:\Program Files (x86)\Steam\steamapps\common\Limbus Company`

## 安全

- `config.json` 含明文密钥,已在 .gitignore;任何输出只显示密钥首尾片段
- 远程仓库:git@github.com:Noplch0/limbus-ai-localization.git(分支 main);
  面向玩家的分发渠道是 GitHub Release(附 dist zip),不是仓库本身

## 发布 Release(2026-11-12 流程实录)

1. `python limbus_loc.py pack` 生成 `dist/LimbusCompany_AI_CN_YYYYMMDD.zip`;
2. **校验 zip**:解开 zip 后与游戏 `ai/` 逐字节比对(60/60 一致才算通过);
   扫一遍包内非 `id`/`model` 字段是否还有韩文;确认没有 `config.json`、`cache/`、
   `logs/`、`untranslated/`、脚本本身;
3. `git add` 本次源码改动并 commit(先 `py_compile` 验证);
4. `git push origin main`;
5. `gh release create YYYYMMDD dist/LimbusCompany_AI_CN_YYYYMMDD.zip
   --title YYYYMMDD --notes-file <说明.md>`(说明正文结构照抄上一版:
   对应最新更新 / 本版内容 / 安装三步 / 还原 / 免责声明);
6. 核验 `gh release view YYYYMMDD --json tagName,name,assets`:确认 size、
   digest 与本地 zip 的 SHA256 一致、Latest 已置顶;
7. 删说明临时文件。

发布正文要与包内容一致:不要在正文里写包内不存在的内容(如未实装的人格、
错误的译名),否则要重新打包 + 重发。

## 清理项目时的判据

- `cache/`、`untranslated/`、`config.json`、`dist/*.zip`、`logs/` 最新报告:
  运行必需,**不删**;
- `__pycache__/`、`.tmp/`、`verify_*.py`、`drift_*.py` 等临时校验脚本:删(会被
  py_compile 重建,或用完即丢);
- `.zcode/`、`.zcodeignore`:已废弃(曾由 ZCode 生成,内容已合并进 AGENTS.md),
  顶层已清干净,不要重新引入;
- 清理工具一律走宿主 `mavis-trash`(回收站可恢复),**不要** `Remove-Item` 或
  `[System.IO.File]::Delete()` — 会被安全策略拦截。
