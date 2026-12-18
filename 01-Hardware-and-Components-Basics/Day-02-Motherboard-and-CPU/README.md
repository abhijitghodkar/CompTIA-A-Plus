# Day 2: Motherboard and CPU

## Tasks (save outputs in `../pc_hardware_passport/`)

1. **`day2_board_card.txt`** — Motherboard maker & model, form factor, chipset name, BIOS/UEFI version & date (cross-checked with maker's public support page).
2. **`cpu_socket_check.csv`** — 3 rows (your CPU, another CPU with the same socket from the same maker, and one with a different socket) with columns: `cpu_model`, `socket`, `cores`, `threads`, `base_clock`, `fits_your_board` (`yes`/`no`).
3. **`slot_usage_map.txt`** — Mark every RAM slot, M.2 slot, SATA port, and PCIe slot as used/free with command output or manual reference.
4. **`chipset_devices.txt`** — At least 5 devices handled by your chipset (e.g., USB controller, SATA/NVMe controller, LAN, audio, SMBus) with the bus each serves.
