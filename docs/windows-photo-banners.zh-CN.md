# Windows 照片横幅分支

`fix/windows-photo-banners` 只改 Windows 端。新照片和截图沿用 NectarLink 原生缩略图、复制、保存和图片 ID。提示保持静音，但不再要求 Windows 隐藏横幅。无需额外进程、模拟点击或本地 API。手机通知（如 QQ）仍遵循各自的通知规则。

## 构建和验证

在 Fork 的 Actions → CI → Run workflow 中选择此分支，勾选 `pr_scope`。下载 `nectarlink-windows-x64` 构件。命令行等价操作（在本地仓库运行）：

```sh
gh workflow run ci.yml -R 1naruto-1/nectarlink --ref fix/windows-photo-banners -f pr_scope=true
```

Windows 本地构建依赖见 [构建与测试](technical/building-and-testing.md)。回归测试：

```sh
cargo test --locked -p nectarlink-desktop photo_previews_pop_up_quietly
```

退出旧版弹窗助手后再测试。打开 Windows 的 NectarLink 通知横幅，确认专注助手允许该应用。连续截两张不同的图，分别在通知上点「复制」和「保存」，核对原图。横幅不应有提示音，已静默的聊天通知不应弹出。

## 合并上游更新

`origin` 是个人 Fork，`upstream` 是官方仓库。保留 `main` 作为上游基线；在工作区干净时执行：

```sh
git fetch upstream main
git switch fix/windows-photo-banners
git merge upstream/main
git push origin fix/windows-photo-banners
```

重新运行 CI。升级官方版本可能覆盖此修复；若上游已支持静音照片横幅，优先使用官方版本。
