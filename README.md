# wasabi
Hands-on OS in Rust

## Overview
- [\[作って学ぶ\] OSのしくみⅠ　メモリ管理、マルチタスク、ハードウェア制御」](https://gihyo.jp/book/2025/978-4-297-14859-1)で作成した資材

## Run

- Build
  ```sh
  cargo build --target x86_64-unknown-uefi
  ```

* Execute QEMU
  ```sh
  cp target/x86_64-unknown-uefi/debug/wasabi.efi mnt/EFI/BOOT/BOOTX64.EFI
  qemu-system-x86_64 -bios third_party/ovmf/RELEASEX64_OVMF.fd -drive format=raw,file=fat:rw:mnt
  ```