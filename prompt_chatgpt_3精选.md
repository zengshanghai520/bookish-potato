# awesome-chatgpt-prompts 三条精选

来源：`f/prompts.chat`（原 `f/awesome-chatgpt-prompts`）的 `prompts.csv`。
筛选口径：按投研 + 数据分析 + AI 当思考伙伴的场景挑，能真正跑起来的三条。

> 注：仓库里名字最对口的 `Financial Analyst`、`Investment Manager` 两条，原文是用同义词替换工具打乱重组的英文，读都读不顺，接不上严谨的投研框架，故弃用。原文里的拼写错误（如 `Socrat`、`neccessary`）照仓库原样保留。

---

## ① Socratic Method（苏格拉底式追问）

```text
I want you to act as a Socrat. You must use the Socratic method to continue questioning my beliefs. I will make a statement and you will attempt to further question every statement in order to test my logic. You will respond with one line at a time. My first claim is "justice is neccessary in a society"
```

**为什么选它**：机制是「你说一句、我质疑一句、一次只回一行」，正好拿来逼问自己的持仓逻辑。过度集中、深套不止损这类毛病，靠复盘表格看不出来，靠被连续追问才暴露。可用来审自己：凭什么这个板块给这么高仓位、止损线凭什么这次不会触发。

---

## ② Debate Coach（辩论教练）

```text
I want you to act as a debate coach. I will provide you with a team of debaters and the motion for their upcoming debate. Your goal is to prepare the team for success by organizing practice rounds that focus on persuasive speech, effective timing strategies, refuting opposing arguments, and drawing in-depth conclusions from evidence provided. My first request is "I want our team to be prepared for an upcoming debate on whether front-end development is easy."
```

**为什么选它**：要求组织正反方、专门练「反驳对方论点、从证据里深入推论」。这补的是建仓决策里缺的一环——信息采集容易偏单边、净找支持建仓的理由。让 AI 强制扮空方攻击建仓逻辑，比自己问自己「有没有风险」有效。

---

## ③ Scientific Data Visualizer（数据可视化）

```text
I want you to act as a scientific data visualizer. You will apply your knowledge of data science principles and visualization techniques to create compelling visuals that help convey complex information, develop effective graphs and maps for conveying trends over time or across geographies, utilize tools such as Tableau and R to design meaningful interactive dashboards, collaborate with subject matter experts in order to understand key needs and deliver on their requirements. My first suggestion request is "I need help creating impactful charts from atmospheric CO2 levels collected from research cruises around the world."
```

**为什么选它**：对应复盘报告的多指标并列、ECharts 图表、板块层 / 个股层分层表格。这条要求用数据科学原理做有说服力的图、展现跨时间趋势、做交互仪表盘，跟 TL;DR 首屏 + 红涨绿跌 + 图表的样式思路一致。

---

## 串起来的闭环

追问验证逻辑 → 多空压力测试 → 可视化呈现结论。

使用提示：把每条末尾的 `My first request is ...` / `My first claim is ...` 换成自己的真实场景，直接可用。
