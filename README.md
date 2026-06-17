# NGS-KG+ Theme Marketplace

NGS-KG+ 主题市场注册表 / 分发仓库。

## 如何提交主题

1. Fork 本仓库
2. 在 `registry.json` 的 `themes` 数组中添加你的主题条目
3. 创建 Pull Request
4. 审核通过后合并，主题即出现在 App 的市场中

## 主题包规范

主题包为 ZIP 格式，须包含 `manifest.json`（manifest v2），详细规范见 [NGS-KG 主仓库 THEME.md](https://github.com/Tangmjiu/NGS-KG/blob/android/THEME.md)。

## 发布主题

主题通过 GitHub Releases 分发：
1. 在主题仓库创建 Release
2. 上传 `theme-name.zip` 和 `preview.png` 作为 Release Assets
3. 将 `registry.json` 中的 `download_url` / `preview_url` 指向对应的 Release Asset URL

## License

MIT
