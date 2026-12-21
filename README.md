# meridian-subtitles

Meridian 播客字幕库。流程：本机 agent 转录 → 自查 → push 到本仓库 → 向日葵（Muse）拉取检查 → 合格后导入 Meridian 对应单集。

## 目录约定

```
节目名/集数-标题.srt
节目名/集数-标题.json   （可选，segments 数组 [{start,end,text}]，秒）
```

例：`思文，败类/119-交朋友怎么这么难.srt`

## 本机 agent 自查清单（push 前）

- SRT 序号连续，时间戳格式 `HH:MM:SS,mmm --> HH:MM:SS,mmm`
- 时间戳严格递增，无重叠、无空句、无纯标点句
- 最后一句结束时间不超过单集总时长（误差 < 5 秒）
- 中文标点正常，无大段重复/幻觉文本
- 文件名集数与标题与小宇宙单集一致

## 向日葵检查（导入前）

- 复核以上全部项，并与 Meridian 单集时长/标题匹配
- 合格：导入 Meridian，在本仓库 `IMPORTED.md` 记录集数与导入日期
- 不合格：在对应 commit 下留言说明问题，不导入
