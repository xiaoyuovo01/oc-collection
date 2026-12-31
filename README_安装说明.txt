OC 收藏柜 · iPhone 本地版

本版本是可添加到 iPhone 主屏幕的 PWA。图片、记录和分类保存在此设备浏览器的 IndexedDB，不会自动上传云端。

重要：iPhone 添加到主屏幕需要 HTTPS 地址。此 ZIP 是网站源码包，尚未部署到 HTTPS，因此不能直接从 ZIP 安装。

用 iPhone 部署的一种方式：
1. 在 github.com 注册/登录 GitHub，创建一个公开仓库，例如 oc-collection。
2. 解压 ZIP，将其中 index.html、app.js、sw.js、manifest.webmanifest、icon-192.png、icon-512.png 上传到仓库根目录。
3. 打开仓库 Settings > Pages，选择 Deploy from a branch，Branch 选 main，目录选 /(root)，保存。
4. 等待发布，取得 https://用户名.github.io/仓库名/ 地址。
5. 用 iPhone 的 Safari 打开该地址，点分享按钮，选择“添加到主屏幕”。
6. 从主屏幕图标打开收藏柜。

功能：相册选图、作品名称、价格、画师、日期、备注、自定义分类、搜索、详情、编辑、删除、累计金额、导入/导出备份。

本地数据注意：
- 数据属于当前设备上的网站存储。请定期使用“导出备份”。
- 清除 Safari 网站数据、重置设备或更换手机可能导致本地记录丢失。
- 没有 iCloud 自动同步；迁移时先导出 JSON，再在另一台设备导入。
- 首次部署后建议添加一条测试记录，关闭并重新打开确认数据仍在。
