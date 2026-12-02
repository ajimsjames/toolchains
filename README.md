# Android Kernel Toolchains

Prebuilt toolchains for building Android kernels (tested with `kernel_msm-4.19` for Cat S22 Flip / `S22FLIP`).

## Contents

| Directory | Description |
| :--- | :--- |
| `clang-r547379/` | AOSP Clang 20 (`clang-r547379`) + LLVM binutils (`ld.lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-objdump`, `llvm-strip`) |
| `aarch64-linux-android-4.9/` | AOSP GCC 4.9 64-bit (`aarch64-linux-android-`) from `android-12.1.0_r27` |
| `arm-linux-androideabi-4.9/` | AOSP GCC 4.9 32-bit (`arm-linux-androideabi-`) from `android-12.1.0_r27` |
| `libufdt/` | AOSP `libufdt` (includes `utils/src/mkdtboimg.py` for packing `dtbo.img`) |

## Usage

### 1. Clone (with Git LFS)

```bash
git lfs install
git clone https://github.com/ajimsjames/toolchains.git
```

### 2. Export PATH & Build Arguments

```bash
export CLANG_DIR=/path/to/toolchains/clang-r547379
export GCC64_DIR=/path/to/toolchains/aarch64-linux-android-4.9
export GCC32_DIR=/path/to/toolchains/arm-linux-androideabi-4.9
export PATH=$CLANG_DIR/bin:$GCC64_DIR/bin:$GCC32_DIR/bin:$PATH
```

Example `make` flags:

```bash
make -j$(nproc) \
    ARCH=arm64 \
    CC=clang \
    CLANG_TRIPLE=aarch64-linux-gnu- \
    CROSS_COMPILE=aarch64-linux-android- \
    CROSS_COMPILE_ARM32=arm-linux-androideabi- \
    LD=ld.lld \
    AR=llvm-ar \
    NM=llvm-nm \
    OBJCOPY=llvm-objcopy \
    OBJDUMP=llvm-objdump \
    STRIP=llvm-strip
```

### 3. Pack DTBO Image

```bash
python3 /path/to/toolchains/libufdt/utils/src/mkdtboimg.py create dtbo.img arch/arm64/boot/dts/vendor/qcom/qm215-cats22-overlay.dtbo
```
