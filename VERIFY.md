# 可选的下载验证

正常使用只需 [下载 ZIP](https://github.com/binqiangFan/MeshPaint/releases/download/v1.6.2/MeshPaint-1.6.2-Max2025-Win64.zip)，解压后拖入 MeshPaint.ms。启动时组件检查会自动完成。希望单独确认 ZIP 来源时，可按下列步骤操作。

## 版本 1.6.2

将 [独立签名](https://raw.githubusercontent.com/binqiangFan/MeshPaint/main/signatures/MeshPaint-1.6.2-Max2025-Win64.zip.sig) 和 [发布公钥](https://raw.githubusercontent.com/binqiangFan/MeshPaint/main/MeshPaint-release.pem) 与 ZIP 放在同一目录。在该目录打开已安装 OpenSSL 的终端，执行以下命令。

~~~sh
openssl dgst -sha256 -verify MeshPaint-release.pem -signature MeshPaint-1.6.2-Max2025-Win64.zip.sig MeshPaint-1.6.2-Max2025-Win64.zip
~~~

成功时显示 Verified OK。若验证失败，请停用该副本，从官方仓库重新下载。

- ZIP 的 SHA-256 为 b8897fa1ce1f5e5d0daf7f35040e152b8cd093079190f462e3ec35bb8f545db6
- 公钥指纹（SHA-256，DER SubjectPublicKeyInfo）为 210F335821583EF16A2E1C7AD091600687D305ED86BB5E09E7C4E5A3202156B4

## 版本 1.6.1

从 [1.6.1 发行页](https://github.com/binqiangFan/MeshPaint/releases/tag/v1.6.1) 下载对应 ZIP 和签名。公钥相同，按上面命令将两个文件名中的 1.6.2 都改为 1.6.1 即可。
