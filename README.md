# CryptoDriver — Linux Kernel Cryptographic Character Driver

**CryptoDriver** is a Linux Loadable Kernel Module (LKM) written in C that registers four logical character devices (`/dev/CryptoDriver0` – `/dev/CryptoDriver3`) to perform basic cryptographic operations and filesystem inspection directly in kernel space.

---

## Features

| Device | Operation | Kernel API / Mechanism |
|---|---|---|
| `/dev/CryptoDriver0` | Generates a 1024-byte random XOR key (one-time) | `get_random_bytes()` |
| `/dev/CryptoDriver1` | Encrypts input data (up to 1024 bytes) using XOR | Character device `write`/`read` |
| `/dev/CryptoDriver2` | Decrypts the stored XOR buffer | Character device `read` |
| `/dev/CryptoDriver3` | Computes SHA-256 hash & logs root FS free space | Linux Kernel Crypto API (`crypto_shash`), `vfs_statfs()` |

---

## Requirements
- Linux kernel headers (`linux-headers-$(uname -r)`) and `build-essential`
- Tested on modern Linux kernels (`>= 6.4`, using the single-argument `class_create()` API)
- Recommended: Run inside an **isolated VM** (e.g., Ubuntu in VirtualBox/QEMU)

---

## Build & Installation

1. Compile and load the kernel module:
   ```bash
   make
   sudo insmod CryptoDriver.ko
   ```

2. Grant device permissions *(for isolated lab testing only)*:
   ```bash
   sudo chmod 666 /dev/CryptoDriver*
   ```

3. Verify registration and sysfs entries:
   ```bash
   cat /proc/devices | grep CryptoDriver
   tree /sys/devices/virtual/CryptoDriverClass/
   ls -l /dev/CryptoDriver*
   ```

---

## Usage Examples

```bash
# 1. Generate a random 1024-byte XOR key (read once)
cat /dev/CryptoDriver0 | xxd -p

# 2. Encrypt a message with the generated key
echo "hello kernel" > /dev/CryptoDriver1
cat /dev/CryptoDriver1 | xxd -p

# 3. Decrypt the stored message
cat /dev/CryptoDriver2

# 4. Compute SHA-256 hash and compare against user-space sha256sum
echo "test data" > /dev/CryptoDriver3
cat /dev/CryptoDriver3 | xxd -p
echo "test data" | sha256sum

# 5. Inspect kernel logs (including root filesystem free space reported by vfs_statfs)
sudo dmesg | tail -n 25
```

---

## Uninstallation

```bash
sudo rmmod CryptoDriver
make clean
```

---

## Academic Context & Known Limitations

Developed as a low-level systems project for the *Hardware Programming* course at the University of Jaén (UJA) — graded with Honors (*Matrícula de Honor*). This module was built for educational purposes to practice Linux character devices (`cdev`, `file_operations`), user/kernel memory transfers, and the Kernel Crypto API. It is **not** intended for production use; known security and robustness improvements include:
- **Buffer bounds validation:** `minor == 0` calls `copy_to_user(..., XOR_MAX_SIZE)` without validating whether the caller's `count` is smaller than `XOR_MAX_SIZE`.
- **Concurrency control:** Shared global buffers (`xor_buffer`, `xor_key`, `hash_result`) lack `mutex` locking against concurrent reads/writes.
- **Key logging & cipher strength:** Logging key bytes to `dmesg` is strictly for debugging, and static-key XOR is non-cryptographic (demonstration only).
- **Least privilege & rollback:** `chmod 666` should be replaced by `udev` rules in real environments, and `crypto_init()` should unwind previously registered devices on partial failure.

---

## Author & License
- **Author:** Manuel Garrido Fúnez — University of Jaén (UJA)
- **License:** Distributed under the **GPL v2.0** License. See `LICENSE` for details.
