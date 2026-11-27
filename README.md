# age for TerraMaster TOS

使用 `age` 加密和解密文件。包内包含 `age-keygen` 和 `age-inspect` 等上游命令。上游开发者为 Filippo Valsorda and age contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-age/releases)

在自己的工作目录运行以下命令。先生成一对密钥，然后对输入文件加密并试解密。

```sh
umask 077
age-keygen -o identity.txt
recipient=$(age-keygen -y identity.txt)
age -r "$recipient" -o 资料.txt.age 资料.txt
age -d -i identity.txt -o 恢复.txt 资料.txt.age
```

## 隐私与来源

示例在 TNAS 上读取和写入本地文件。`identity.txt` 含用于解密的私钥，限制其访问权限并单独备份。可把公钥发给需要为你加密文件的人。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://age-encryption.org) · [对应上游源码](https://github.com/FiloSottile/age/tree/v1.3.2)
