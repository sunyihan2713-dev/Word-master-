# Word Master｜四六级单词本（iPad 网页 App）

## 部署
PWA 需要 HTTPS 网站地址。将本文件夹内全部文件上传到支持静态网站托管的服务，例如 GitHub Pages、Netlify 或 Cloudflare Pages。

### GitHub Pages 简要步骤
1. 登录 GitHub，新建一个 Public 仓库，例如 `word-master`。
2. 上传本文件夹中的全部文件（不要只上传 index.html）。
3. 仓库进入 Settings → Pages。
4. 在 Build and deployment 选择 Deploy from a branch，分支选 main，目录选 /(root)，保存。
5. 等待生成 HTTPS 地址，打开该地址确认网页正常运行。

## iPad 安装
1. 在 iPad 上用 Safari 打开部署后的 HTTPS 地址。
2. 点 Safari 的“分享”按钮（方框向上箭头）。
3. 选择“添加到主屏幕”。
4. 可将名称改为 Word Master，点“添加”。
5. 回到主屏幕，点击图标启动。

## 数据说明
- 单词、答题历史和每日进度保存在当前浏览器的 localStorage。
- 请定期在“学习统计 → 导出全部数据”中导出 JSON 备份。
- 换设备或更换浏览器时，需要导出后在新设备导入备份。
- 自动中文释义使用 MyMemory 在线翻译接口；近义词提示使用 Free Dictionary API。在线查询需要网络。
- 网页外壳可缓存离线打开，但在线查词和近义词提示离线不可用。
- 这是个人学习工具，不会自动导入整套四六级词库，只保存你主动添加的词。
