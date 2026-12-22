# 模块化实现（组件库 + 时间线 + 快照）

结论先行：**这是一条流水线，不是一个片子。** 7 集共用同一套「片壳（chrome）+ 组件库 + 渲染机」，每集只新增 `config`（标的名、颜色语义、口径）+ `storyboard`（事件与卡点）+ 数据 + 少量专属模块。证据来自跨集截帧与封面对比（`D:\work area\bili_video\kospi_*.jpg`、`cover_BV*.jpg`、`ks_165.jpg`、`n_190.jpg`、`q_176.jpg`）。

## 1. 能看到了解到的模块化证据

| 证据 | 说明 |
|---|---|
| 7 集封面同一套式 | 黑底 + 发光双色全史折线 + 左上 3 行标题 + 巨型百分比 + 金色里程碑横线 + 旗标（上证 6124.04 / 恒生 33154.12 / 日经 72366.34），只是数据与文字换掉 |
| 同一套 HUD | 状态栏 `上证指数 SSE Composite Index | 湾林Studio`、大点位、日期、锚点胶囊、右栏 Top5 榜、水印，在每集都能找到 |
| 同一模块复用十几次 | 「穿越 3000 点 N 次」徽章、`第 N 次 突破 6000`、`较 20xx.xx.xx 最高 ±x%`、`N 天后见顶`、`N 个月`；「同期涨幅对比条」；「公告卡」「剪报卡」「仪表盘」「涨幅对比条形图」（`3780 亿 / 6.7 倍`、`41.02 万亿`） |
| 模块参数化 | 同一 EventCard 有 `政策 / 事件 / IPO / 数据` 4 种 tag；Hero 的锚点可切 `基点 / 最高 / 最低`；榜单标题会变（`当日涨跌` → `本周涨跌` → `较上市首日`）；Counter 的 kind 有 `crossings / nth / days / streak` |
| 数据条件开关 | 市值墙从 2007 年前后才满屏出现（此前个股 mcap 数据不足）；1990 年榜单只有 5 行、老八股只有 8 家——**不补假数据**，模块按有数据的行数渲染 |
| 系列在生长（extension） | 新集（KOSPI）出现之前没有的模块：照片卡（国会议事堂）、`96:0` 大数字、占比卡（SK 海力士 33% / 三星电子 37.5% / 其余 29.5%）、画中画小图。说明 kit 有版本，新的模块写进 `extras` 后再沉淀回 kit |
| 封面是同一渲染器出的 | 封面 = `Chart(全景)` + `BigPct` + `MilestoneLine` + 标题 → 说明图表组件可复用于不同版式 |

## 2. 组件清单（21 个通用 + 4 个结尾 + 素材）

### A. 片壳 Chrome
| 模块 | 内容 | 备注 |
|---|---|---|
| `GridBG` | 暗底 `#05080D` + 1px 网格 4–6% | 全程不变 |
| `StatusBar` | `{name} {nameEn} | {author}` | 30px muted，不变 |
| `Watermark` | 作者 + 平台 | 底部右，锁屏 |
| `SectionTitle` | `第二轮 大牛市` / `箱体时代` | 幕标题，4–8 字 |

### B. 数据模块 Data
| 模块 | props | 触发 |
|---|---|---|
| `MainChart` | `{mode:'line'|'candle'|'overview'|'inset', spanDays, series}` | 全程；相机驱动模式切换 |
| `TreemapWall` | `{tiles, cam, selected?, state:'normal'|'shatter'}` | 有 mcap 数据时铺底 |
| `TopNBoard` | `{title, rows:[{rank,logo,name,code,mcap,chg}], label}` | 右栏，常驻 |
| `CompareBars` | `{title, rows:[{name, pct}], unit}` | 「同期涨幅」：上证 +180% > 日经 +60% > 纳指 +47%… |
| `ShareBar` | `{items:[{name, value, note}], total}` | `3780 亿 vs 563 亿（6.7 倍）`、`两大集团 超七成` |
| `ArcGauge` | `{label, value, max, note}` | 两融余额 `1.87 万亿 · 2014.06 末的 4.6 倍` |
| `Counter` | `{kind:'crossings'|'nth'|'days'|'streak', level, from, to, unit}` | `114 次`、`第 1 次 突破 6000` |
| `Milestone` | `{value, label, span, style:'gold'|'green'}` | `4500 用时 28 个交易日`、`跌破 3500` |
| `BoardGrid` | `{title, sub, total, rows}` | 结尾「沪市市值百强」3 列 |

### C. 叙事模块 Story
| 模块 | props | 备注 |
|---|---|---|
| `HeroIndex` | `{date, value, anchor:{type:'base'|'high'|'low', date, pct}, tone}` | 左上；颜色随方向 |
| `EventCard` | `{tag, dateLabel, title, lines[]}` | 左栏；tag 配色：政策金 / 事件白 / IPO 蓝 / 数据红绿 |
| `NoticeCard` | `{title, body}` | `证监会 重申 …` 公告框：1px 边 + 标题 + 正文 |
| `NewspaperCard` | `{paper, date, headline, stamp}` | 剪报卡（报纸头 + 红色「警示」章），微旋转 |
| `SealCard` | `{text}` | 双层金框 + 旋转 -2°（`适度宽松`） |
| `Headline` | `{text, tone, size}` | `多杀多` / `泡沫破裂` / `千股跌停` / `恐慌踩踏`，110–140px |
| `BigPct` | `{value, note, sub}` | `+513%`、`-72.8%`，160–220px |
| `QuoteCard` | `{who, date, quote, tag}` | `李大霄：称 4572 点为「地球顶」` |
| `PhotoCard` | `{src, caption}` | 新闻照片 / 梗图（KOSPI 的国会议事堂、日经的二次元彩蛋） |
| `SelloffList` | `{rows:[{date, label, pct}]}` | 连续跌停日列表（`12.16 -9.91% 12.18 +7.42%`） |

### D. 空间特效 FX
`HaloRing`（椭圆环）、`Ray`（峰顶射线）、`Lightning`（闪电）、`Fireworks`、`Sparks`、`Shatter`（墙碎裂）、`Flash`、`Beam`（沪港通弧线桥 / 光柱）。

### E. 结尾 Ending
`Ledger`（`+3,549%` + 口径）、`CounterFinal`（`117 次`）、`BoardGrid`（百强）、`Credits`（来源 + 免责）。

### F. 素材 Assets
`logos/{code}.png`（128px 透明 PNG）、`flags/{country}.svg`、`newspapers/…png`、`photos/…jpg`。**素材目录和代码目录平级**——换一集只换 `data/assets/`。

## 3. 模块的接口（props 约定）

每个模块 = 一个纯函数组件：

```ts
type Beat = {
  t: number;                 // 出现秒
  in?: number;               // 进入动画秒（默认 0.18）
  hold?: number;             // 停留（默认按 next.t - t）
  module: keyof typeof MODULES;
  slot: Slots;               // 版式槽位
  props: Record<string, unknown>;
  fx?: Fx[];                 // 同帧特效（闪爆/粒子/碎裂）
};
```

槽位（一帧一处，天然防撞车）：

```ts
type Slots = 'hero' | 'leftRail' | 'rightRail' | 'stage' | 'overlay'
           | 'background' | 'corner' | 'credits';
```

规则：
- 同一槽位同一时间**只允许一个**模块；后来的替换前者（或先 `exit` 120ms 再进）。
- `hero` 永远在左上，`rightRail` 固定 Top5 榜；`leftRail` 是事件卡；`stage` 给图表/大标题；`overlay` 给公告/剪报/印章。
- `fx` 不与模块绑定死：同一个 `Fireworks` 可以被 `Milestone` 或 `Counter` 触发。
- 模块只读 `snapshot(date)`（见 §4），不自己取数、不硬编码字符串；文案全部来自 `storyboard`。

**示例（完整 beat）**：

```yaml
- t: 172.0
  module: HeroIndex
  slot: hero
  props: { anchor: lo0625, pct: +180 }
- t: 172.4
  module: BigPct
  slot: stage
  props: { value: "+180%", sub: "1 年 11 个月" }
  fx: [fireworks, haloRing]
- t: 174.2
  module: Chart  # 同时段相机拉远到全景
  props: { mode: overview, spanDays: 2200 }
```

## 4. 数据 -> 快照 -> 模块（单向数据流）

```ts
// 一次预计算，帧内 O(1)
type Snapshot = {
  date: string; idx: number; close: number; chgPct: number;
  retBetas: Record<'base' | 'high' | 'low', number>;      // 相对锚点
  board: TopRow[];       // 当日 TopN（缺数据则短）
  tiles: Tile[];         // 当日 mcap 面积 + 涨跌色（可带 '未上市'/'停牌'）
  crossings: number;     // 到当日为止的穿关次数
  spread: { cur: number; peak: number; trough: number };
};
```

- 输入：`raw/ohlc.json` + `raw/members.json`（每日 mcap 排名 + logo）+ `events.json` + `assets/`。
- 派生：`retBetas`、`crossings`、`drawdown`、`topNbyDate`、`streak`（见 `data-and-render.md` §3）。
- `frameAt(t)` → `date = dataDate(t)` → `snapshot(date)` → 把 `bean.props` 的引用值（如 `lo0625`）解析成 snapshot 里的数字。
- 所有格式化集中：`fmt.pct(2)` / `fmt.big()`（亿/万亿）/ `fmt.date('YYYY.MM.DD')` / `fmt.signed()`。模块不写 `toFixed`。

## 5. 工程骨架

```
src/
  kit/                      # 跨集共享（这里是「模块化」的核心）
    chrome/{GridBG,StatusBar,Watermark,SectionTitle}.tsx
    data/{Chart,Candles,Wall,TopNBoard,CompareBars,ShareBar,ArcGauge,Counter,Milestone,BoardGrid}.tsx
    story/{HeroIndex,EventCard,NoticeCard,NewspaperCard,SealCard,Headline,BigPct,QuoteCard,PhotoCard}.tsx
    fx/{HaloRing,Ray,Lightning,Fireworks,Sparks,Shatter,Flash,Beam}.tsx
    end/{Ledger,CounterFinal,Credits}.tsx
    registry.ts             # 名字 → 组件 + schema + slot
    slots.ts                # 槽位约束
    format.ts               # 数字/日期/单位格式
  film/                     # 本集专属
    config.ts               # symbol/name/nameEn/baseDate/unit/colors/accent
    storyboard.ts           # beats（数据驱动）
    extras/                 # 只属于这一集的新模块
  data/  raw.json  derived.json  snapshot.ts
  root.tsx  Timeline.tsx  frameAt.ts
```

### registry + renderer（约 40 行）

```ts
export const MODULES = {
  heroIndex:   { Comp: HeroIndex,   slot: 'hero',      schema: HeroSchema },
  eventCard:   { Comp: EventCard,   slot: 'leftRail',  schema: EventSchema },
  topNBoard:   { Comp: TopNBoard,   slot: 'rightRail', schema: BoardSchema },
  bigPct:      { Comp: BigPct,      slot: 'stage',     schema: BigPctSchema },
  treemapWall: { Comp: TreemapWall, slot: 'background'},
  // …
} as const;

export const renderBeat = (b: Beat, t: number, snap: Snapshot) => {
  const def = MODULES[b.module];
  const local = t - b.t;
  const p = clamp(local / (b.in ?? 0.18), 0, 1);
  if (local < 0 || p > 1 + ((b.hold ?? 1.2) / 0.18)) return null;
  return <def.Comp {...resolveProps(def.schema, b.props, snap)} progress={easeOutCubic(p)} />;
};
```

### 场景渲染器（逐帧）

```tsx
const frame = useCurrentFrame(); const t = frame / fps;
const s = snapshot(dataDate(t));
const live = beats.filter(b => b.t <= t && t < (b.tEnd ?? nextBeatT(b.t)));
const bySlot = groupBy(live, b => b.slot);   // 每槽位只取最后一个
return (
  <AbsoluteFill style={{ background: 'var(--bg)' }}>
    <GridBG />
    <TreemapWall tiles={s.tiles} cam={camera(t)} />   {/* background */}
    <Chart snapshot={s} cam={camera(t)} />            {/* stage 默认层 */}
    {Object.entries(bySlot).map(([slot, b]) => renderBeat(b, t, s))}
    <FxLayer fx={fxAt(t)} t={t} snap={s} />
    <StatusBar name={cfg.name} nameEn={cfg.nameEn} author={cfg.author} />
    <Watermark />
  </AbsoluteFill>
);
```

## 6. 复用与演进规则

1. **跨集不变的才进 `kit/`**；一集里只用一次的放 `film/extras/`（如 KOSPI 的 `96:0` 大数字、照片卡）。
2. 模块内部用**档位**而不是写死尺寸：tile 大小 → 3 档内容；卡片宽度 → 2 档；数字长度 → 自动缩字号（`fitText`）。
3. 模块不假设数据完整：行列不足时按实际数量渲染；没有 mcap 就不画墙（2007 前）。
4. 所有集共用**同一套颜色语义**（涨红跌绿金关卡）；换市场只换数据与文字，不换视觉。
5. 新集 = 复制上一集的 `film/` → 改 `config` + 重写 `storyboard` + 换 `data/`；新增模块先在 `extras/` 跑通，稳了再进 `kit/`。
6. 验收用**金帧**：固定 8–10 个时间点导出 PNG 存 `qa/golden/`；改完组件对比 diff，防止换一集把上一集的排版带崩。
7. 模块化≠堆组件：`kit/` 超过 ~40 个组件就该合并（同族小变体 → 一个组件 + enum）。

## 7. 这套体系还能抄的「专属模块」

新集里出现过、可以当模板用的：
- 画中画小图（`inset` 图表，KOSPI）；
- 占比堆叠卡（两个 33% / 37.5% + 其余 29.5%，KOSPI）；
- 人物/新闻照片卡（`PhotoCard`，KOSPI 国会议事堂；日经彩蛋）；
- 大投票数字（`96:0 赞成/反对`，KOSPI）；
- 报纸剪报 + 警示章（上证 2007 的《证券日报》《上海证券报》）；
- 公告卡（证监会重申）；
- 「N 天后见顶 / 见底」（29、38 天）；
- 「第 N 次」计数器（第 1 次 6000、穿越 3000 点 117 次）。
