# Aigis Kernel CI

`kernel-ci` hosts the GitHub Actions workflows and patches used to build Aigis Kernel for the Samsung Galaxy A32. The kernel source lives on separate branches in this repository.

## Pinned submodules

- [BakaSU](https://github.com/Baka-SU/BakaSU)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [NoMount](https://github.com/maxsteeel/nomount)
- [SUSFS](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd)

## Build your own kernel

1. Click **Fork** and uncheck **Copy the default branch only** so your fork includes both kernel source branches.
2. Open **Actions** in your fork and enable workflows if prompted. Make sure `kernel-ci` is your default branch.
3. Open **Build Kernel** → **Run workflow** and select `kernel-ci`.
4. Choose BakaSU, KernelSU-Next, or no KernelSU, then choose whether to enable SUSFS and which BPF backport to use (`5.10` or `5.15`). Choosing no KernelSU disables SUSFS and uses BPF `5.15`.
5. When the build finishes, download the artifact from the run's **Artifacts** section and extract the flashable ZIP.

To update a dependency, run **Update Submodule**. It tests the new revision before updating the pin.
