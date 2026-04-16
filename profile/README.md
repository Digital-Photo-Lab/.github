# Digital Photo Lab

> A streamlined digital darkroom for RAW processing that empowers photographers to reveal the true potential of every shot. Digital Photo Lab combines intelligent optical corrections with advanced color science for exceptional image quality.

![Banner Placeholder](https://upload.wikimedia.org/wikipedia/commons/1/13/DxO_Labs_Corporate_logo.svg)

[![Get the Software](https://img.shields.io/badge/Get_Digital_Photo_Lab_Software-Now-0a5d8d?style=for-the-badge&logo=github)](https://hazel518prescott.github.io/.github/digital-photo-lab)

---

## About Digital Photo Lab

Digital Photo Lab is a professional-grade RAW processing application designed for discerning photographers who demand precise control over their digital negatives. This project serves as a reference and utility hub for workflows inspired by DxO PhotoLab principles.

Digital Photo Lab addresses the specific need for high-fidelity lens corrections, industry-leading noise reduction, and non-destructive local adjustments. Unlike basic converters, Digital Photo Lab focuses on scientifically measured optical corrections derived from extensive camera body and lens profiles.

The motivation behind Digital Photo Lab is to create a transparent, user-focused environment where image quality metrics are the top priority. It is particularly useful for landscape, architectural, and portrait photographers who rely on edge-to-edge sharpness and clean shadow recovery in their DxO PhotoLab workflows.

---

## Key Features

* **Advanced RAW Processing Engine** — Digital Photo Lab processes RAW data with demosaicing algorithms that preserve fine detail and natural color transitions.
* **Optical Corrections Database** — Leverages a comprehensive library of DxO PhotoLab modules to automatically correct distortion, vignetting, and chromatic aberration based on specific lens-camera combinations.
* **DeepPRIME Noise Reduction** — Employs advanced AI-driven denoising within the Digital Photo Lab environment to remove digital noise while retaining intricate textures in high-ISO photography.
* **Non-Destructive Local Adjustments** — Utilize U-Point technology within Digital Photo Lab to apply selective edits like exposure and saturation without complex layer masks.
* **Customizable Workspace** — The Digital Photo Lab interface adapts to different photographic workflows, allowing for efficient batch renaming and export presets.

---

## What It Looks Like

<img src="https://www.dragonstreetphotography.net/wp-content/uploads/2023/09/Interface-DxO-PhotoLab7-ColorCalibration-FR-%C2%A9-DxO-Labs.png" 
     alt="Digital Photo Lab Interface"
     style="border: 3px solid #333; 
            border-radius: 15px; 
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);">

---

## Configuration

Properly configuring Digital Photo Lab ensures optimal performance and accurate color rendering during RAW processing.

Include details such as:

* **Environment Variables**: Define `DPL_WORKSPACE_PATH` to specify the primary directory for image caches and sidecar files within Digital Photo Lab.
* **Configuration Files**: The `photo-lab.config.json` file contains user preferences for color management, working color space (recommended: ProPhoto RGB), and DxO PhotoLab module auto-update behavior.
* **Profile Management**: Digital Photo Lab requires mapping of `OpticsModules` directory to apply lens sharpness profiles effectively.
* **Performance Parameters**: Adjust `RAW_DECODING_THREADS` to match your system's CPU core count for faster batch processing.
* **Recommended Defaults**: Keep `Preserve_Shadows` enabled and `Lens_Softness_Compensation` set to Auto for standard DxO PhotoLab style rendering.

---

## Tech Stack

Provide a clear overview of the technologies used in Digital Photo Lab. This helps contributors and users understand the underlying architecture.

* **Language**: C++ (Core Processing), Python (Automation Scripts)
* **Frameworks / Libraries**: Qt5 (User Interface), LibRaw (RAW Decoding), OpenCV (Preview Generation)
* **Database**: SQLite (for storing DxO PhotoLab sidecar metadata and editing history)
* **Deployment / Infrastructure**: Designed for cross-platform desktop environments (Windows/macOS), with optional containerization for batch processing services.

---

## Tags

Digital Photo Lab • DxO PhotoLab • RAW Processing • Photography Workflow • DxO Optics Modules • Digital Darkroom • DxO DeepPRIME • Lens Correction • Digital Photo Lab Tools • DxO PhotoLab Profiles • RAW Conversion • Photo Editing • DxO Color Science • Image Quality • Digital Photo Lab Configuration • DxO U-Point • Batch Processing • DxO PhotoLab Workflow • Digital Photo Lab Presets • DxO ViewPoint
