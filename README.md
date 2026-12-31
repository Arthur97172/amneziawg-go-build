[English](README.en.md) | **中文**

# amneziawg-go OpenWrt Core Builder

## 中文说明

本项目每三天自动检查 AmneziaWG 官方是否发布新的 amneziawg-go 版本。
> 官方源码：<https://github.com/amnezia-vpn/amneziawg-go>

上游仓库不提供 Release 二进制文件，只维护 git tag，因此工作流直接按最新 tag 拉取源码并编译。

当检测到新版本时，将自动：

1. 获取最新 amneziawg-go 源码
2. 使用 Go 交叉编译适用于 OpenWrt 设备运行的静态二进制文件（`CGO_ENABLED=0`）
3. 打包 `amneziawg-go` 和许可证文件
4. 自动发布对应架构的 GitHub Release，并生成 `SHA256SUMS`

配合以下 LuCI 插件使用：

👉 https://github.com/Arthur97172/luci-app-amneziawg

LuCI 插件的服务端模式需要 `/usr/bin/amneziawg-go` 运行时。解压对应架构的压缩包，将 `amneziawg-go` 安装到 `/usr/bin/amneziawg-go` 并赋予 `0755` 权限后即可在「基本信息」中启动服务。

### 功能特点

- 自动检测 amneziawg-go 最新标签版本
- 自动交叉编译 OpenWrt 可用的静态二进制
- 自动发布 GitHub Release 与校验文件
- 支持多种 OpenWrt 主流架构
- 无需 OpenWrt SDK，纯 Go 交叉编译

### 支持架构

| 架构 | 包名 |
|-------------|---------|
| x86_64 | amneziawg-go_*_linux-x86_64.tar.gz |
| aarch64 | amneziawg-go_*_linux-aarch64.tar.gz |
| armv7l | amneziawg-go_*_linux-armv7l.tar.gz |
| mips64-softfloat | amneziawg-go_*_linux-mips64-softfloat.tar.gz |
| mips64el-softfloat | amneziawg-go_*_linux-mips64el-softfloat.tar.gz |
| riscv64 | amneziawg-go_*_linux-riscv64.tar.gz |
| loongarch64 | amneziawg-go_*_linux-loongarch64.tar.gz |

### 压缩包内容

```
amneziawg-go_<版本>_linux-<架构>/
├── amneziawg-go   # 用户态 AmneziaWG 守护进程，安装为 /usr/bin/amneziawg-go
└── LICENSE        # 上游许可证
```

### 手动触发

在 GitHub Actions 页面选择 **Build amneziawg-go Core → Run workflow**，勾选 `force_build` 可忽略版本检测强制重新编译并发布。

---

## 相关项目

- LuCI 插件：https://github.com/Arthur97172/luci-app-amneziawg
- 上游源码：https://github.com/amnezia-vpn/amneziawg-go
- OpenWrt 打包：https://github.com/amnezia-vpn/amneziawg-openwrt
- amneziawg-tools 编译仓库：https://github.com/Arthur97172/amneziawg-tools-build

## 许可证

[MIT](LICENSE)（上游 amneziawg-go 项目，原 WireGuard-Go）
