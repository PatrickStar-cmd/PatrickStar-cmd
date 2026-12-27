# 个人主页维护说明

[公开主页](https://github.com/PatrickStar-cmd)使用本仓库的 [README.md](../README.md)。编辑前在 GitHub 文件历史中保留当前版本，提交后用公开主页核对深浅色和窄屏显示。

## 自我介绍与轮播

开场和五行个人介绍使用 Markdown 内的原生文字。[日间横幅](../assets/studio-day.webp)和[夜间横幅](../assets/studio-night.webp)共用同一构图，由 `picture` 选择主题。海底工作室参考了[澜澜的角色设定](https://github.com/PatrickStar-cmd/DeepCodex-pet)，海底插画与像素宝箱为主页新绘制的 AI 生成素材。

[英文家训与族徽](../assets/house-sigils.svg)每组使用一个 `.line` 同步切换文字和左右盾徽。两枚盾徽通过 `<use>` 引用同一个家族图案，打字遮罩仅作用于 `.type` 中的文字。文字从紫色经蓝色渐变到青绿色。`ocean` 渐变定义浅色主题配色，深色主题在 `prefers-color-scheme:dark` 中覆盖四个色标。每句占 4.5 秒，一轮 40.5 秒。各组上方的注释标注家族，`--start` 控制起点，`--letters` 控制打字步数，`--half` 表示半行宽度。修改正文后同步更新 SVG 描述。开启减少动态效果时显示史塔克的奔狼和第一句家训。

家训参考 [A Game of Thrones 附录](https://awoiaf.westeros.org/index.php/A_Game_of_Thrones-Appendix)。盾徽按家族纹章描述重绘，以下按轮播顺序列出。

1. [Stark](https://awoiaf.westeros.org/index.php/House_Stark) 冰白底灰色奔狼
2. [Targaryen](https://awoiaf.westeros.org/index.php/House_Targaryen) 黑底三首红龙
3. [Lannister](https://awoiaf.westeros.org/index.php/House_Lannister) 绯红底金狮
4. [Baratheon](https://awoiaf.westeros.org/index.php/House_Baratheon) 金底戴冠黑鹿
5. [Greyjoy](https://awoiaf.westeros.org/index.php/House_Greyjoy) 黑底金色海怪
6. [Arryn](https://awoiaf.westeros.org/index.php/House_Arryn) 天蓝底白月与蓝隼
7. [Tully](https://awoiaf.westeros.org/index.php/House_Tully) 蓝红波纹底银鳟
8. [Tyrell](https://awoiaf.westeros.org/index.php/House_Tyrell) 绿底金玫瑰
9. [Martell](https://awoiaf.westeros.org/index.php/House_Martell) 橙底金枪贯穿红日

## 作品与徽章

- `assets/projects/` 中的三张 1600 × 320 展示图取材于[谛听](https://github.com/PatrickStar-cmd/random-signal-agent/tree/main/docs/images)、[CSI Studio](https://github.com/PatrickStar-cmd/-WiFi-CSI-/tree/main/docs/images) 与[澜澜](https://github.com/PatrickStar-cmd/DeepCodex-pet/tree/main/previews)。调整作品顺序时，一起移动图片、简介、技术标签和链接。
- `assets/skills/` 中的六张 SVG 分别用于编程语言、嵌入式与硬件、研究与开发方向、开发工具、Steam 和 Epic Games。品牌标志采用 [Simple Icons](https://github.com/simple-icons/simple-icons) 和仓库原有的 [MATLAB 图标](../assets/matlab-badge.svg)。更新徽章后同步修改 README 替代文字。
- [横版个人档案](../assets/patrick-profile.webp)用于桌面，[竖版个人档案](../assets/patrick-profile-mobile.webp)用于宽度至多 540 像素的屏幕。Steam 徽章链接到个人主页，Epic Games 作为平台徽章展示。

## 贡献贪吃蛇

[Snake 工作流](../.github/workflows/snake.yml)每天 UTC 00:00（北京时间 08:00）排程，读取 GitHub 贡献并将两张透明 SVG 发布到 `output` 分支。浅色版用珊瑚粉蛇身与蓝紫色格子，深色版用薰衣草紫蛇身与蓝绿色格子。使用 `color_snake` 调整蛇身，`color_dots` 按贡献从少到多设置五种颜色。

在 [Actions](https://github.com/PatrickStar-cmd/PatrickStar-cmd/actions/workflows/snake.yml) 中选择 Run workflow 和 `main` 可手动生成一次。核对更新时按以下顺序检查。

1. 查看个人贡献日历。私有贡献的可见范围由 Contribution settings 中的 Private contributions 控制。
2. 查看最新一次 Generate contribution snake 和 Publish SVGs 的日志，核对运行时间。
3. 在 [output 分支](https://github.com/PatrickStar-cmd/PatrickStar-cmd/tree/output) 打开 `ocean-snake.svg` 和 `ocean-snake-dark.svg`。观察每轮开头的格子，蛇走过后格子会逐渐变空。
4. 主页通过 jsDelivr 分发图像与动画，GitHub 图片代理和浏览器也会缓存。比较分支原图和主页版本，并为缓存更新预留时间。

## 在 GitHub 网页上管理文件

GitHub 使用文件路径表示目录，不会保存空目录。
在仓库页面选择 Add file → Create new file，在文件名中输入 `目录/子目录/文件名`，
例如 `docs/notes/example.md`。填写内容并提交后，会同时创建所需目录和文件。

编辑现有文件时，打开文件并点击铅笔图标；删除文件时，打开文件，
在文件操作菜单中选择 Delete file，再提交删除。删除目录中最后一个文件后，目录也会消失。
已经提交的文件可以从 Git 历史找回；未提交的编辑内容不在历史中。

[编辑个人介绍](https://github.com/PatrickStar-cmd/PatrickStar-cmd/edit/main/README.md) 或 [编辑家训与族徽](https://github.com/PatrickStar-cmd/PatrickStar-cmd/edit/main/assets/house-sigils.svg)。

## 本地仓库

主页和定时任务在 GitHub 上运行，不需要本地电脑一直开机。
删除本地副本前，请确认要保留的修改已提交并推送，另外备份未跟踪、被忽略的本地文件。
之后可以重新克隆本仓库。
