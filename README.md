# ComfyUI-Flowty-TripoSR

### Low-VRAM 512³ Optimization & UI Improvements
December 20, 2026. *(Ported and debugged with assistance from Gemini)*

* **512³ Resolution on 6 GB GPUs (~2 GB VRAM):** Fixed an out-of-memory bottleneck in mesh extraction (tsr/system.py) by keeping grid coordinates and density accumulation on the CPU while chunking both density and vertex-color GPU queries. Peak VRAM stays around 2 GB, allowing clean 512-resolution meshes in ~30 seconds on a GTX 1060 6 GB.
* **Simplified chunk_size (×1024) & Live Updates:** Updated TripoSR Model Loader (__init__.py) so chunk_size is entered in multiples of 1024 (default: 32 = 32768, max: 64 = 65536) and updates immediately between runs without restarting ComfyUI.
* **Hardware Tip (32 vs. 64):** 32 (32K) delivers practically the same ~30-second speed as 64 (64K) while avoiding harmless GPU coil whine (a faint electrical hiss under sustained load) on older cards.

**Note.** This fork is mainly useful for older GPUs like my GTX 1060, as newer cards can run much better 3D models. I originally revived this node for personal use — with Gemini's help, it only took a couple of days — and decided to share it once it was working well. It is much faster and uses far less VRAM than the original. The most noticeable limitation is TripoSR's internal 64×64 grid (triplane), which stores the model's surface and color data: no matter how high you push the mesh resolution, the vertex colors (textures) are still blurry because they are sampled from that tiny 64×64 grid. Since that is a hard limit of the model itself rather than the ComfyUI node, it isn't something I can fix.

---
### Updated for ComfyUI 0.37.1+ & Python 3.12+ 
December 19, 2026. *(Ported and debugged with assistance from Gemini)*

**Credits & Thanks.**

Huge thanks to Nadav Cohen (flowtyone) for creating the original ComfyUI-Flowty-TripoSR node, and to Stability AI & Tripo AI for open-sourcing TripoSR. None of this would have been possible without their foundational work!

**Why revive TripoSR?**

Newer 3D reconstruction models require large amounts of VRAM, rely on modern GPU instructions or C++ compilation, and take minutes to generate a single mesh. TripoSR remains a fast, lightweight alternative that runs in ~15–20 seconds using under 3 GB of VRAM—making it ideal for older or entry-level cards (such as a GTX 1060 6GB). Keep in mind that due to its lower internal resolution and vertex-color output, it works best for stylized/toon characters, simple objects, and quick 3D blockouts rather than complex, photorealistic subjects.

**What changed in this fork.**
* **Clean Python 3.12+ installation:** Removed strict outdated version pins in `requirements.txt` so it installs cleanly without downgrading ComfyUI packages or building Rust/C++ wheels.
* **Modern `transformers` support:** Added checkpoint key remapping in `tsr/system.py` so `triposr.ckpt` loads without `state_dict` key mismatch errors.
* **Native ComfyUI 3D nodes:** Removed the broken legacy `TripoSR Viewer` web widget and updated **TripoSR Sampler** to output `model_3d` (`FILE_3D_OBJ`) directly.

**Updated Workflow.**
1. **TripoSR Model Loader** (`chunk_size`: `4096` or `2048` for 6GB GPUs) ➔ **TripoSR Sampler**
2. *(Recommended)* **Load Image** ➔ **Remove Background (BiRefNet)** ➔ connect both `IMAGE` (`reference_image`) and `MASK` (`reference_mask`) into **TripoSR Sampler**
3. **TripoSR Sampler** (`model_3d`) ➔ **Preview 3D (Advanced)** (`model_3d`) and/or **Save 3D Model** (`mesh`)

<img width="717" height="814" alt="image" src="https://github.com/user-attachments/assets/e171781c-3baf-47a7-8ebb-9304db3a2b3a" />

---
### Original Documentation (Legacy Setup)

This is a custom node that lets you use TripoSR right from ComfyUI.

[TripoSR](https://github.com/VAST-AI-Research/TripoSR) is a state-of-the-art open-source model for fast feedforward 3D reconstruction from a single image, collaboratively developed by Tripo AI and Stability AI. (TL;DR it creates a 3d model from an image.)

![example](workflow-sample.png)

I've created this node for experimentation, feel free to submit PRs for performance improvements etc.

### Installation:
* Install ComfyUI
* Clone this repo into ```custom_nodes```:
  ```shell
  $ cd ComfyUI/custom_nodes
  $ git clone https://github.com/flowtyone/ComfyUI-Flowty-TripoSR.git
  ```
* Install dependencies:
  ```shell
  $ cd ComfyUI-Flowty-TripoSR
  $ pip install -r requirements.txt
  ```
* [Download TripoSR](https://huggingface.co/stabilityai/TripoSR/blob/main/model.ckpt) and place it in ```ComfyUI/models/checkpoints```
* Start ComfyUI (or restart)

Special thanks to MrForExample for creating [ComfyUI-3D-Pack](https://github.com/MrForExample/ComfyUI-3D-Pack). Code from that node pack was used to display 3d models in comfyui.

This is a community project from [flowt.ai](https://flowt.ai). If you like it, check us out!

<picture>
 <source media="(prefers-color-scheme: dark)" srcset="logo-dark.svg" height="50">
 <source media="(prefers-color-scheme: light)" srcset="logo.svg" height="50">
 <img alt="flowt.ai logo" src="flowt.png" height="50">
</picture>
