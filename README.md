# 研途 · 自动更新站

在线地址：https://phc123321.github.io/yantu-study/

这里是研途的下载与自动更新站，存放下载页、更新清单和发布包。
每次发布新版本后，本目录中的页面、清单和安装包会一起更新。

- 下载最新版：https://phc123321.github.io/yantu-study/
- 自动更新：在研途「设置 → 软件更新」里填入上面的地址，然后保存。
- 发布说明：页面中的「本次更新」会随 `update.json` 自动更新。

以后在发布机上运行 `python tools/make_release.py --notes-file docs\release-notes.md` 时，
本目录的页面、清单和安装包会同步生成，并自动提交推送到这个仓库。

> 自动更新只升级程序，不覆盖每个人的学习计划、学习记录、复盘本或 API Key。
