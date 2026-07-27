# AI 影像导演 · 作品集

> 高级影视感作品集页面，适用于 AI 短剧导演求职展示

## 文件结构

```
index.html          — 主页面（单页，已嵌入完整 CSS/JS）
videos/             — 放入你的视频文件（MP4格式）
assets/
├── thumbnails/     — 视频缩略图（可选）
└── images/         — 头像/其他图片（可选）
```

## 如何使用

### 1. 替换视频文件
将你的 MP4 视频放入 `videos/` 目录，文件名对应 HTML 中的 `data-video` 属性：

| data-video | 作品类别 | 说明 |
|---|---|---|
| `videos/jiuzhou-1.mp4` | 嘉兴九州作品01 | 替换为你的九州项目 |
| `videos/jiuzhou-2.mp4` | 嘉兴九州作品02 | 替换为你的九州项目 |
| `videos/ai-work-1.mp4` ~ `ai-work-6.mp4` | AI 作品集（6个） | 中间栏目，可增减 |
| `videos/film-skill-1.mp4` | 摄影作品 | 视频合集或展示 |
| `videos/film-skill-2.mp4` | 绘画作品 | 视频展示 |

### 2. 替换头像
在 HTML 中搜索 `assets/images/portrait.jpg`，取消注释并替换为你自己的照片。

### 3. 修改个人信息
在 HTML 中搜索以下关键词并替换：
- `你的名字` → 你的真实姓名
- `your-email@example.com` → 你的邮箱
- 微信/Bilibili/小红书链接 → 你的社交链接
- 关于我的文字描述 → 你的个人介绍

### 4. 可选：添加 Hero 背景视频
在 `<div class="hero__bg">` 中，取消注释 `<video>` 标签并添加你的 showreel 视频。

## 页面特性

- 🎬 **电影级设计**：暗色调、金色点缀、胶片颗粒纹理、扫描线效果
- 📱 **完全响应式**：桌面端/平板/手机完美适配
- 🎥 **视频灯箱**：点击作品卡片弹出全屏视频播放器
- ✨ **滚动动画**：Intersection Observer 驱动的渐入动画
- 🎯 **视差效果**：Hero 区域视差滚动
- 🖱️ **鼠标光晕**：桌面端金色氛围光跟随鼠标

## 技术栈

纯 HTML5 + CSS3 + JavaScript，零依赖，直接浏览器打开即可运行。

## 设计参考

- 色彩：深黑底 + 香槟金点缀 + 暖棕过渡
- 字体：Playfair Display（英文）+ Noto Sans SC（中文）
- 布局：全屏 Hero → 三栏作品网格 → 关于 → 技能
