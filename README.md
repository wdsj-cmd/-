# Lophine 26.3 极其猫服务端语言包

服务端按 Minecraft 版本读取 `ver/<版本>` 分支根目录的 `release.json`，再从 `tag` 指定的 GitHub Release 下载 `lophine-<版本>-zh_jqm.zip`。

在 `ver/26.3` 分支维护 `26.3/zh_jqm/`。发布新译文时，在仓库根目录从包含译文的提交打包，并为这份提交创建版本标签，例如 `26.3-zh_jqm-r2`。ZIP 会输出到仓库目录的上一级。

```powershell
$archive = Join-Path (Split-Path -Parent $PWD.Path) 'lophine-26.3-zh_jqm.zip'
git archive --format=zip --prefix=locale/ --output=$archive HEAD -- 26.3/zh_jqm
(Get-FileHash -Algorithm SHA256 -LiteralPath $archive).Hash.ToLowerInvariant()
```

向该标签的 Release 只上传 `lophine-26.3-zh_jqm.zip`。将本地计算的 SHA-256 与 GitHub 给 ZIP 附件生成的 `digest` 比对，一致后在分支上更新 `release.json` 的 `tag`。回滚时将 `tag` 改回已有的可用发行标签。服务端在重启后首次加载 `zh_jqm` 时读取更新。
