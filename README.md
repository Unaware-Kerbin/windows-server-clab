# Windows Server for Containerlab

Place this folder within a vrnetlab checkout. Supply an English x64 Windows Server ISO with a Standard or Datacenter image. The ISO determines the Windows Server release. Evaluation media can omit a product key. Set `WIN_PRODUCT_KEY` if your setup media requires one.

## Configure the lab password

1. From the `windows-server-clab` folder, run `nano Makefile`. You can also open the file named `Makefile` in your usual text editor.
2. Find this line near the top of the file:

   ```makefile
   export WIN_ADMIN_PASSWORD ?=
   ```

3. Type your own password after the `=`. Leave it unquoted. Choose a strong password that meets Windows Server's complexity requirements. If it contains a dollar sign, type `$$` for that character. If it contains a hash, type `\#`.
4. In Nano, press **Ctrl+O**, then **Enter** to save, and **Ctrl+X** to exit. Keep this edited file on your own machine and leave it out of your commits.

Use `clab` and the password you chose to sign in over RDP. The setting applies when installing Windows on a new disk. An existing disk keeps its current password. If your shell already has an exported `WIN_ADMIN_PASSWORD`, that value takes precedence over the Makefile.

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
