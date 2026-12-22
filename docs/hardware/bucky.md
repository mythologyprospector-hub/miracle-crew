# Bucky

**Last observed:** 2026-12-22  
**Operating system:** Debian GNU/Linux 13.8  
**Node.js:** v24.16.0 via nvm  
**npm:** available  
**RAM:** 15 GiB total; approximately 11 GiB available during inspection  
**Swap:** 15 GiB total; approximately 2.2 GiB used during inspection  
**Root filesystem:** 901 GiB total, 451 GiB available during inspection

## Graphics and acceleration caution

The machine has previously been identified as an Acer Predator laptop with Intel integrated graphics and an NVIDIA GeForce RTX 4060 Laptop GPU. Earlier troubleshooting found NVIDIA driver/device issues. Do not assume CUDA or GPU acceleration is working merely because the hardware or driver package is installed.

Check current state when relevant; prior diagnostics are historical evidence, not a live guarantee.

## Project checkout convention

Project repositories are generally kept under `~/projects/<repository>`. Always verify the checkout exists before entering it. Some GitHub repositories may not yet be cloned locally.

## Resource policy

Prefer existing local models and software. Check available RAM, swap, disk, and active model allocation before loading large models or increasing context. Do not infer safe context capacity from model metadata alone.
