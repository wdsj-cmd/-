# Lophine 26.3 极其猫服务端语言包

服务端按 Minecraft 版本读取 `ver/<版本>` 分支根目录的 `release.json`，再从 `tag` 指定的 GitHub Release 下载 `lophine-<版本>-zh_jqm.zip`。

在 `ver/26.3` 分支维护 `26.3/zh_jqm/`。发布新译文时，从包含译文的提交打包并创建对应的版本标签，例如 `26.3-zh_jqm-r2`。

```powershell
$archive = 'lophine-26.3-zh_jqm.zip'
git archive --format=zip --prefix=locale/ --output=$archive HEAD -- 26.3/zh_jqm
$hash = (Get-FileHash -Algorithm SHA256 -LiteralPath $archive).Hash.ToLowerInvariant()
"$hash  $archive" | Set-Content -Encoding ascii -LiteralPath "$archive.sha256"
```

将 ZIP 和 SHA-256 校验文件上传到该标签的 Release。核对 ZIP 附件的 GitHub `digest` 后，在分支上更新 `release.json` 的 `tag`。回滚时将 `tag` 改回已有的可用发行标签。服务端在重启后首次加载 `zh_jqm` 时读取更新。
