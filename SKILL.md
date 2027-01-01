---
name: qa-article-pipeline
description: Q&A拆文系列公众号发布包制作流水线。覆盖从读取《英语导游服务能力问与答》原文 → 生成Markdown拆文 → 生成公众号排版HTML → 更新发布索引的完整流程。触发场景：制作导游考试Q&A拆文、生成公众号发布包、按主题聚类导游口试200问。
agent_created: true
---

# Q&A拆文系列公众号发布包制作流水线

> 适用账号：金玉满屋97（微信公众号）
> 内容定位：辽宁考区导游资格证备考 — 《英语导游服务能力问与答（第二版）》导游口试200问拆文（书本178题+时事内容）
> 目标受众：辽宁考区导游资格证备考人员

---

## 一、完整流水线概览

```
英语导游服务能力问答_全书汇总.md（题目原文）
    ↓
按主题聚类选题（4-6题/篇）
    ↓
生成 Markdown 拆文（前言+每题中文要点+英文框架+记忆口诀+考场提醒+终极对比表+下期预告）
    ↓
生成公众号排版 HTML（固定CSS样式）
    ↓
更新 Q&A拆文系列_发布索引.md
    ↓
写入 memory（日期文件 + MEMORY.md）
```

---

## 二、文件命名规范

| 文件类型 | 命名格式 | 示例 |
|---------|---------|------|
| Markdown拆文 | `Q&A拆文_XX_主题.md` | `Q&A拆文_01_应急处理5大高频题.md` |
| 公众号HTML | `Q&A拆文_XX_主题_公众号版.html` | `Q&A拆文_01_应急处理5大高频题_公众号版.html` |
| 发布索引 | `Q&A拆文系列_发布索引.md` | 固定文件名 |
| 题目原文 | `英语导游服务能力问答_全书汇总.md` | 固定文件名 |

---

## 三、拆文 Markdown 结构规范

每篇拆文必须包含以下模块（按顺序）：

```markdown
# 导游考试｜[主题]｜[副标题]

> 摘要：[一句话概括本篇内容]

---

## 前言
[引入语：说明本篇拆解哪几题、按什么逻辑排列、给读者什么]

---

## ① [第1题标题]（Q编号）

**Q编号：题目原文中文**

### 中文要点
1. **要点标题**——详细解释
2. ...

### 英文框架
1. English point 1
2. ...

### 记忆口诀
**[箭头链口诀]**

（口诀解释文字）

> 💡 **考场提醒**：[高频丢分点+口试技巧]

---

## ② [第2题标题]（Q编号）
[同上结构]

---

## 终极对比表（或终极记忆表）

| 题目 | 场景 | 关键词链条 | 核心原则 |
|------|------|-----------|---------|
| ... | ... | ... | ... |

**核心规律**：[总结本篇题目的共同规律]

---

## 下期预告

**Q&A拆文XX · [下期主题]**——[题号]，[一句话介绍]。

关注「金玉满屋97」，每周3篇导游考试干货，陪你看完导游口试200问。

---

*本文内容来源于《英语导游服务能力问与答（第二版）》，金玉满屋97整理发布，仅供备考参考。*
```

---

## 四、公众号HTML排版规范

### 4.1 CSS 样式（固定，不可改动）

```html
<style>
body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif; line-height: 1.8; color: #333; max-width: 680px; margin: 0 auto; padding: 20px; background: #f5f5f5; }
.container { background: #fff; padding: 24px; border-radius: 8px; }
h1 { font-size: 22px; font-weight: bold; color: #1a1a1a; margin-bottom: 8px; line-height: 1.4; }
.subtitle { font-size: 14px; color: #666; margin-bottom: 24px; padding-bottom: 16px; border-bottom: 1px solid #eee; }

/* 题号标题 - 红色 */
.section-title { font-size: 18px; font-weight: bold; color: #c00000; margin-top: 28px; margin-bottom: 12px; padding-left: 12px; border-left: 4px solid #c00000; }

/* 题目框 - 黄色 */
.question-box { background: #fff8e1; border-left: 4px solid #ffc107; padding: 12px 16px; margin: 12px 0; font-size: 15px; color: #5d4037; }

/* 英文框 - 蓝色 */
.english-box { background: #e3f2fd; border-left: 4px solid #2196f3; padding: 12px 16px; margin: 12px 0; font-size: 14px; color: #1565c0; line-height: 1.7; }
.english-box ol { padding-left: 20px; }
.english-box li { margin-bottom: 6px; }

/* 中文要点框 - 灰色 */
.chinese-points { background: #f5f5f5; padding: 12px 16px; margin: 12px 0; border-radius: 4px; }
.chinese-points ol { padding-left: 20px; color: #333; }
.chinese-points li { margin-bottom: 8px; }

/* 口诀框 - 黄色虚线 */
.mnemonic-box { background: #fffde7; border: 2px dashed #f9a825; padding: 16px; margin: 16px 0; text-align: center; border-radius: 6px; }
.mnemonic-main { font-size: 24px; font-weight: bold; color: #f57f17; letter-spacing: 8px; margin-bottom: 8px; }
.mnemonic-sub { font-size: 13px; color: #795548; }

/* 考场提醒框 - 绿色 */
.tip-box { background: #e8f5e9; border-left: 4px solid #4caf50; padding: 12px 16px; margin: 12px 0; font-size: 13px; color: #2e7d32; }
.tip-box strong { color: #1b5e20; }

/* 对比表格 - 蓝色表头 */
.compare-table { width: 100%; border-collapse: collapse; margin: 16px 0; font-size: 13px; }
.compare-table th { background: #1976d2; color: #fff; padding: 10px; text-align: left; font-weight: 600; }
.compare-table td { padding: 10px; border-bottom: 1px solid #e0e0e0; }
.compare-table tr:nth-child(even) { background: #f5f5f5; }

/* 下期预告 - 紫色 */
.next-box { background: #f3e5f5; border-left: 4px solid #9c27b0; padding: 12px 16px; margin: 20px 0; font-size: 14px; color: #6a1b9a; }

/* 免责声明 */
.footer { font-size: 12px; color: #999; text-align: center; margin-top: 24px; padding-top: 16px; border-top: 1px solid #eee; }
</style>
```

### 4.2 HTML 结构模板

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>[上面完整的CSS]</style>
</head>
<body>
<div class="container">

<h1>[文章标题]</h1>
<div class="subtitle">[题号列表] · 中英对照+记忆口诀</div>

<div class="question-box" style="background:#e8eaf6; border-left-color:#3f51b5; color:#283593;">
<strong>摘要</strong>：[一句话摘要]
</div>

<!-- 前言 -->
<p>[前言内容]</p>

<!-- 第1题 -->
<div class="section-title">① [题目标题]（Q编号）</div>
<div class="question-box">[题目原文]</div>
<div class="chinese-points">[中文要点]</div>
<div class="english-box"><strong>English Framework</strong>[英文框架]</div>
<div class="mnemonic-box">[口诀]</div>
<div class="tip-box">[考场提醒]</div>

<!-- 终极对比表 -->
<div class="section-title" style="border-left-color:#1976d2; color:#1565c0;">终极对比表</div>
<table class="compare-table">[表格内容]</table>

<!-- 下期预告 -->
<div class="next-box">[下期预告内容]</div>

<p>关注「金玉满屋97」，每周3篇导游考试干货，陪你看完导游口试200问。</p>

<div class="footer">[免责声明]</div>

</div>
</body>
</html>
```

---

## 五、记忆口诀格式规范

口诀使用**箭头链**格式：

```
**关键词1 → 关键词2 → 关键词3**

（关键词1解释→关键词2解释→关键词3解释）
```

- 箭头用 `→`（Unicode箭头，不是 `->`）
- 解释文字用括号括起
- 口诀主体字体加大、加粗、居中（通过 `.mnemonic-main` CSS实现）

---

## 六、题目原文读取规范

题目原文存放在：
```
C:\Users\Administrator\WorkBuddy\Claw\英语导游服务能力问答_全书汇总.md
```

读取方式：
1. 用 `grep -n` 定位题目行号（搜索 `### Q编号` 或 `### 应变Q编号`）
2. 用 `Read` 工具读取对应行号范围（通常 `---` 分隔符之前的内容）

题目分两部分：
- **Part I**：地陪服务流程与规范（Q1–Q41）
- **Part II**：应变能力处理（应变Q1–Q40）

---

## 七、发布索引更新规范

文件：`Q&A拆文系列_发布索引.md`

更新时：
1. 找到对应行（`| XX | 主题 | 题号 | ⏳ 待生成 |`)
2. 替换为 `| XX | 主题 | 题号 | ✅ 已生成 |`

---

## 八、Memory 写入规范

每完成一篇拆文，立即写入 memory：

1. 检查 `C:\Users\Administrator\WorkBuddy\Claw\.workbuddy\memory\YYYY-MM-DD.md` 是否存在
2. 不存在则创建，存在则追加
3. 写入内容格式：
   ```
   - 完成拆文XX：[主题]（[题号]）
     - 文件：Q&A拆文_XX_主题.md + 公众号版.html
     - 逻辑：[一句话说明排列逻辑]
     - 口诀：[各题口诀摘要]
     - 更新发布索引：拆文XX ✅已生成
   ```

---

## 九、已发布拆文索引

| # | 主题 | 题号 | 状态 |
|---|------|------|------|
| 01 | 应急处理5大高频题 | 应变Q1/Q3/Q7/Q17/Q29 | ✅ |
| 02 | 证件丢失4种情况对比 | 应变Q18/Q19/Q20/Q32 | ✅ |
| 03 | 火灾预防与自救 | 应变Q5/Q6 | ✅ |
| 04 | 接团准备5道必背题 | Q1/Q2/Q3/Q4/Q5 | ✅ |
| 05 | 团队住宿4大纠纷处理 | 应变Q9/Q16/Q25/Q35 | ✅ |
| 06 | 餐饮问题处理全攻略 | Q14/应变Q8/Q22/Q31/Q34 | ✅ |
| 07 | 行程变更怎么办 | 应变Q12/Q13/Q14/Q20 | ✅ |
| 08 | 送团与误机处理 | Q19/Q39/应变Q17/Q26 | ✅ |
| 09 | 全陪职责专题 | Q20/Q21/Q22/Q24/Q25 | ✅ |
| 10 | 游客个人特殊要求 | 应变Q10/Q28/Q36/Q37/Q38 | ✅ |
| 11 | 交通安全预防 | 应变Q23/Q29/Q30 | ✅ |
| 12 | 欢迎辞与城市概况 | Q5/Q6 + 实战模板 | ✅ |
| 13 | 接团与入住酒店 | Q4/Q7/Q11/Q13 | ✅ |
| 14 | 景点游览与团队管理 | Q10/Q12/Q15 | ✅ |
| 15 | 离店与送站服务 | Q16/Q19/Q39 | ✅ |

> 随发布进度持续更新

---

## 十、常见错误与注意事项

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| 口诀格式不对 | 用了 `->` 而非 `→` | 必须用 Unicode 箭头 `→` |
| 英文框架编号错误 | 中英文要点数量不一致 | 生成前核对原文要点数量 |
| 表格对齐错误 | Markdown 表格单元格内有换行 | 表格内容必须单行 |
| 考场提醒遗漏 | 只答要点不答技巧 | 每道题必须附考场提醒 |
| 发布索引未更新 | 生成后忘记更新 | 生成HTML后立即更新索引 |

---

## 十一、自动化建议

### 11.1 批量生成

如果要多篇一起生成，建议：
1. 先规划好每篇的主题和题目聚类
2. 按索引顺序逐篇生成（避免跳号）
3. 每生成一篇立即更新索引

### 11.2 公众号发布

当前环境未配置微信API，无法自动推送到草稿箱。

手动发布步骤：
1. 打开 HTML 文件
2. 复制 `<div class="container">` 内的所有内容
3. 粘贴到公众号编辑器
4. 或提取 HTML 代码直接粘贴到后台

---

## 十二、公众号运营改进规则（2026-07-20 运营专家诊断，强制执行）

账号"金玉满屋97"为**未认证订阅号**，后台数据（2026-07-19）显示昨日阅读 15、分享 1、赞/藏/留言 0，全部指标下跌。**核心瓶颈：订阅号消息被折叠不推送 + 粉丝无星标 + 已有 11 条关键词回复未露出。** 自 #34 起，每篇文章必须落实以下规则：

### 12.1 每篇必加「星标引导头」+「关键词钩子尾」

- **头（橙色框，放 h1 标题后）**：提醒"点击右上角「…」→「设为星标」，否则折叠后刷不到最新文章"
- **尾（绿色框 + 紫色框，放全文结尾）**：引导回复关键词 + 互动提问
- 标准模板见 `C:\Users\Administrator\WorkBuddy\Claw\公众号文章头尾模板_星标+关键词.md`（含 Markdown / 公众号 HTML 双版），**直接复制套用，不要重新发明**
- 模板里关键词示例：【200问】【断桥】【大纲】【每日一练】——发布前必须确认后台已配置对应自动回复

### 12.2 标题必须带搜索关键词

口试/备考类搜索词是订阅号生命线。标题须含其一：
- 「2026辽宁导游考试」「导游口试200问」「辽宁英文导游证」
- 具体景点/题型词如「鸭绿江断桥导游词」「领队退税」「散客服务」

### 12.3 固定发文节奏 + 互动型内容

- 每周固定 3 篇（建议周三/周五/周日），培养用户预期
- 每周至少穿插 1 篇"互动型"内容（投票/每日一题/留言提问），破 0 互动、拉收藏与分享
- 站外引流（视频号/小红书/抖音/B站）结尾放公众号二维码或口播"完整资料关注【金玉满屋97】"

### 12.4 已规划选题参考

`C:\Users\Administrator\WorkBuddy\Claw\下周选题计划_2026-07-21.md`：#34 领队退税与归国服务（Q090-Q093）/ #35 散客服务（Q104-Q107）/ 周日互动投票特辑。

---

## 十三、内容用语规范（考试类须得体庄重，全局强制）

> 来源：用户 2026-07-22 明确——"不能当附属品这种词语不能用在大雅之堂上，考试就是大雅"。此规则对**所有公众号文章、所有号**（如「金玉满屋97」）强制生效，不限于本项目，生成阶段即内置校验。

- **禁用清单（示例）**：随意口语化、轻佻措辞——「不能当附属品」「把面试当附属品」「栽在/栽在了」「翻车」「挂了/挂掉/挂面试」「砸在」「晾在一边」「白干」「踩坑/最大的坑」等。
- **规范替换**：「过度偏重笔试而轻视面试」「在面试上失利」「投入笔试」「忽视面试」「前功尽弃」「认知误区」等庄重表述。
- **适用范围**：标题、正文、文件名、编者按、推文导语一律适用。
- **生成时自检**：每生成一篇，通读标题与正文，确认无上述禁用词；若原文/用户口述含此类词，落笔时自动转成规范表述，不原样照搬。

---

*最后更新：2026-07-22*
