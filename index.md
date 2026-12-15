# Jia-Wei Wang

## Software Engineer | Edge AI, 3D Computer Vision & Heterogeneous Computing

- **Location:** Nürnberg, Bavaria, Germany
- **Email:** [atm7602001@gmail.com](mailto:atm7602001@gmail.com)
- **GitHub:** [github.com/Jia-Wei-Wang](https://github.com/Jia-Wei-Wang)
- **LinkedIn:** [linkedin.com/in/atm7602001](https://www.linkedin.com/in/atm7602001)

---

## Summary

Software Engineer with 5+ years of hands-on experience in real-time 3D reconstruction, GPU parallel computing, and edge AI deployment across embedded GPUs (NVIDIA Jetson Orin NX) and resource-constrained RISC-V / RTOS platforms. Proven track record in architecting low-latency C++/CUDA inference and visualization pipelines for industrial robotics and autonomous perception.

---

## Demo Video from DC Vision Systems

<div class="demo-video-box">
  <video controls muted playsinline preload="metadata">
    <source src="https://dc-vision.de/wp-content/uploads/2026/05/WS_OutdoorBirdviewShort.mp4" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <div class="demo-caption">Live Demo: Real-time Outdoor Bird's-Eye View & 3D Reconstruction</div>
</div>

---

## Experience

### [DC Vision Systems GmbH](https://dc-vision.de/) — *Software Engineer (Full-time)*
**May 2023 – Present** | *Nürnberg, Bayern, Germany*

#### 3D Reconstruction & Heterogeneous Computing
- Adapted **CUDA Voxel Block Hashing** based on the *VoxelHashing* design, storing VRAM addresses to pre-allocated voxel blocks inside hash entries with collision handling to achieve **30–40x faster** end-to-end 3D reconstruction compared to CPU baselines.
- Combined **OpenMP** CPU pre-processing with asynchronous **CUDA Streams** for low-latency processing of buffered out-of-frustum voxel grids.

#### Model Training, Quantization & Edge Inference
- Trained and fine-tuned stereo depth estimation networks using both **PyTorch Python API** and **LibTorch C++ API**.
- Architected a hybrid **ONNX Runtime C++** and **TensorRT C++** inference stack utilizing FP16 baselines and INT8 optimization on **NVIDIA Jetson Orin NX** with synchronized embedded cameras for real-time CNN and Transformer Visual SLAM in low-texture industrial environments.
- Deployed 3D object registration pipelines combining promptable segmentation and stereo-matching disparity networks on **NVIDIA Jetson Orin NX**.
- Partitioned a monocular 3D bounding-box detector into ONNX sub-graphs with asynchronous host/device scheduling to maximize inference throughput.

#### Pre-Silicon Edge AI System Verification (RISC-V / FreeRTOS) — [DI-OWAS Project](https://github.com/DI-OWAS)
- Architected an end-to-end pre-silicon verification platform on **QEMU RISC-V32** and **FreeRTOS** for the public [DI-OWAS project](https://github.com/DI-OWAS), executing **YOLOv4-tiny** and **DeepSORT ReID** over a TCP/IP mock camera stream for a custom CNN accelerator.
- Implemented a Darknet parser, ROM-mapped model weights/topology, global frame buffering, and MMIO/ISR synchronization mechanisms to establish a deterministic golden model for SoC tapeout and bringup.

#### Real-Time Visualization & Video Streaming
- Designed an asynchronous, thread-safe **OpenGL** and **ImGui** 3D diagnostics pipeline featuring smart-pointer zero-copy memory management.
- Decoupled CUDA-core 3D reconstruction and voxel rendering from **NVENC GStreamer** video streaming via double-buffered PBOs, achieving **10 FPS on Jetson Orin** during live demonstrations at **2026 Vision Stuttgart** ([Product Flyer](https://drive.google.com/file/d/1i9vNb1TKSxrrtyvPSwuBfiGuAID9kh6D/view?usp=drive_link)) and utilizing asynchronous GPU-to-Host DMA on desktop Ampere GPUs.

---

### [DC Vision Systems GmbH](https://dc-vision.de/) — *Software Engineer Intern*
**Aug 2021 – May 2023** | *Nürnberg, Bayern, Germany*

- **Master's Thesis:** *Volumetric 3D Reconstruction using Depth Maps generated from Image Sequences*.
- Developed a closed-loop autonomous driving simulation pipeline by integrating **CARLA** with **ROS2**, enabling automated synthetic data generation for SLAM and perception model training.

---

## Technical Skills

- **Languages:** C/C++17/20, CUDA/OpenCL, OpenGL, Python
- **Frameworks & Libraries:** OpenCV, PyTorch C++ API / TorchScript, TensorRT, ONNX Runtime, ROS2, FreeRTOS, GStreamer
- **Developer Tools & Systems:** Linux/Ubuntu, CMake, Docker, GitLab CI/CD, QEMU (ARM/RISC-V)

---

## Education & Publications

### Friedrich-Alexander-Universität Erlangen-Nürnberg (FAU)
**Master of Science in Medical Engineering** | *Oct 2018 – May 2023* | *Erlangen, Germany*
- **Publication (3rd Author):** *Odin's Eye – A Close Look at Gamification of Labelling of Ophthalmic Diseases*, **GMDS & CEN-IBS 2020** — Integrated Unity GUI for gamified ophthalmic image annotation across Android and WebGL ([FAU CRIS Record](https://cris.fau.de/publications/247508587)).

### Christian-Albrechts-Universität zu Kiel (CAU)
**Master of Science in Digital Communications** | *Oct 2012 – Feb 2015* | *Kiel, Germany*

### National Chiao-Tung University (NCTU)
**Bachelor of Science in Electronics Engineering** | *Oct 2004 – May 2008* | *Hsin-Chu, Taiwan*