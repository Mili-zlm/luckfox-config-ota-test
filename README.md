# luckfox-config-ota

托管 `luckfox-config` 的 OTA 二进制和版本清单。

## 功能

- ARMv7 / ARM64 更新文件。
- `latest.json` 版本检查入口。

## 生成 OTA 包

在 WSL 源码目录执行，需要 Go 和 GNU Make：

```bash
cd <luckfox-config-go>/
VERSION=v0.0.4
OTA_STAGE=$(mktemp -d /tmp/luckfox-ota.XXXXXX)

make ota-package \
    VERSION="$VERSION" \
    OTA_BINARIES=dist \
    OTA_OUTPUT="$OTA_STAGE/site" \
    OTA_NOTES="$VERSION:更新luckfox-config。"
```

`v0.0.4` 为示例，升级版本需高于设备当前版本。命令生成两个二进制、版本清单和可选板端配置，不自动上传。

## 发布

在同一 WSL 终端操作，仓库需已启用 GitHub Pages。

先检查工作区，处理已有修改：

```bash
cd <luckfox-config-ota>/
git status --short
```

上传新版本文件，目标版本目录应尚不存在：

```bash
git switch main
git pull --ff-only origin main
mkdir -p releases
```

检查通过后继续：

```bash
cp -a "$OTA_STAGE/site/releases/$VERSION" releases/
git add releases/$VERSION
git commit -m "release: add $VERSION binaries"
git push origin main
```

等待 Pages 部署完成，确认两个二进制可下载且 SHA256 与生成的清单一致，再更新入口：

```bash
mkdir -p armv7 arm64
cp "$OTA_STAGE/site/armv7/latest.json" armv7/latest.json
cp "$OTA_STAGE/site/arm64/latest.json" arm64/latest.json
git add armv7/latest.json arm64/latest.json
git commit -m "release: update OTA channels to $VERSION"
git push origin main
```

发布顺序：**二进制 → 下载验证 → latest.json**。

## 备用站（可选）

打包时通过 `OTA_MIRROR_URL` 指定已部署的 HTTPS 备用站，并同步发布文件。将生成的 `luckfox-config-ota.json` 放到开发板 `/etc/`，权限设为 `0644`。使用默认主站时无需部署此配置文件。
