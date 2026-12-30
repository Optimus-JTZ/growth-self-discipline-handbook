# 成长自律手册 | 微信小程序

使用 Taro、React 和 TypeScript 开发的习惯养成小程序，支持每日打卡、成长记录、宠物培养、月历和赛季排行。

[下载完整项目 ZIP](https://github.com/Optimus-JTZ/growth-self-discipline-handbook/releases/download/backup-20261230/growth-handbook-full-20261230.zip) · [查看版本与 Git 历史包](https://github.com/Optimus-JTZ/growth-self-discipline-handbook/releases/tag/backup-20261230) · [重装恢复说明](./重装恢复说明.md)

## 开源许可

本项目的原创程序代码和配套技术文档采用 [MIT 许可证](./LICENSE)，包括本仓库 ZIP 和 Release 附件中相应的代码与技术文档。使用、修改或分发时，请保留版权声明和许可文本。

宠物原画、贴图、技能图标、动画、设计稿、Logo 和其他品牌素材不在 MIT 授权范围内，版权归各自权利人所有。公开下载不代表获得这些素材的使用许可。第三方组件遵循各自的许可证。

**独立部署：** 请先在 `project.config.json` 中填写自己的微信小程序 AppID，在 `src/config/cloud.ts` 配置自己的云开发环境，替换原项目的品牌素材、署名及备案信息。运行 `npm ci` 和 `npm run build:weapp` 后导入项目根目录。不要直接发布备份中已编译的 `dist/`。

## 原项目恢复

本次备份日期：2026-12-30。对应本地开发版本 `11bfa552a961465d27f0c29d7798e01fd7630f9e`。

1. 下载上方完整项目 ZIP，或仅下载 [01-growth-handbook.zip](./01-growth-handbook.zip) 并解压。若在 GitHub 文件页看到无法预览，点击右上方下载按钮即可。
2. 打开微信开发者工具，选择“导入项目”，选中解压出的 **growth-handbook** 文件夹（能看到 `project.config.json`），不要只选 `dist`。
3. 用有小程序权限的微信登录，沿用原 AppID 与云环境。已包含编译产物，首次打开可直接编译预览。继续开发时请看 [重装恢复说明](./重装恢复说明.md)。

## 完整项目与设计资料

| 文件 | 用途 |
| --- | --- |
| [01-growth-handbook.zip](./01-growth-handbook.zip) | 437 个文件。小程序源码、微信云函数、96 份开发文档、测试、配置、依赖锁、品牌和正式宠物素材、已编译的小程序。 |
| [02-artwork.zip](./02-artwork.zip) | 257 个文件。早期设计预览和宠物处理过程稿。解压到与 01 相同的目录，合并 `growth-handbook` 文件夹即可，不影响日常编译。 |

也可以在仓库首页点 **Code > Download ZIP** 一次取回仓库文件，解压后再分别解压里面的两个 ZIP。两个包合并共 694 个文件，已在原电脑解压并逐个比对。

这是开发文件备份，不含微信云数据库、云存储、账号密码、密钥、缓存或仅存本机的用户记录。不要为了恢复源码而新建、清空或覆盖原云环境。

## 文件校验值（SHA-256）

```text
3B88B80FFF4C78D6886327783626A8DE360FE5F78BE4CF6A53F153F4AB4CF595  01-growth-handbook.zip
2A38CB93FA26D779204D685AC85F7C6CA83CE59A415381BC73F05ABAD5B80C73  02-artwork.zip
```
