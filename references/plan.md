# 配置清单

这是本条视频的内容清单，AI 根据素材填写。所有字幕、图片、场景时间均相对于传入 `video` 的变速前时间线。原片已变速或未要求再变速时设 `speed: 1.0`。占位路径必须替换，示例台词不能当作用户内容。

```json
{
  "video": "<主视频或cut.mp4路径>",
  "output": "<素材文件夹>/成片预览.mp4",
  "work_dir": "<scratch工作目录>",
  "preset": "C_plus",
  "theme_title": "抖音官方 CLI 实测",
  "speed": 1.0,
  "volume": 1.18,
  "bgm": true,
  "sfx": true,
  "pip_crop": null,
  "subtitles": [
    [0.16, 3.12, "抖音官方刚放出一个叫 **抖音 CLI** 的工具"]
  ],
  "scenes": [
    {
      "start": 0.0, "end": 12.0, "act": 0, "chapter_tag": "INTRO / 00",
      "banner": "抖音官方 **CLI 工具** · 普通人也能用",
      "layout": "ai_bot", "mood": "happy", "bot_label": "官方正门通道",
      "title": "不用背代码，扫码就接管",
      "items": ["非程序员也能零门槛上手", "官方授权通道更安心"]
    },
    {
      "start": 12.0, "end": 30.0, "act": 1, "chapter_tag": "FEATURE / 01",
      "banner": "核心能力 01 · **复盘 + 选题一条龙**",
      "layout": "browser_and_cards",
      "browser_title": "AI 实操界面",
      "image": "<实拍截图路径，没有可省略改用 browser_lines>",
      "items": [
        {"title": "拉取近期内容数据", "desc": "自动复盘哪条反馈最好"},
        {"title": "分析点赞收藏记录", "desc": "顺手捋出同行高频关键词"}
      ],
      "reveal": 2, "active_idx": 1
    },
    {
      "start": 30.0, "end": 45.0, "act": 2, "chapter_tag": "COMPARE / 02",
      "layout": "compare", "title": "以前 vs 现在",
      "left_title": "以前手动折腾", "left_items": ["自己翻后台数据", "几十条评论回不过来"],
      "right_title": "现在 AI 接管", "right_items": ["自动拉数据定选题", "按你的口吻先写好草稿"]
    },
    {
      "start": 45.0, "end": 60.0, "act": 3, "chapter_tag": "FLOW / 03",
      "layout": "steps", "title": "3 步安全上线",
      "steps": [
        {"title": "AI 生成预览", "desc": "列出标题、文案与目标位"},
        {"title": "人工点头确认", "desc": "默认不擅自外发"},
        {"title": "一键正式发布", "desc": "保留人味且省一半时间"}
      ]
    },
    {
      "start": 60.0, "end": 75.0, "act": 4, "chapter_tag": "TAKEAWAY / 04",
      "layout": "quote", "badge": "核心结论",
      "quote": "把重复动作交给 AI，把确认权留在自己手里",
      "sub": "仅支持个人号 · 每天扫码授权一次"
    }
  ]
}
```

场景支持 browser_and_cards、bullets、compare、steps、chat、ai_bot、quote。逐条出现用分段 scene 的 reveal 值控制。B/C_plus 的 pip_crop 支持 [x,y,边长] 或 [x,y,宽,高]；A/AB 使用四项形式。
