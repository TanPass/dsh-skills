# 数据、渲染与音频

原则：**数据层只吐事实，渲染层只做插值与排版**。任何数字都不在渲染代码里硬编码。

## 1. 目录结构

```
project/
  storyboard.yaml        # 唯一事实源：事件、爆点、音乐、锚点
  data/
    raw.json             # 抓取快照（不可变，带 meta + 时间戳 + hash）
    events.json          # 事件表
    logos/               # {code}.png，统一裁成 1:1 透明 PNG 128px
    derived.json         # build 产物（下面 §3），渲染只读它
  src/
    data.ts              # 读取 + date→index
    layout.ts            # 版式与 tokens
    draw/{chart,treemap,hud,particles,lightning,leaderboard,ending}.ts
    frameAt.ts           # 纯函数，输入 t 输出一帧
    audio.ts             # 卡点表与混音
  out/
    film.mp4
  qa.md
```

## 2. 输入数据

### 2.1 `data/raw.json`

```json
{
  "meta": {
    "symbol": "000001.SH", "name": "上证指数", "nameEn": "SSE Composite Index",
    "source": "上交所/Choice/新浪/腾讯/东方财富/Yahoo", "asOf": "2026-11-06",
    "baseDate": "1990-12-19", "baseValue": 100, "unit": "点",
    "weighting": "总市值加权", "note": "价格指数，不含分红",
    "fetchedAt": "2026-11-06T18:00:00+08:00", "sha256": "…"
  },
  "bars": [
    {"d":"1990-12-19","o":96.05,"h":99.98,"l":95.79,"c":99.98,"v":0,"amt":0}
  ]
}
```

- 日线 OHLCV + 成交额；价格为后复权权重指数点位。**不修补、不估算缺失日**，缺日就在图上留空。
- 下载后记录 `sha256`；重抓必须新建文件，不覆盖 raw。
- 抓取优先官方口径（上交所/交易所月报），媒体源用于交叉校验；差异 > 0.1% 要记进 `qa.md`。

### 2.2 `data/events.json`

```json
{"id":"327","date":"1995-02-23","tag":"事件","title":"327 事件",
 "desc":"万国证券违规抛出 1056 万口 · 面值 2112 亿元 · 最后 8 分钟违规交易被宣布无效",
 "value":"-16.39%","refDate":"1995-02-23","fx":"lightning","gold":false,"logo":null}
```

字段：`id, date, tag(政策|事件|IPO|数据), title(≤8字), desc(≤20字), value, refDate, fx(flash|particles|lightning|fireworks|null), gold, logo`。

### 2.3 榜单快照

```json
{"asOf":"2026-11-06","title":"沪市市值百强","total":"47.71 万亿",
 "rows":[{"rank":1,"code":"601939","name":"建设银行","mcap":3.12,"unit":"万亿","logo":"logos/601939.png"}]}
```
- 每日的「市值前五」由 `dailyTopN` 从市值表算出；**没有数据的年代就少几行**，不补假行。
- 单位统一：当日显示 `亿` 或 `万亿`；数字去掉多余小数。

## 3. `derived.json` 指标（build 时算好）

| 指标 | 定义 | 用途 |
|---|---|---|
| `index` | 日序 → 数组下标 | 一切日期定位 |
| `retFrom(anchor)` | `(c[i]/c[anchor]-1)` | 锚点徽章、-44.03% |
| `drawdown` | 相对前高的回撤 | 崩盘段落 |
| `dayRet` | 当日涨跌 | 折线段着色 |
| `crossings(level)` | 收盘价自下而上穿越次数（首日不计） | 「穿越 3000 点 117 次」 |
| `touchDays(level)` | 跌破/触及 level 的交易日数 | 「第 1 次跌破 2000」 |
| `streakMax` | 连涨/连跌最长天数 | 情绪段 |
| `topNbyDate` | 每日按市值排序前 N | 右栏榜 FLIP |
| `records` | 历史最高/最低、最大单日、区间最大 | 金标 |

**穿越定义要写进 `qa.md`**（例如：收盘价由 `<L` 到 `≥L` 记一次，连续多日站上不重复计）。参考片的 117 次能被观众拿涨停数复现——定义不清就会被挂。

## 4. `storyboard.yaml` 时间线 schema

见 `templates/storyboard.yaml`。要点：

- `film.fps=60`，`film.w=1080, h=1920, dur`。
- `acts[]`：`{id, name, tStart, tEnd, dateStart, dateEnd, camera:{spanDays, mode}, anchors:[...]}`。
- `events[]`：`{t, date, tag, title, desc, value, anchor, fx, dur}`；`t` 是**确定的秒**（不靠算），构建时一句脚本检查 `t` 与 `date` 单调一致。
- `counters[]`：`{id, label, target, tStart, tEnd, kind:'crossings'|'days'|'nth'}`。
- `music[]`：`{file, tStart, tEnd, bpm, beatOffset}`。
- 渲染从 `dataDate(t)` 取数据；`events[].date` 必须落在 bars 的日期范围内。

## 5. 时间：`dataDate(t)` 与 `tOfDate(d)`

```ts
// 事件秒 → 日期：在相邻事件之间做分段映射，段内 easeInOutCubic
const u = clamp((t - e.t) / (eNext.t - e.t), 0, 1);
const date = e.date + easeInOutCubic(u) * (eNext.date - e.date);
```
- 平静段快速掠过，事件段放慢：同一段内的日期变化率不得 >3x 变率突变。
- 日期显示取 `floor` 到最近的交易日（`bars[floor]`），这样数字/榜单/图表永远自洽。
- 测试：随机抽 20 个 `t`，断言 `dataDate(t)` 在 `bars` 内、且 `events` 的 `t` 与 `date` 单调一致。

## 6. 播放与合成

### 6.1 Remotion（推荐，React 写 UI 最快）

```tsx
export const Film: React.FC<{fps: number}> = () => {
  const frame = useCurrentFrame();
  const t = frame / fps;
  const s = useMemo(() => frameState(t), [t]);   // dataDate、切片、相机
  return (<AbsoluteFill style={{background: 'var(--bg)'}}>
    <Grid/><Wall state={s}/><Chart state={s}/><Particles state={s}/>
    <Hero state={s}/><EventCard state={s}/><Board state={s}/><Watermark/>
  </AbsoluteFill>);
};
```
- `<Sequence>` 逐章切；`<Audio>` 放 4 首曲；`useCurrentFrame` 取时间；**不使用** `interpolate` 的默认宽松曲线（自己带 easing）。
- 随机必须 `random(seed)`（`remotion` 提供），同种子逐帧稳定。

### 6.2 Canvas / WebGL + 逐帧截图

- 一个 `render(t)` 画完所有层（`ctx.globalCompositeOperation='lighter'` 做发光；WebGL 用 framebuffer 做 bloom）。
- 逐帧输出 PNG → `ffmpeg -framerate 60 -i frames/%05d.png -i music.wav -c:v libx264 -crf 17 -pix_fmt yuv420p -preset slow -c:a aac -b:a 256k out/film.mp4`。
- 60fps 可用倍增中间帧（渲染 30fps 再光流补间）**仅当运算吃紧时**；画质优先直出 60。

### 6.3 导出规格

| 用途 | 规格 |
|---|---|
| 主版 | 1080×1920，60fps，H.264 High，yuv420p，CRF 16–18，AAC 256k 48kHz，faststart |
| 互动/高码率 | 4K（2160×3840）同一 CRF，bitrate ≤ 50 Mbps |
| 预告/竖版封面 | 15–30s 剪高光 + 封面帧（冷开场第 1 镜，1920×1080 封面另裁） |

```bash
ffmpeg -y -i out/master.mov -c:v libx264 -preset slow -crf 17 -pix_fmt yuv420p \
  -profile:v high -movflags +faststart -c:a aac -b:a 256k -ar 48000 out/film.mp4
```

## 7. 音频

- 4 首曲按幕切：冷开场/高潮段/崩盘段/结尾；每首只用 30–90 秒副歌，**在拍点切**。
- 响度：全片 RMS ≈ -13 dBFS，峰值 ≤ -1 dBFS；结尾 25 秒淡到 -20 dBFS。
- 不加旁白、不加拟音也行；要加只加转场 riser 和爆点 hit，音量低于音乐 6 dB。
- 卡点表：`librosa.beat.beat_track` → `beats`；构造 `tOfBeat(n)`；所有 `fx.t` 吸附到最近拍（超半拍则向下取）。

## 8. 性能与预算

- 5 分钟 / 60fps = 18000 帧；每帧 `frameAt` ≤ 80–150ms（单机 CPU），全片 30–60 分钟。
- 预计算：`derived.json`、全景抽样 path、粒子初始数组、榜单快照（按日去重）。
- 热力图：整面墙离屏 canvas 缓存，1–2fps 重绘；每帧只 `drawImage`。
- 减少重排：榜单用绝对定位 + transform；数字用 tabular-nums。
- 若 60fps 撑不住：先降背景墙刷新与粒子，其次 4K 另跑，不降主版帧率。
