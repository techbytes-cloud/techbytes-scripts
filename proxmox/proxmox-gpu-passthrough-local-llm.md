# Proxmox GPU Passthrough for Local LLMs: Run Ollama on an NVIDIA GPU (Step by Step)

Commands and config from our guide: **[Proxmox GPU Passthrough for Local LLMs: Run Ollama on an NVIDIA GPU (Step by Step)](https://techbytes.cloud/proxmox-gpu-passthrough-local-llm/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=lbEtKVJFgrY)

## Step 2: Turn on the IOMMU

```text
proxmox-boot-tool status
```

```text
GRUB_CMDLINE_LINUX_DEFAULT="quiet iommu=pt"
```

## Step 3: Load the VFIO modules

```text
vfio
vfio_iommu_type1
vfio_pci
```

```text
update-initramfs -u -k all
reboot
```

```text
dmesg | grep -e DMAR -e IOMMU -e AMD-Vi
dmesg | grep remapping
lsmod | grep vfio
```

## Step 4: Check the IOMMU groups

```bash
pvesh get /nodes/<nodename>/hardware/pci --pci-class-blacklist ""
```

## Step 5: Give the GPU to vfio-pci

```text
lspci -nn | grep -i nvidia
```

```text
options vfio-pci ids=10de:xxxx,10de:yyyy disable_vga=1
```

```text
blacklist nouveau
blacklist nvidia*
```

```text
update-initramfs -u -k all
reboot
```

```text
lspci -nnk | grep -A3 -i nvidia
```

## Step 6: Create the VM

```bash
qm set <vmid> -hostpci0 01:00,pcie=on
```

## Step 7: NVIDIA driver and Ollama in the VM

```bash
sudo ubuntu-drivers install
sudo reboot
nvidia-smi
```

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

```text
ollama run llama3.1:8b --verbose
```

```text
ollama ps
```

---
Source: [https://techbytes.cloud/proxmox-gpu-passthrough-local-llm/](https://techbytes.cloud/proxmox-gpu-passthrough-local-llm/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
