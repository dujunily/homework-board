# 作业板 · HomeworkBoard

<p align="center">
  <img src="docs/hero.png" alt="作业板">
</p>

> 把当天的作业，一页摆到客厅电视上。手机或电脑记一遍，电视自己同步；孩子不用问，家长不用翻群。

Android TV + 手机 + 电脑网页三端，数据存在**你自己的坚果云**（标准 WebDAV），不经过任何第三方服务器。

<p align="center">
  <img src="docs/screenshots/tv-home.webp" width="860" alt="电视端：一屏显示当天全部作业，行尾带配图缩略图">
</p>

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/phone-home.webp" width="215"><br><sub><b>手机端 · 记作业</b>　选科目、写标题、加图，一发就到电视</sub></td>
    <td align="center"><img src="docs/screenshots/phone-edit.webp" width="215"><br><sub><b>手机端 · 改这条</b>　改文字、补图、删条目</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/web-main.webp" width="860" alt="电脑网页端：左侧列表、右侧表单">
</p>

> 截图为按页面布局生成的演示图，不含任何真实作业内容。

## 功能

- **电视端只读**：一屏显示当天全部作业，字号按内容自动缩放；配图按 OK 全屏翻页；断网显示本地缓存；开机自启
- **手机端录入**：选科目、写标题、补充说明、相册 / 拍照加图；今日提醒；待发队列；显示期限；深色模式
- **电脑网页端**：浏览器直连坚果云 WebDAV，左侧列表右侧表单，一屏连写多条；`⌘V / Ctrl+V` 粘贴截图、拖拽多图
- **同步**：三端共用坚果云目录；写入前先读后合并、写完回读校验；条目级合并，冲突留副本
- **局域网刷新**：保存后发 UDP 广播，电视 1~2 秒内更新
- **节假日规则**：周五、周六布置的自动管到周日，长假可手动延长

## 快速开始

不想编译：去 [Releases](https://github.com/dujunily/homework-board/releases) 下载 `homework-board-tv-*.apk`、`homework-board-phone-*.apk` 和 `homework-board-web-*.zip`。

自行构建：

- JDK 17、Android SDK 35；电视端 Android 6.0+，手机端 Android 7.0+
- `./gradlew :tvapp:assembleDebug` / `:phoneapp:assembleDebug`
- 网页端不需要构建，解压后双击启动脚本即可

电视安装、坚果云配置、开机自启、遥控器操作、隐私与安全取舍等详细步骤见 [docs/manual.md](docs/manual.md)。

## 许可

MIT License，见 [LICENSE](LICENSE)。
