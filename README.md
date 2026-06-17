# NGS-KG+ Theme Marketplace

NGS-KG+ 主题市场注册表 / 分发仓库。

主题包 ZIP 文件直接托管在本仓库的 `themes/` 目录下，通过 `raw.githubusercontent.com` 分发。

## 目录结构

```
ngs-kg-themes/
├── registry.json                  # 主题注册表（市场索引）
├── themes/
│   └── <theme-id>/
│       ├── preview.png            # 市场列表预览图（270×270px）
│       └── <theme-id>.zip         # 主题包（manifest v2 格式）
└── README.md
```

## 如何提交主题

1. Fork 本仓库
2. 在 `themes/` 下创建你的主题目录 `themes/<your-theme-id>/`
3. 放入 `preview.png` 和 `<your-theme-id>.zip`
4. 在 `registry.json` 的 `themes` 数组中添加你的主题条目
5. 创建 Pull Request

详细主题包制作规范见 [NGS-KG 主仓库 THEME.md](https://github.com/Tangmjiu/NGS-KG/blob/android/THEME.md)。

## registry.json 条目字段

| 字段 | 类型 | 必填 | 说明 |
|------|------|:----:|------|
| `id` | string | ✅ | 唯一标识，与目录名一致 |
| `name` | string | ✅ | 显示名称 |
| `author` | string | ✅ | 作者 |
| `version` | int | ✅ | 主题包版本号 |
| `description` | string | ✅ | 简短描述 |
| `preview_url` | string | ✅ | 预览图 raw 直链 |
| `download_url` | string | ✅ | ZIP 文件 raw 直链 |
| `tags` | string[] | ❌ | 分类标签 |
| `file_size_bytes` | int | ✅ | ZIP 文件大小（字节） |
| `min_app_version` | string | ❌ | 最低兼容 App 版本 |

## License

MIT
