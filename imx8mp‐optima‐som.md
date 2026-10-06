## 1. Host System Requirements

> Yocto releases tested on Host machine versions

| Yocto     | Host           |
| --------- | -------------- |
| Scarthgap | `Ubuntu 20.04` |

> Please ensure you have git installed in your host machine.

```
sudo apt-get install git
```

> Setting up the Repo utility

```
mkdir ~/bin
```

```
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
```

```
chmod a+x ~/bin/repo
```

```
export PATH=~/bin:$PATH
```

> Create a work directory

```
mkdir my-yocto-bsp && cd my-yocto-bsp
```

> Install the BSP repo

```
repo init -u https://github.com/<org>/<manifest-repo> -b <branch> -m <manifest>.xml
```

## 2. Create the build directory

> [!NOTE]
> Select `DISTRO` and `MACHINE` from the table and use it in the following commands

| `distro`           | Description              |
| ------------------ | ------------------------ |
| `fsl-imx-wayland`  | Pure wayland graphics    |
| `fsl-imx-xwayland` | wayland graphics and X11 |

| `machine`          | Description                |
| ------------------ | -------------------------- |
| `<machine-name-1>` | i.MX93, 512MB RAM, SOM     |
| `<machine-name-2>` | i.MX93, 1GB RAM, SOM       |

> Configure the `distro` and `machine`. Create a build directory

```
DISTRO=<distro> MACHINE=<machine> source <setup-script>.sh -b build_dir
```

## 3. Build an Image

> Setup the environment

```
source setup-environment build_dir
```

> Run bitbake command to start build

```
bitbake <image>
```

## 4. Output Image Location

```
ls /home/${USER}/<workdir>/<build_dir>/tmp/deploy/images/<machine>
```

## 5. Booting

| Components                | Images                      |
| ------------------------- | --------------------------- |
| Example of **Bootloader** | `imx-boot-<machine>-sd.bin` |
| Example of **kernel**     | `Image--<version>.bin`      |
| Example of **dtb**        | `<board>.dtb`               |
| Example of **rootfs**     | `<image>.rootfs.tar.zst`    |

## 6. SD Card preparation

> Follow steps in link to create bootable SD Card

- [SD Card Creation](https://github.com/<org>/<repo>/wiki/<sd-card-page>)

## 7. **Board power up and booting**

- Insert **SD Card** on SD card **J8** connector
- Connect **12V DC** power supply to **J1** connector

## 8. **Root File System Login details**

| Root Username | root |
| ------------- | ---- |

---

Go Back to [HOME](https://github.com/<org>/<repo>/wiki)

**Company Name - 2026**