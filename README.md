# Ren-PyndIDE 精选扩展索引

本仓库是 Ren-PyndIDE「扩展 → 精选与导入」的官方默认轻量索引源（`index.json`）。
只收录 **Ren'Py 原生扩展**（`.rpy` 脚本、纯 Python 模块、自定义控件 CDD、screen、演出与高级玩法脚本），**不是 Android 代码插件**。

## index.json 格式
```json
{
  "name": "Ren-PyndIDE 精选扩展",
  "version": 1,
  "extensions": [
    {
      "id": "community.example.extension",
      "name": "示例名称",
      "version": "1.0.0",
      "author": "作者",
      "description": "一句话说明",
      "category": "script",
      "downloadUrl": "https://github.com/owner/repo/releases/download/v1.0/ext.zip",
      "sha256": "64位十六进制SHA-256",
      "sizeBytes": 12345
    }
  ]
}
```

规则：
- `downloadUrl` 必须是 `https://`（或 `http://`）直链；zip 包内若带 `game/` 目录映射到项目 `game/` 下，否则映射到 `game/extensions/<id>/`。
- `sha256` 为必填强校验项，下载哈希不符会直接拒绝安装。
- 初始索引为空是刻意为之：只上架真实存在、经过审核、哈希核对无误的扩展，不放占位假条目。
- 社区投稿：提 PR 修改 `index.json`（附来源仓库与 SHA-256），或把扩展包放进本仓 `packages/<id>/` 后用对应 raw/release 链接。

索引直链：
`https://raw.githubusercontent.com/HanHugo/Ren-PyndIDE-extensions/main/index.json`

## 当前收录

| id | 名称 | 版本 | 分类 | 包路径 |
|---|---|---|---|---|
| `com.md3.kit` | MD3 (Material Design 3) 自实现组件库 | 1.0.0 | `ui` | `packages/com.md3.kit-1.0.0.zip` |

- 下载直链：`https://raw.githubusercontent.com/HanHugo/Ren-PyndIDE-extensions/main/packages/com.md3.kit-1.0.0.zip`
- SHA-256：`393f4590c4dc2ee9b824e2a55240931f4342b348b21067a2db4c0ae9f5263d4a`（3,634,933 字节）
- 包内结构：`renpy-ext.json`（`entryRoot = "game"`）+ `game/md3/*.py` + `game/md3_*.rpy` + `game/md3/assets/fonts/*.ttf`（字体遵循各自 OFL / Apache 许可）
