# AI 算法对抗大赛 · 角色图集

[按角色找图](INDEX.md) · [经典表情](art/expressions/预览_总览.jpg) · [新版表情](art/v2/expressions/总览.jpg) · [职场换装](art/outfits/elevator/差分总览.jpg) · [名将杀](art/outfits/mingjiangsha/总览.jpg)

本仓库从 [chen-006/meow-ai-arena](https://github.com/chen-006/meow-ai-arena) 单独整理角色美术，方便查找、裁切和改绘。初始版本收录 **1,147 张图片**，保留原始文件名、透明通道与目录结构。

![正式形象 v2 全家福](art/v2/全家福.jpg)

## 素材目录

| 系列 | 收录内容 | 入口 |
| --- | --- | --- |
| 早期原创 | 10 张立绘、神秘模型的 7 张表情 | [立绘](art/early/portraits/) · [表情](art/early/expressions/Mystery/) |
| 第 10 集经典版 | 22 张立绘、13 套表情，每套另有方形和圆形头像 | [立绘](art/portraits/) · [表情和头像](art/expressions/) |
| 正式形象 v2 | 23 张大版、9 张小版立绘、26 套表情，其中 10 套带单独头像 | [大版](art/v2/portraits/) · [小版](art/v2/portraits_small/) · [表情和头像](art/v2/expressions/) |
| 《电梯埋雷》 | 8 位角色的格子衫、西装立绘及配套表情 | [职场装](art/outfits/elevator/) |
| 《名将杀》 | 武将立绘、蒙面造型、眨眼和口型分帧、片头分层与道具 | [第 1 局](art/outfits/mingjiangsha/第1局/) · [第 2 局](art/outfits/mingjiangsha/第2局/) · [黄巾局](art/outfits/mingjiangsha/黄巾局/) |
| 回旋镖与武林大会 | 13 张渲染器头像源图、31 张网页头像和图标 | [回旋镖源图](boomerang/renderer/assets/avatars/) · [武林大会源图](fight/renderer/assets/avatars/) · [网页 11](boomerang-team/web-play/public/img/avatars/ep11/) · [网页 15](fight/web-play/public/img/avatars/ep15/) |

## 修改与回看

需要裁头像时，建议先看 [角色索引](INDEX.md) 的 PNG 栏。没有单独头像的角色，可以从同一行的常态表情取图。原作公开了[经典版提示词](art/prompts/)、[v2 提示词](art/v2/prompts/)和[切图脚本](art/tools/)，未公开的高分辨率母版与参考图不在此处。

[原图标签](https://github.com/liqiming-whu/meow-ai-art/tree/original-2026-12-26) 固定了首次导入的文件。后续修改可用 `git diff --stat original-2026-12-26` 查看变动清单。

## 来源与署名

角色形象设计参考：小叶子XIYZ（B 站）

美术和制作：喵了个猫了个咪了个猫

原项目为 [chen-006/meow-ai-arena](https://github.com/chen-006/meow-ai-arena)。本次取自 [2026 年 12 月 26 日的提交 2cb5a9e](https://github.com/chen-006/meow-ai-arena/tree/2cb5a9ecc6be5720dd4859cd43ac0fb2d9c84cb2)，完整保留其 [art 目录](art/)和 [MIT 许可证](LICENSE)。使用时请保留版权、许可声明、上述署名及原项目链接。

早期渲染器中单独标注限制的旧头像、豆包官方头像及其受限版本未收录。节目组创作的衍生造型按[原项目说明](art/v2/README.md)保留。商标、官方角色原形象和《名将杀》官方原画的权利归各自权利人所有。详见[回旋镖头像说明](boomerang/renderer/assets/avatars/NOTICE.md)、[武林大会头像说明](fight/renderer/assets/avatars/NOTICE.md)与[武将造型说明](art/outfits/mingjiangsha/README.md)。
