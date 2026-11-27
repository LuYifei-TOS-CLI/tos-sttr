# sttr for TerraMaster TOS

使用 `sttr` 转换字符串的编码和格式。上游开发者为 Abhimanyu Sharma，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-sttr/releases)

运行一组 Base64 转换示例。第一条编码文本，第二条把示例编码还原为 `hello`。

```sh
sttr base64-encode 'hello'
sttr base64-decode 'aGVsbG8='
```

## 隐私与来源

转换在 TNAS 上执行，结果显示在终端。把值直接写在命令行上，可能被 Shell 记录到命令历史。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/abhimanyu003/sttr) · [二进制发行](https://github.com/abhimanyu003/sttr/releases/tag/v0.2.30)
