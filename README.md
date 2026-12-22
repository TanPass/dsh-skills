# DSH Skills

给 DeepSeek Harness（dsh）用的自建 skill 合集。

| Skill | 用途 |
|---|---|
| [dataviz-cinematic-video](skills/dataviz-cinematic-video/SKILL.md) | 用代码把一条长时序数据做成「特效数据可视化」竖屏短片：冷开场倒叙、大数字 HUD、发光图表与 K 线、事件卡、市值排行榜、粒子/闪电爆点、卡点 BGM、结尾总账与榜单。风格基准：湾林Studio《从上证指数看A股这36年》。 |

## 安装

DSH 从 skill 根目录扫描 `<root>/<skill-dir>/SKILL.md`，把目录拷进去即可：

```bash
git clone https://github.com/TanPass/dsh-skills.git
# 用户级（所有项目可见）—— Windows 对应 %USERPROFILE%\.dsh\skills\
cp -r dsh-skills/skills/dataviz-cinematic-video ~/.dsh/skills/
# 或项目级
cp -r dsh-skills/skills/dataviz-cinematic-video <project>/.dsh/skills/
```

## 触发

- 「做一条上证指数 36 年那种数据可视化视频」
- 「用 dataviz-cinematic-video 做一个 <主题> 的数据可视化短片」

## 目录

```
skills/
  dataviz-cinematic-video/
    SKILL.md
    references/   # 7 篇：视觉系统、叙事结构、动效配方、3D 舞台、模块化、数据管线、读片与验收
    templates/storyboard.yaml
```

## 说明

- 视觉语言参考了湾林Studio 的系列作品（《从上证指数看A股这36年》等），文档中的尺寸、颜色、节奏等为读片测量所得的近似值。
- 仓库内 skill 为自建文档，不含第三方图片/视频素材。
