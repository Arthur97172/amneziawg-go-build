**English** | [中文](README.md)

# amneziawg-go OpenWrt Core Builder

This repository automatically checks for new official amneziawg-go tags every three days.
> Upstream source: <https://github.com/amnezia-vpn/amneziawg-go>

The upstream repository does not publish release binaries and only maintains git tags, so the workflow fetches the latest tag and builds from source.

When a new version is detected, the workflow automatically:

1. Fetches the latest amneziawg-go source code
2. Cross-compiles static binaries for OpenWrt devices with Go (`CGO_ENABLED=0`)
3. Packages `amneziawg-go` and the license file
4. Publishes a GitHub Release for each supported architecture together with `SHA256SUMS`

Designed to work together with:

👉 https://github.com/Arthur97172/luci-app-amneziawg

Server mode in the LuCI app requires the `/usr/bin/amneziawg-go` runtime. Extract the archive for your architecture, install `amneziawg-go` to `/usr/bin/amneziawg-go` with `0755` permissions, then start the service from **Basic info**.

### Features

- Automatic amneziawg-go tag version monitoring
- Automatic static cross-compilation for OpenWrt
- Automatic GitHub Release publishing with checksum files
- Wide architecture support
- Pure Go cross-compilation without the OpenWrt SDK

### Supported Architectures

| Architecture | Package |
|-------------|---------|
| x86_64 | amneziawg-go_*_linux-x86_64.tar.gz |
| aarch64 | amneziawg-go_*_linux-aarch64.tar.gz |
| armv7l | amneziawg-go_*_linux-armv7l.tar.gz |
| mips64-softfloat | amneziawg-go_*_linux-mips64-softfloat.tar.gz |
| mips64el-softfloat | amneziawg-go_*_linux-mips64el-softfloat.tar.gz |
| riscv64 | amneziawg-go_*_linux-riscv64.tar.gz |
| loongarch64 | amneziawg-go_*_linux-loongarch64.tar.gz |

### Archive Contents

```
amneziawg-go_<version>_linux-<arch>/
├── amneziawg-go   # Userspace AmneziaWG daemon, installed as /usr/bin/amneziawg-go
└── LICENSE        # Upstream license
```

### Manual Trigger

Open **Build amneziawg-go Core → Run workflow** on GitHub Actions, tick `force_build` to ignore version detection and rebuild/publish.

---

## Related Projects

- LuCI App: https://github.com/Arthur97172/luci-app-amneziawg
- Upstream source: https://github.com/amnezia-vpn/amneziawg-go
- OpenWrt packaging: https://github.com/amnezia-vpn/amneziawg-openwrt
- amneziawg-tools builder: https://github.com/Arthur97172/amneziawg-tools-build

## License

[MIT](LICENSE) (upstream amneziawg-go project, originally WireGuard-Go)
