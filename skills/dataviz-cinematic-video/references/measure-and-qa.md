# 读片测量与交付质检

两件事：**拿到参考片时怎么在 20 分钟内拆清它的套路**；**自己交付前怎么确认没踩坑**。

## 一、读片（拆参考/竞品）

```bash
# 0 元数据（标题、简介、数据源、制作声明、时长、分P）
curl -s "https://api.bilibili.com/x/web-interface/view?bvid=BV... " | python -m json.tool

# 1 下载（9:16 竖屏源通常 1080p 60fps；非会员可能只有 30fps）
yt-dlp -f "bv*+ba/b" -o "ref.%(ext)s" "https://www.bilibili.com/video/BV..."

# 2 规格
ffprobe -v error -select_streams v:0 \
  -show_entries stream=width,height,r_frame_rate,bit_rate,codec_name \
  -of default=nw=1 ref.mp4
ffprobe -v error -show_entries format=duration,bit_rate -of default=nw=1 ref.mp4

# 3 每 2 秒抽一帧拼 6x4 大图（看版式）
ffmpeg -v error -y -i ref.mp4 -vf "fps=1/2,scale=216:-1,tile=6x4" -q:v 3 sheet_%02d.jpg

# 4 全画幅关键帧（看字体/字号/颜色）
ffmpeg -v error -y -ss 65 -i ref.mp4 -frames:v 1 -q:v 2 shot_65.jpg

# 5 有没有硬切：场景分数 > 0.25 的帧（0 条 = 一镜到底/连续相机）
ffmpeg -v error -i ref.mp4 -vf "select='gt(scene,0.25)',showinfo" -f null - 2>&1 | grep pts_time

# 6 闪帧：每帧平均亮度（YAVG）跳变 > 20 的帧号（30fps 示例）
ffmpeg -v error -i ref.mp4 -vf "scale=540:-1,signalstats,metadata=print:file=meta.txt" -f null -
python third_bits.py  # 读 meta.txt，取 YAVG 数列，打印 |Δ|>20 的帧号

# 7 0.1s 帧条带（看转场/爆点动效是怎么动的）
ffmpeg -v error -y -ss 111.5 -t 2.0 -i ref.mp4 -vf "fps=10,scale=432:-1,tile=5x4" -q:v 3 strip_112.jpg

# 8 响度与会话结构
ffmpeg -nostats -i ref.mp4 -filter_complex ebur128=peak=true -f null - 2>&1 | tail -20
ffmpeg -v error -i ref.mp4 -af "silencedetect=noise=-35dB:d=0.4" -f null - 2>&1 | grep silence
```

`third_bits.py`（无 ffmpeg-python 时的最小实现）：

```python
import re, sys
ys = [float(m) for m in re.findall(r"lavfi.signalstats.YAVG=([\d.]+)", open(sys.argv[1]).read())]
for i in range(1, len(ys)):
    if abs(ys[i]-ys[i-1]) > 20: print(i, round(ys[i-1],1), "→", round(ys[i],1))
```

读片结论直接写进 `storyboard.yaml` 的风格块：分辨率/帧率/时长/无口播/硬切数/闪帧时刻/音乐 BPM/响度/版式区划/色彩/字号测量/爆点清单。

## 二、交付质检（每一版都跑）

```bash
# Q1 形态
ffprobe -v error -select_streams v:0 -show_entries stream=width,height,r_frame_rate,codec_name,pix_fmt -of default=nw=1 out/film.mp4
# 期望 1080x1920 / 60/1 / h264 / yuv420p

# Q2 硬切（本风格期望 = 0）
ffmpeg -v error -i out/film.mp4 -vf "select='gt(scene,0.25)',showinfo" -f null - 2>&1 | grep -c pts_time

# Q3 闪帧清单（用于核对爆点是否按分镜落在拍点）
ffmpeg -v error -i out/film.mp4 -vf "scale=540:-1,signalstats,metadata=print:file=qa/meta.txt" -f null -
python third_bits.py qa/meta.txt

# Q4 响度与峰值
ffmpeg -nostats -i out/film.mp4 -filter_complex ebur128=peak=true -f null - 2>&1 | tail -14

# Q5 抽帧拼图
ffmpeg -v error -y -i out/film.mp4 -vf "fps=1/2,scale=216:-1,tile=6x4" -q:v 3 qa/sheet_%02d.jpg

# Q6 结尾 20 秒与封面
ffmpeg -v error -y -ss 285 -i out/film.mp4 -frames:v 1 qa/end.jpg
ffmpeg -v error -y -ss 1.5 -i out/film.mp4 -frames:v 1 qa/cover.jpg

# Q7 成品大小
ls -lh out/film.mp4
```

`third_bits.py` 复用读片那一个。

### 质检清单（写进 qa.md；未过项要么修，要么注明接受理由）

| # | 项 | 标准 | 怎么查 |
|---|---|---|---|
| 1 | 规格 | 1080×1920 / 60fps / h264 / yuv420p / AAC 48k | Q1 |
| 2 | 时长 | 用户要求 ±2s；参考片 5–9 分钟对应 30 年序列 | ffprobe duration |
| 3 | 无旁白、信息全在画面 | 音频仅音乐 | 听 / silencedetect |
| 4 | 硬切 | 0 处（除片尾卡） | Q2 |
| 5 | 爆点闪帧与分镜一致 | `meta.txt` 的跳变帧 ≈ 分镜 `fx` 秒 × fps | Q3 |
| 6 | 响度 | RMS -14~-11 dB，峰值 ≤ -1 dB；结尾降 6–8 dB | Q4 + 听 |
| 7 | 字形可读 | 缩到 360px 宽主数字仍可读；底色与文字对比 ≥ 4.5:1 | Q5 大图 |
| 8 | 安全区 | 文字不进底部 17%，左右 ≥ 96px | 抽 5 帧 |
| 9 | 数字抽检 | 随机 5 个点位/涨幅/榜单值与源数据一致 | 手核 |
| 10 | 日期单调 | `dataDate(t)` 从起点到终点无回退 | 脚本断言 |
| 11 | 锚点有参照 | 每个百分号都带「较…」 | 遍历 events |
| 12 | 计数定义 | 穿越/触及/连续 的定义写清并可复现 | qa.md 记录 |
| 13 | 数据口径 | 基日、基值、加权、是否含分红写进片尾与简介 | 片尾卡 |
| 14 | 免责 | 有「不构成投资建议」 | 简介 + 片尾 |
| 15 | 片尾节奏 | 总账三件事 20–30s；片尾卡 ≤3s | 看结尾 |
| 16 | 榜单无假数据 | 早期不足 N 行时只显示有数据的行 | 看 1990 段 |
| 17 | 序列一致性 | 状态栏、水印、配色全片不变 | 抽首中尾 3 帧 |
| 18 | 封面 | 冷开场第 1 镜 + 标题字，可单独成图 | Q6 |

## 三、发布信息（按参考片格式）

- 标题：`从{对象}看{市场}这{N}年【{起}-{止}】【特效数据可视化】`（36 年 = 1990–2026）。
- 封面：冷开场第 1 镜 + 金标 `历史最高 6124.04`，右下角作者名。
- 简介固定要素：开头「本视频建议 60 帧播放 + 耳机食用」→ 为什么选它三两行 → 基日/发布日/加权口径 → BGM 列表 → 制作与数据来源 → 免责声明。
- 合集成系列（不同标的同一套视觉）；把本片的 tokens/组件直接复用到下一期。

## 四、常见错误速查

- ffprobe 显示 30fps 但你按 60fps 写了分镜 → 时间全偏半；先确认源帧率再分镜。
- `gt(scene,0.25)` 有输出 → 不是「禁硬切」而是有镜头突变，回去把转场拉长到 8–14 帧。
- YAVG 跳变到处都有 → 粒子/榜单每帧乱闪，收。
- 结尾数字还在滚（比如 +2,271%）→ 滚数时长不足或 ease 不对，改为 3–5s 并确认末值。
- 榜单早期行数被补满 → 假数据，删。
- 事件 `t` 与 `date` 不同步 → 图表和字幕打架，加断言。
