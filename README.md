# AmneziaWG Enhanced · Linux configuration tools

`awge` manages keys, peers and tunnel settings. `awge-quick` manages interfaces, addresses, MTU and routes. The [AWGE kernel module](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module) carries IPv4, IPv6, MPLS and other Layer 3 traffic while preserving each packet's Linux protocol identifier. Each `awge` interface supports at most one peer.

Release `1.0.0` requires **AWGE protocol v2 on both ends**. This protocol is incompatible with standard WireGuard and AmneziaWG. The tools use the `awge` device type and store configuration files in `/etc/awge/`. Installation leaves existing WireGuard and AmneziaWG configurations untouched.

## Debian installation

Download matching versions of [awge-dkms](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module/releases/tag/v1.0.0) and [awge-tools](https://github.com/pppwaw/amneziawg-enhanced-tools/releases/tag/v1.0.0) on both routers. On Debian 13 amd64, run the following commands from the directory containing both packages.

```sh
sudo apt install "linux-headers-$(uname -r)" ./awge-dkms_1.0.0-2_all.deb ./awge-tools_1.0.0-2_amd64.deb
sudo modprobe awge
awge --version
```

For other architectures or distributions with an older glibc, rebuild the tools package on the target system. Run the following commands from the repository root. The package appears in the parent directory.

```sh
sudo apt install build-essential debhelper pkgconf
dpkg-buildpackage -b -us -uc
```

## Point-to-point configuration

On each router, generate a separate key pair in an empty directory. Exchange only the `public.key` files.

```sh
umask 077
awge genkey | tee private.key | awge pubkey > public.key
```

On router A, create `/etc/awge/awge0.conf` with permissions `0600`. Replace the key placeholders with the corresponding keys and the example endpoint with router B's reachable address and UDP port.

```ini
[Interface]
PrivateKey = <A_PRIVATE_KEY>
Address = 10.0.1.1/30
ListenPort = 51820
Table = off

[Peer]
PublicKey = <B_PUBLIC_KEY>
Endpoint = [2001:db8:1::2]:51820
```

On router B, use B's private key and A's public key. Set `Address` to `10.0.1.2/30` and `Endpoint` to A's reachable address and UDP port. You can omit `Endpoint` on B if B waits for A to initiate the handshake. Allow the corresponding UDP traffic on both routers.

Run the following commands on both routers, then run `ping 10.0.1.2` on A to verify the link.

```sh
sudo awge-quick up awge0
sudo awge show awge0
```

- This example uses a directly connected route. With `Table = off`, you can omit `AllowedIPs`. To have `awge-quick` add routes to remote networks, remove `Table = off` and set `AllowedIPs` in the `[Peer]` section.
- **`AllowedIPs` does not filter traffic.** Starting with `awge-dkms` revision `1.0.0-2`, an authenticated peer can send packets with any inner protocol and source address. Upgrading the tools alone leaves the receive behavior unchanged. Reload the new kernel module on both routers after upgrading and configure Linux filtering rules as needed.
- Linux handles packet processing and forwarding. MPLS uses the kernel label table. See the [two-node MPLS example](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module#two-node-mpls-example) and [packet format](https://github.com/pppwaw/amneziawg-enhanced-linux-kernel-module#packet-format-and-mtu).
- `awge-quick` subtracts `84 + S4` bytes from the outer MTU to allow for IPv6 encapsulation. With a path MTU of 1500 and `S4 = 0`, the interface MTU is 1416, enough for a 1400-byte IP packet and four MPLS labels. Setting `MTU` explicitly overrides this calculation.

To bring the interface down manually, run `sudo awge-quick down awge0`. To switch to systemd, first bring down the manually started interface, then run `sudo systemctl enable --now awge-quick@awge0`. If only the peer settings change, run `sudo systemctl reload awge-quick@awge0`. Restart the interface after changing addresses, routes or the MTU.

## Building

    $ cd src
    $ make

There are no dependencies other than a good C compiler and a sane libc.
The build target is `wg`. On Linux, `make install` installs it as `awge` together with the optional `awge-quick` script.

## CI and releases

The [Packages workflow](.github/workflows/packages.yml) builds and tests
`awge-tools` on Debian 13 amd64. It also builds the Ubuntu, Alpine and
Windows ZIP archives. Branch pushes, pull requests and manual runs only
upload Actions artifacts.

Pushing a **new** tag matching the upstream or full Debian version in
`debian/changelog` publishes the `.deb`, ZIP archives and their `.sha256`
files together on [GitHub Releases](https://github.com/pppwaw/amneziawg-enhanced-tools/releases)
after all builds pass. For example, version `1.0.0-2` accepts `v1.0.0` or
`v1.0.0-2`. Existing releases are left intact. Verify the downloaded
Debian package with `sha256sum -c awge-tools_*.deb.sha256`.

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

With the kernel module installed, you can manage the interface manually with `sudo ip link add awge0 type awge` and `sudo awge setconf awge0 /path/to/awge.conf`. The `setconf` command accepts only tunnel settings. Options such as `Address`, `Table` and `MTU` belong to `awge-quick`. See [awge(8)](src/man/wg.8) and [awge-quick(8)](src/man/wg-quick.8) for details.

## `contrib/`

The `contrib/` subdirectory contains various scripts and examples. Most of these
are not immediately useful for production use, but should provide inspiration for
creating fully-featured tools. See the `README` in each directory.

These examples target WireGuard and are excluded from the AWGE Debian package.

## License

Based on [AmneziaWG tools](https://github.com/amnezia-vpn/amneziawg-tools).
This project is released under the [GPLv2](COPYING).
