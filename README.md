# AMD ROCm Certified Associate Hands-On Reports

Hands-on Jupyter notebook reports for studying AMD GPU development with ROCm.

These labs cover the core tools and programming concepts used in ROCm workloads:
HIP programming, CUDA porting, ROCm libraries, PyTorch on AMD GPUs, performance
analysis, microbenchmarking, kernel tuning, and profiling.

## Lab reports

| Lab | Topics |
| --- | --- |
| [Lab 3 - ROCm Libraries and PyTorch](Lab_3_Libraries_PyTorch%EF%BC%88finished%EF%BC%89.ipynb) | rocBLAS, MIOpen, rocFFT, PyTorch training, and ROCm diagnostics |
| [Lab 4 - HIP Programming and CUDA Porting](Lab_4_HIP_Programming_Porting%20%EF%BC%88finished%EF%BC%89.ipynb) | Vector-add HIP kernel, CUDA-to-HIP porting with `hipify`, wavefront-aware reduction |
| [Lab 5-1 - Performance Optimization](Lab_5-1_Performance_Optimization%EF%BC%88finished%EF%BC%89.ipynb) | Workgroup sizes, occupancy, memory-bound kernels, and mixed precision |
| [Lab 5-2 - Architecture Microbenchmarks](Lab_5-2_Architecture_Microbenchmarks%EF%BC%88finished%EF%BC%89.ipynb) | Memory bandwidth, compute throughput, roofline analysis, and `rocprofv3` |
| [Lab 5-3 - Kernel Tuning](Lab_5-3_Kernel_Tuning%EF%BC%88finished%EF%BC%89.ipynb) | Matrix-multiply optimization, coalescing, shared-memory tiling, and HIP profiling |

## Prerequisites

The notebooks are designed for an environment with:

- An AMD GPU supported by the installed ROCm release
- ROCm and HIP development tools
- Python 3 and Jupyter
- PyTorch built for ROCm
- `hipify-perl`, `rocprofv3`, and other tools used by individual exercises

Exact setup and verification steps are included in the notebooks. Commands and
hardware results may vary by GPU model and ROCm version.

## Getting started

Clone the repository and open a notebook in Jupyter:

```bash
git clone https://github.com/pizzafeastbuddies/AMD-ROCm-Certified-Associate-Hands_ons-Reports.git
cd AMD-ROCm-Certified-Associate-Hands_ons-Reports
jupyter lab
```

Before running a lab, verify that the active environment can access the AMD GPU
and that the required ROCm, HIP, Python, and PyTorch components are available.

## Repository contents

- `Lab_*.ipynb` - Completed hands-on reports
- `LICENSE` - MIT license

## License

This project is licensed under the [MIT License](LICENSE).

## Author

William Leong ([@memostudycode](https://github.com/memostudycode))
