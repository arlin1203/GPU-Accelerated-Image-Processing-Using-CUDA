# GPU-Accelerated-Image-Processing-Using-CUDA
# GPU Specialization Capstone Project

## GPU-Accelerated Image Processing Using CUDA

### Overview

This project demonstrates the use of NVIDIA CUDA for accelerating image processing operations through GPU parallel computing. It explores how image-processing tasks can be divided into smaller operations and executed simultaneously across multiple GPU threads.

The project aims to understand GPU architecture, CUDA programming, memory management, parallel execution, and performance optimization through practical image-processing applications.

### Objectives

- Understand GPU-based parallel computing using CUDA.
- Implement image-processing operations using CUDA C++.
- Explore CUDA kernels, threads, blocks, and grids.
- Understand GPU memory allocation and data transfers.
- Compare CPU and GPU execution performance.
- Analyze the benefits of parallel processing.

### Technologies Used

- C++
- NVIDIA CUDA Toolkit
- OpenCV
- GPU Parallel Computing
- Visual Studio Code / Linux Terminal

### Project Structure

```text
gpu-specialization-capstone/
│
├── README.md
├── INSTALL
├── Makefile
├── run.sh
│
├── src/
│   ├── main.cpp
│   ├── image_processing.cu
│   └── kernels.cu
│
├── dataset/
│   ├── input/
│   └── output/
│
├── results/
│   └── performance.csv
│
└── screenshots/
```

### Implementation

The project focuses on GPU-accelerated image processing through CUDA.

The planned processing workflow includes:

1. Load an input image.
2. Transfer image data from CPU memory to GPU memory.
3. Execute image-processing operations using CUDA kernels.
4. Perform parallel pixel processing using CUDA threads.
5. Transfer the processed image back to CPU memory.
6. Save the output image.
7. Measure and analyze execution performance.

### CUDA Concepts

The project explores:

- CUDA kernel execution
- Thread and block organization
- Grid configuration
- GPU memory allocation
- Host-to-device and device-to-host transfers
- Parallel image processing
- Performance measurement

### Build and Execution

Make sure the NVIDIA CUDA Toolkit and required OpenCV development libraries are installed.

Build the project:

```bash
make
```

Run the application:

```bash
./run.sh
```

*Update these commands if your actual project uses a different build or execution method.*

### Expected Results

The project is intended to demonstrate:

- Successful GPU-based image processing.
- Parallel execution of image-processing operations.
- Processed output images.
- Performance comparison between CPU and GPU implementations.

Add actual execution screenshots and measured performance results after testing.

### Learning Outcomes

Through this project, I aim to strengthen my practical understanding of:

- GPU architecture and parallel programming.
- CUDA C++ development.
- GPU memory management.
- CUDA kernel optimization.
- Image-processing applications.
- Performance analysis and benchmarking.

### Conclusion

This capstone project provides practical experience in GPU programming and parallel computing using NVIDIA CUDA. It demonstrates how GPU acceleration can be applied to image-processing tasks while improving understanding of CUDA programming concepts and performance optimization.

### Author

**Arlin Rej R**  
B.E. Computer Science and Engineering  
Saveetha Engineering College
