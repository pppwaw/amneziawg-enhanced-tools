# AmneziaWG Enhanced · Linux 配置工具

`awge` 管理密钥、peer 和隧道参数，`awge-quick` 管理接口、地址、MTU 和路由。配套的 [AWGE 内核模块](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module) 按 Linux 协议号传输三层报文，包括 IPv4、IPv6 和 MPLS。每条链路只允许一个 peer。

软件版本为 `1.0.0`，**两端都要使用 AWGE 协议 v2**。该协议与原版 WireGuard、AmneziaWG 不互通。工具使用 `awge` 设备类型和 `/etc/awge/` 配置目录，安装时不会改写已有的 WG 或 AWG 配置。

## Debian 安装

在两端准备同一版本的 `awge-dkms` 和 `awge-tools` 包。以下示例适用于 Debian 13 amd64。

```sh
sudo apt install "linux-headers-$(uname -r)" ./awge-dkms_1.0.0-2_all.deb ./awge-tools_1.0.0-2_amd64.deb
sudo modprobe awge
awge --version
```

在其他架构或使用较旧 glibc 的发行版上，可在目标系统重新构建工具包。在本仓库根目录运行以下命令，生成的包位于上一级目录。

```sh
sudo apt install build-essential debhelper pkgconf
dpkg-buildpackage -b -us -uc
```

## 配置点对点链路

在两端各自的空目录生成独立密钥。只交换 `public.key`。

```sh
umask 077
awge genkey | tee private.key | awge pubkey > public.key
```

在 A 上创建 `/etc/awge/awge0.conf`，权限设为 `0600`。将占位符替换为相应密钥和可达的对端地址。

```ini
[Interface]
PrivateKey = <A 的私钥>
Address = 10.0.1.1/30
ListenPort = 51820
Table = off

[Peer]
PublicKey = <B 的公钥>
Endpoint = [2001:db8:1::2]:51820
```

在 B 上使用 B 的私钥和 A 的公钥，`Address` 改为 `10.0.1.2/30`，`Endpoint` 填 A 的实际地址。若 B 被动等待 A 发起握手，B 可以省略 `Endpoint`。两端均需允许相应 UDP 流量。

两端各运行一次以下命令，然后在 A 上用 `ping 10.0.1.2` 验证链路。

```sh
sudo awge-quick up awge0
sudo awge show awge0
```

- 示例使用直连路由，`Table = off` 时可以省略 `AllowedIPs`。若要由 `awge-quick` 自动添加远端网段的路由，移除 `Table = off` 并在 `[Peer]` 中设置 `AllowedIPs`。
- **`AllowedIPs` 不过滤流量。** 自 `awge-dkms` 的 `1.0.0-2` 修订版起，已认证的 peer 可以发送任意内层协议和源地址。只更新工具不会改变收包行为。升级时请在两端重新加载新内核模块，按需在 Linux 侧配置过滤规则。
- Linux 负责处理和转发收到的协议。MPLS 使用内核标签表，参见[两节点 MPLS 示例和报文格式](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module#两节点-mpls-示例)。
- 自动 MTU 取外层 MTU 减去 `84 + S4`，预留 IPv6 外层开销。路径 MTU 为 1500 且 `S4 = 0` 时，接口 MTU 为 1416，可承载 1400 字节 IP 报文和四层 MPLS 标签。显式指定 `MTU` 会覆盖自动计算。

手动关闭可运行 `sudo awge-quick down awge0`。如需由 systemd 管理，先关闭手动启动的接口，再运行 `sudo systemctl enable --now awge-quick@awge0`。仅修改 peer 配置时可用 `sudo systemctl reload awge-quick@awge0`，地址、路由和 MTU 的变化需要重新启动接口。

## Building

    $ cd src
    $ make

There are no dependencies other than a good C compiler and a sane libc.
The build target is `wg`. On Linux, `make install` installs it as `awge` together with the optional `awge-quick` script.

## Installing

    # make install

The following variables control installation and build options.

  * `PREFIX`               default: `/usr`
  * `DESTDIR`              default:
  * `SYSCONFDIR`           default: `/etc`
  * `BINDIR`               default: `$(PREFIX)/bin`
  * `LIBDIR`               default: `$(PREFIX)/lib`
  * `MANDIR`               default: `$(PREFIX)/share/man`
  * `BASHCOMPDIR`          default: `$(PREFIX)/share/bash-completion/completions`
  * `RUNSTATEDIR`          default: `/var/run`
  * `SYSTEMDUNITDIR`       default: systemd unit directory from pkg-config or `$(PREFIX)/lib/systemd/system`
  * `PKG_CONFIG`           default: `pkg-config`

  * `WITH_BASHCOMPLETION`  default: [auto-detect]
  * `WITH_WGQUICK`         default: [auto-detect]
  * `WITH_SYSTEMDUNITS`    default: [auto-detect]
  * `DEBUG`                default:

  * `WITH_BASHCOMPLETION` decides whether or not bash completion files for the
    tools are installed. This is just a nice thing for people who have bash.
    If you don't have bash, or don't want this, set the environment variable
    to `no`. If you'd like to force its use, even if bash-completion isn't
    detected in `DESTDIR`, then set it to `yes`.

  * `WITH_WGQUICK` decides whether or not the awge-quick(8) script is installed.
    This is a very quick and dirty bash script for reading a few extra
    variables from awge(8)-style configuration files, and automatically
    configures the interface. If you don't have bash, you probably don't want
    this at all. Likewise, if you already have a working network management
    tool or configuration, you probably want to integrate awge(8) or the direct
    AWGE Netlink API into your network manager, rather than using awge-quick(8).
    But for folks who like simple quick and dirty scripts, this is nice. If you'd
    like to force its use, even if bash isn't detected in DESTDIR, then set it
    to `yes`.

  * `WITH_SYSTEMDUNITS` decides whether or not systemd units are installed for
    awge-quick(8). If you don't use systemd, you certainly don't want this, and
    should set it to `no`. If systemd isn't auto-detected, but you still would
    like to install it, set this to `yes`.

  * `DEBUG` decides whether to build with `-g`, when set to `yes`.

If you're a simple `make && make install` kind of user, you can get away with
not setting these variables and relying on the auto-detection. However, if
you're writing a package for a distro, you'll want to explicitly set these,
depending on what you want.

已有内核模块时，可用 `sudo ip link add awge0 type awge` 和 `sudo awge setconf awge0 /path/to/awge.conf` 手工管理接口。`setconf` 仅接受隧道参数，`Address`、`Table` 和 `MTU` 等选项由 `awge-quick` 处理。完整用法见 [awge(8)](src/man/wg.8) 和 [awge-quick(8)](src/man/wg-quick.8)。

## `contrib/`

The `contrib/` subdirectory contains various scripts and examples. Most of these
are not immediately useful for production use, but should provide inspiration for
creating fully-featured tools. See the `README` in each directory.

These examples target WireGuard and are excluded from the AWGE Debian package.

## License

Based on [AmneziaWG tools](https://github.com/amnezia-vpn/amneziawg-tools).
This project is released under the [GPLv2](COPYING).
