# 广信中学 · 校园漫游

用 Three.js 0.175 做的 **单文件 HTML** 3D 校园漫游 —— 在浏览器里第一人称逛广信中学。

- 在线体验：https://gxzx-d6ganqm4jbee29b17-1487738350.tcloudbaseapp.com/
- 管理后台：https://gxzx-d6ganqm4jbee29b17-1487738350.tcloudbaseapp.com/admin.html
- 172 个出生点 · 12 条导览路线 · 154 个地图落点 · 557 项通行测试通过
- 天气（晴 / 阴 / 雨 / 雪 / 雾）、昼夜循环、晚霞 / 彩虹、风吹树摇
- 留言板、私密建议、心愿树（公开红签）、管理后台（查看 / 隐藏 / 恢复 / 删除）
- 手机触屏支持（左下摇杆移动、滑动画面转头）

## 📦 下载完整工程（9.5 GB）

> 注：GitHub 的 Release 附件名会去掉中文字符，所以附件名改成了 ASCII 的 `gxzx-campus-walkthrough.zip.001` … `.020`（内容与文件名无影响）。


GitHub 仓库内单文件不能超过 100 MB，Release 的单个附件上限 2 GB，所以完整工程压缩包被切成 **20 卷**，
放在 [Releases](https://github.com/Yuyiwen927/gxzx-campus-walkthrough/releases/latest)：

| 文件 | 大小（字节） |
|---|---:|
| `gxzx-campus-walkthrough.zip.001` … `.019`（每个） | 509,938,044 |
| `gxzx-campus-walkthrough.zip.020` | 509,938,036 |

**合并**（把 20 个分卷下到同一个文件夹）：

- 用 **7-Zip** 打开 `.001` 解压（它会自动把 20 卷接起来），或者
- Windows 命令提示符（把卷名依次写出来）：

```
copy /b "gxzx-campus-walkthrough.zip.001"+"gxzx-campus-walkthrough.zip.002"+"gxzx-campus-walkthrough.zip.003"+"gxzx-campus-walkthrough.zip.004"+"gxzx-campus-walkthrough.zip.005"+"gxzx-campus-walkthrough.zip.006"+"gxzx-campus-walkthrough.zip.007"+"gxzx-campus-walkthrough.zip.008"+"gxzx-campus-walkthrough.zip.009"+"gxzx-campus-walkthrough.zip.010"+"gxzx-campus-walkthrough.zip.011"+"gxzx-campus-walkthrough.zip.012"+"gxzx-campus-walkthrough.zip.013"+"gxzx-campus-walkthrough.zip.014"+"gxzx-campus-walkthrough.zip.015"+"gxzx-campus-walkthrough.zip.016"+"gxzx-campus-walkthrough.zip.017"+"gxzx-campus-walkthrough.zip.018"+"gxzx-campus-walkthrough.zip.019"+"gxzx-campus-walkthrough.zip.020" "gxzx-campus-walkthrough.zip"
```

- 或用 Python（同一文件夹里）：

```
python -c "import glob;open('gxzx-campus-walkthrough.zip','wb').write(b''.join(open(f,'rb').read() for f in sorted(glob.glob('*.zip.0*'))))"
```

合并后完整 zip 的 SHA-256：

```
B76FDC35904F67581D61AEF9B1994B66CCEC0B96202113351526286E126A03E7
```

## 压缩包里有什么

- `10s\` — 主工程（源码 `work\gx\` + `outputs\` 成品 + tests + quality 截图 + node_modules + 模型）
- `new-chat\` — 最近一轮改动的源码（`work\src\`）与产出
- `请先看-合作说明.md` — 目录结构、怎么改、怎么构建、怎么部署
- `请先看-完整工程说明.md` — 包内容说明与被略去的原始素材清单
- `部署流程-CloudBase.md` — 上线步骤

详细说明直接看仓库里的三份文档：

- [请先看-合作说明.md](./请先看-合作说明.md)
- [请先看-完整工程说明.md](./请先看-完整工程说明.md)
- [部署流程-CloudBase.md](./部署流程-CloudBase.md)

## 开发环境

Windows、Node.js 24、Chrome（Playwright 测试）、Python 3.12、Blender 5.2.2 LTS。
源码里保留了原开发机的绝对路径（`C:\Users\yyqju\...`），换机器后要改成自己的；
`new-chat\work\` 的 build 脚本要设 `GX_ROOT` 指向 `10s\work\gx`。

## 注意

- 出于隐私，包里**没有**项目方提供的原始照片 / 截图 / 视频，也**没有**任何账号、密码、API key、管理员密码。
- 模型依据 2025-01-13 的 Esri World Imagery 等资料；部分为估算，**不能用于现场测绘或施工**。
- 许可：Three.js 0.175.0（MIT）；Poly Haven（CC0）；Esri World Imagery。
