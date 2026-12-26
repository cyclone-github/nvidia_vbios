[![Readme Card](https://github-readme-stats-fast.vercel.app/api/pin/?username=cyclone-github&repo=nvidia_vbios&theme=gruvbox)](https://github.com/cyclone-github/nvidia_vbios/)

[![GitHub issues](https://img.shields.io/github/issues/cyclone-github/nvidia_vbios.svg)](https://github.com/cyclone-github/nvidia_vbios/issues)

# nvidia_vbios - Cyclone's NVIDIA GPU VBIOS Collection

A collection of NVIDIA GPU VBIOS firmware files, SHA1 checksums and instructions for flashing NVIDIA graphics cards using NVFlash.

### Available VBIOS Firmware:

#### NVIDIA GeForce RTX 4090:

| Manufacturer / Model | VBIOS Version | Download |
|---|---|---|
| MSI Gaming Trio | 95.02.18.00.52 | [7z](rtx_4090/msi_gaming_trio_4090_vbios_95.02.18.00.52.7z) |
| MSI Gaming X Trio | 95.02.18.80.70 | [ROM](rtx_4090/msi_gaming_x_trio_4090_vbios_95.02.18.80.70.rom) |
| MSI Suprim Liquid X | 95.02.18.00.CD | [7z](rtx_4090/msi_suprim_liquid_x_4090_vbios_95.02.18.00.cd.7z) |
| MSI Suprim Liquid X | 95.02.18.80.74 | [ROM](rtx_4090/msi_suprim_liquid_x_4090_vbios_95.02.18.80.74.rom) |

### SHA1 Checksums:

The following checksums are for the ROM files. Extract compressed 7z archives before verifying their checksums.

```
141ae00ad901cda1c9bf2c6d0e0576f5caedde69  msi_gaming_trio_4090_vbios_95.02.18.00.52.rom
12897c03bae71bdc5e3d0764470994eddb99bc11  msi_gaming_x_trio_4090_vbios_95.02.18.80.70.rom
0a5e68939925851e51c45b51b74f69ba508dae11  msi_suprim_liquid_x_4090_vbios_95.02.18.00.cd.rom
c57e3a57743828a2dff5e30131fa96db4f4eba2d  msi_suprim_liquid_x_4090_vbios_95.02.18.80.74.rom
```

Verify a VBIOS checksum on Linux:

```bash
sha1sum vbios.rom
```

Verify a VBIOS checksum on Windows:

```cmd
certutil -hashfile vbios.rom SHA1
```

### NVFlash Download:

Download NVIDIA NVFlash from TechPowerUp:

https://www.techpowerup.com/download/nvidia-nvflash/

### Flashing NVIDIA VBIOS on Linux:

Instructions written by cyclone and tested on Debian 11, 12 and 13.

- [NVFlash Linux How-To](nvflash_how_to_linux.txt)

Always back up your original VBIOS and verify firmware compatibility with your GPU before flashing.

### Additional NVIDIA RTX 4090 Firmware:

Additional NVIDIA RTX 4090 VBIOS firmware versions are available from the TechPowerUp VGA BIOS Collection:

https://www.techpowerup.com/vgabios/?architecture=NVIDIA&manufacturer=&model=RTX+4090&version=&interface=PCI-E&memType=GDDR6X&memSize=24576&since=

### References:

- NVIDIA: https://www.nvidia.com/
- MSI: https://www.msi.com/
- TechPowerUp VGA BIOS Collection: https://www.techpowerup.com/vgabios/
- NVIDIA NVFlash: https://www.techpowerup.com/download/nvidia-nvflash/

If you found this repository to be helpful, please consider giving it a star!
