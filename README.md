# Windows Server for Containerlab

Place this folder within a vrnetlab checkout. Supply an English x64 Windows Server ISO with a Standard or Datacenter image. The ISO determines the Windows Server release. Evaluation media can omit a product key. Set `WIN_PRODUCT_KEY` if your setup media requires one.

## Configure the lab password

Open `Makefile` and enter your own Windows Server password after `export WIN_ADMIN_PASSWORD ?=`. Leave the value unquoted. In a Makefile password, write a literal dollar sign as `$$` and a literal hash as `\#`. Keep your edited Makefile local. An already exported `WIN_ADMIN_PASSWORD` takes precedence over the value in the file.

Choose a password that meets Windows Server's complexity requirements. Setup uses it for `clab`, automatic sign-in, and the built-in `Administrator` account. Sign in to RDP as `clab` with the password you chose. Existing disks keep their original password.

If you prefer to keep the password out of the Makefile, enter it in Bash with a hidden prompt before building:

```bash
read -r -s -p "Windows lab administrator password: " WIN_ADMIN_PASSWORD
printf '\n'
export WIN_ADMIN_PASSWORD
```

### Build the image

```bash
# Server Core (default)
WIN_ISO=/path/to/WindowsServer.iso make build

# Server with Desktop Experience
WIN_SERVER_MODE=desktop WIN_ISO=/path/to/WindowsServer.iso make build
```

Keep the generated answer files, answer ISO, disk, and Docker image private. They contain or use the chosen credentials.

Use `kind: generic_vm` and `image: vrnetlab/microsoft_windows:windowsserver-core` in the Containerlab topology. For the full graphical desktop, use `vrnetlab/microsoft_windows:windowsserver-desktop`. Server Core provides PowerShell and SConfig. Switching installation options requires a fresh install.

The two options use separate disks and build directories. To keep several releases of one option, set distinct `WIN_DISK` and `BUILD_DIR` values. Keep the disk beside the Makefile for image packaging. Its basename determines the image tag. Use `make install-qcow2` for disk installation without Docker packaging. An interrupted install can resume at the second boot after the first phase completes. If phase one fails, use a fresh disk and build directory or use `REBUILD=1` to replace the incomplete disk. Windows setup requires writable KVM, QEMU, OVMF, swtpm, wimtools, genisoimage, and permission to mount the ISO.

Nano Server runs as the `mcr.microsoft.com/windows/nanoserver` container base image on a compatible Windows container host. Use a tag compatible with the host. The ISO installer prints that guidance when `WIN_SERVER_MODE=nano` is selected.

[Microsoft Windows Server installation options](https://learn.microsoft.com/windows-server/get-started/install-options-server-core-desktop-experience) · [Windows container base images](https://learn.microsoft.com/en-us/virtualization/windowscontainers/manage-containers/container-base-images)
