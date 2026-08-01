# kunkai2002.github.io

域名根站点。存在的理由是 **`.well-known/assetlinks.json`** —— 安卓的
Digital Asset Links 只认域名根目录，而 `qingdao-trip-planner` 是子路径仓库，
放不了这个文件。

## 🔴 改之前必看

- **`.nojekyll` 不能删。** GitHub Pages 默认跑 Jekyll，而 Jekyll
  **会跳过所有以 `.` 开头的目录**，`.well-known/` 首当其冲。
  删了它 `assetlinks.json` 会 404，安卓 App 顶部的地址栏会重新冒出来，
  而且不会有任何报错提示你。
- **`assetlinks.json` 里的指纹必须跟 APK 的签名密钥对得上。**
  换密钥就要同步换这里，否则验证失败、退回带地址栏的 Custom Tab。
  密钥本体与指纹记在 `D:\kun-workspace\backup\20260801-qingdao-android-keystore\README.txt`。

## 当前登记的 App

| 包名 | 对应站点 |
| --- | --- |
| `io.github.kunkai2002.qingdao` | https://kunkai2002.github.io/qingdao-trip-planner/ |

验证方法：

```bash
curl -s https://kunkai2002.github.io/.well-known/assetlinks.json
```
