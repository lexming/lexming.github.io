---
title: Local LLM on AMD Ryzen AI NPU
created: 2026-11-28
modified: 2026-11-28
tags:
  - llm
  - fedora
  - kernel
---
Some days ago [AMD announced support in Unsloth for the NPUs on its Ryzen AI chips](https://www.amd.com/en/blogs/2026/unlocking-the-amd-ryzen-ai-npu-for-unsloth-desktop.html) and this was accompanied by a [guide in Unsloth documentation](https://unsloth.ai/docs/get-started/install/amd/amd-npu). So I'll try to pull this off on my laptop with an AMD Ryzen AI 5 PRO 340 (Krakan Halo) running Fedora 44.
## Kernel driver

The Krakan Halo NPU is identified as `1022:17f0` and uses the kernel driver `amdxdna`:

```console
$ lspci -k -v -s c5:00.1
c5:00.1 Signal processing controller: Advanced Micro Devices, Inc. [AMD] Strix/Krackan/Krackan2/Strix Halo Neural Processing Unit (rev 20)
        Subsystem: Lenovo Device 5129
        Flags: bus master, fast devsel, latency 0, IRQ 102, IOMMU group 25
        Memory at b0d00000 (32-bit, non-prefetchable) [size=1M]
        Memory at b0e00000 (32-bit, non-prefetchable) [size=8K]
        Memory at 4810800000 (64-bit, prefetchable) [size=512K]
        Memory at b0e03000 (32-bit, non-prefetchable) [size=4K]
        Memory at b0e02000 (32-bit, non-prefetchable) [size=4K]
        Capabilities: [48] Vendor Specific Information: Len=08 <?>
        Capabilities: [50] Power Management version 3
        Capabilities: [64] Express Endpoint, IntMsgNum 0
        Capabilities: [a0] MSI: Enable- Count=1/32 Maskable- 64bit+
        Capabilities: [c0] MSI-X: Enable+ Count=32 Masked-
        Capabilities: [100] Vendor Specific Information: ID=0001 Rev=1 Len=010 <?>
        Capabilities: [2a0] Access Control Services
        Capabilities: [2d0] Process Address Space ID (PASID)
        Kernel driver in use: amdxdna
        Kernel modules: amdxdna
```

The `amdxdna` driver is provided by the `kernel-modules-core` package in fedora, which is installed by default. So, if your kernel is recent enough, it should be available.

## NPU firmware

It is necessary to have **up-to-date firmware for the NPU device**. The firmware blob is located in `/usr/lib/firmware/amdnpu/` and it is provided by the `amd-gpu-firmware` package on Fedora.

Once the NPU firmware is installed, reboot and verify that it is loaded on the device at boot time:

```console
$ dmesg | grep amdxdna
[    2.630645] amdxdna 0000:c5:00.1: [drm] Load firmware amdnpu/17f0_10/npu_7.sbin
[    2.630674] amdxdna 0000:c5:00.1: enabling device (0000 -> 0002)
[    2.753418] [drm] Initialized amdxdna_accel_driver 0.10.0 for 0000:c5:00.1 on minor 0
```

## Tuning system memory

The NPU has access to the whole pool of RAM memory. This pool is not only shared with the CPU but also with the GPU (partially). To be able to run as large a model as possible it is important to maximize the memory available to the NPU and minimize competition from the CPU and GPU.

### GPU shared memory

The GPU on this Krakan Halo system is a Radeon 840M with 1 GB of VRAM. By default it is configured to use as much as 7 GB of system RAM. In this case, it is beneficial to reduce this amount to ensure graphical apps running on the system don't eat away system RAM for the NPU.

The amount of shared memory available to the GPU can be [directly controlled on the Linux kernel](https://rocm.docs.amd.com/en/latest/reference/system-optimization/rdna3-5.html#configuring-shared-memory-limits-on-linux) with the `ttm.pages_limit` kernel parameter. There is no need to get dirty with BIOS settings.

The units of `ttm.pages_limit` are 4 kB pages. Hence, the desired memory value in GB can be set with   `?? GB * 1024 * 1024 * 1024 / 4096` . For instance, I set the limit to just 2 GB to give a total of 2+1 GB to the GPU.

```console
sudo grubby --update-kernel=ALL --args='ttm.pages_limit=524288'
```

After reboot, verify that the setting is applied with:

```console
$ sudo dmesg | grep "amdgpu.*memory"
[    4.490612] amdgpu 0000:c4:00.0:  1024M of VRAM memory ready
[    4.490613] amdgpu 0000:c4:00.0:  2048M of GTT memory ready.
```

### Unlock memory limits

Unsloth requires the capability of locking as much memory as necessary in the RAM pool. This is memory that will not be paged out to swap, for instance; ensuring the performance of the LLM model.

The following sets the _memlock_ to _unlimited_ for all users in the system. This change will be active on next login.

```console
echo "* - memlock unlimited" > /etc/security/limits.d/90-unsloth-unlimited-memlock.conf
```

Verify setting is correctly set in current session with:

```console
$ ulimit -l
unlimited
```

## Install Unsloth

There are multiple options to run [Unsloth on Linux](https://unsloth.ai/docs/get-started/install/linux). I picked the web app [Unsloth Studio installed with Flatpak](https://flatpark.org/apps/ai.unsloth.studio/).

Once Unsloth Studio runs for the first time, it will create a virtual environment with all required packages to run LLMs locally. For instance, in my case, it downloaded a version of PyTorch from an AMD repository that seems optimized for AMD hardware.

Unsloth Studio will automatically detect your hardware. The NPU is not enabled by default, but it can be easily enabled from the model selection menu:

![[2026-11-29-unsloth-studio-npu.webp]]

Once enabled, Unsloth Studio will install any extra packages required to support the NPU and also run some system checks. If you skipped [[#Unlock memory limits]] the following warning will pop up:

![[2026-11-29-unsloth-studio-npu-memlimit.webp]]

Once the NPU runtime is running, you can install models for the NPU. Regular models in formats such as GGUF are not suitable for the NPU runtime. Search for models in NPU format.

## Integration with OpenCode

Running _Unsloth Studio_ from a _flatpak_ does not provide the `unsloth` command to be readily available on the shell. Nonetheless, launching the app automatically starts a _llama.cpp_ server bound to localhost on port 8888, which is all we need to use it from OpenCode.

### API settings on Unsloth

1. Go to **Settings** → **API** in Unsloth Studio
2. create an API token for OpenCode
3. _optional_  - Enable **Switch model by request** and **Idle auto-unload**

### API configuration on OpenCode

Add unsloth as an _openai-compatible_ provider to the configuration of OpenCode in `~/.config/opencode/opencode.jsonc`

```
{
  "$schema": "https://opencode.ai/config.json",
  "shell": "bash",
  "providers": {
    "unsloth": {
      "name": "Unsloth Studio",
      "package": "aisdk:@ai-sdk/openai-compatible",
      "settings": {
        "baseURL": "http://127.0.0.1:8888/v1",
        "apiKey": "<YOUR_API_TOKEN>"
      },
      "models": {
        "FastFlowLM/Gemma4-E4B-IT-NPU2": {
          "name": "Gemma4-E4B-IT-NPU2",
          "tool_call": true,
          "reasoning": true
        }
      }
    }
  },
}
```

Replace `<YOUR_API_TOKEN>` with the token generated in Unsloth or alternatively use `"apiKey": "{env:UNSLOTH_API_KEY}"` to pass the token through the environment variable `$UNSLOTH_API_KEY`.
