# ∞ 更新源

∞ 应用内更新读取本仓库 `version.json`：
https://raw.githubusercontent.com/Xander-zxx/infinity-updates/main/version.json

## 发布新版流程
1. 打包新版安装包 ∞-Setup-x.y.z.exe，算 SHA256 和字节数。
2. 在本仓库创建 Release（标签 vX.Y.Z），上传安装包为资产（文件名用 infinity-Setup-x.y.z.exe，避免中文/符号乱码）。
3. 更新 version.json 的 version / notes / url / sha256 / size 并提交。
4. 用户在 ∞ 里点检查更新即可自动下载安装。
