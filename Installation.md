# Windows

Although it is supported and regularly tested, prebuilt binaries are no longer provided by this Project.

# GNU/Linux

## Fedora

The Copr builds RPMs for latest Fedora. You can enable the repo via `dnf`:

```bash
sudo dnf copr enable librehat/shadowsocks
sudo dnf update
sudo dnf install shadowsocks-qt5
```

You may need to install a dnf plugin via the command below, before you can enable copr repo using `dnf`.

```bash
sudo dnf install dnf-plugins-core
```

If your distribution doesn't have `dnf`, you can download the corresponding yum repo from [Copr](https://copr.fedoraproject.org/coprs/librehat/shadowsocks/) and put it under `/etc/yum.repos.d/`, then install `shadowsocks-qt5` via `yum`:

```bash
sudo yum update
sudo yum install shadowsocks-qt5
```

## Arch

[Community](https://www.archlinux.org/packages/community/x86_64/shadowsocks-qt5/)

## Gentoo

[gentoo-zh](https://github.com/microcai/gentoo-zh) maintained by microcai

## Other distributions

### AppImage

For any modern 64-bit PC Linux distributions (newer than Debian Wheezy), you can download the latest [AppImage](http://appimage.org/) file from [Releases](https://github.com/shadowsocks/shadowsocks-qt5/releases) page. Then

```bash
chmod a+x Shadowsocks-Qt5-x86_64.AppImage
./Shadowsocks-Qt5-x86_64.AppImage
```

That is it! About AppImage, you can read their [documentation here](https://github.com/AppImage/AppImageKit/blob/appimagetool/master/README.md).

### Building from Source

Please follow instructions on [compiling](Compiling) page to build it from source.

If you're maintaining other distributions' repository for `ss-qt5`, please open an issue to ask for adding it to this wiki page.

# Mac OS X

Please follow instructions on [compiling](Compiling) page to build it from source.