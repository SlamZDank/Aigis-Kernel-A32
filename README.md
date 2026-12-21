# Aigis Kernel CI

`kernel-ci` hosts the GitHub Actions workflows and patches used to build Aigis Kernel for the Samsung Galaxy A32. The kernel source lives on separate branches in this repository.

## Pinned submodules

- [BakaSU](https://github.com/Baka-SU/BakaSU)
- [KernelSU-Next](https://github.com/KernelSU-Next/KernelSU-Next)
- [NoMount](https://github.com/maxsteeel/nomount)
- [SUSFS](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd)

## Build your own kernel

1. Create a copy that includes **all branches**. The build needs `kernel-ci` and both kernel source branches.
   - **Use this template** → **Create a new repository**: check **Include all branches**.
   - **Fork**: uncheck **Copy the default branch only**.
2. Open **Actions** in your new repository and enable workflows if prompted. Make sure `kernel-ci` is your default branch.
3. Open **Build Kernel** → **Run workflow** and select `kernel-ci`.
4. Choose BakaSU, KernelSU-Next, or no KernelSU, then pick a BPF backport (`5.10` or `5.15`). SUSFS is optional and requires BakaSU or KernelSU-Next. Use **Include NoMount** to enable or disable NoMount independently.
5. When the build finishes, download the flashable `.zip` directly from the run's **Artifacts** section. The `.zip.sha256` file is an optional checksum.

To build every KernelSU / BPF / SUSFS combination at once with NoMount, VPNHide and fgetpriority enabled, run **Build All Variants**. Check the release box and enter the changes (separate entries with `|`) to publish the ZIPs as a GitHub release once every build succeeds.

To update a dependency, run **Update Submodule**. It tests the new revision before updating the pin.
