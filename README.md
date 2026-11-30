# Comparative Performance Analysis of Sequential C, Auto-Vectorized C, and AVX2 Assembly implementation of Sobel Edge Detection Across Different Image Resolutions

**Group 1’s Members:**
- Catapang, Nathan James
- Garzon, Harris Martin
- Ruiz, Joseph Benjamin
- Tamayo, Chelsea Nichole

Video link: https://drive.google.com/drive/folders/1mfhHtx5UtS8-gigl6woks9RYltI3uR_T?usp=sharing

## Project Milestone #3

### I. Updated Code Files

#### A. Newly Added Files

| File Name | Description |
|---|---|
| `verify_outputs.c` | Automates correctness verification through 24 image test cases, 144 pixel-by-pixel comparisons, and five intermediate AVX2 verification tests. |
| `benchmark_all.c` | Automates performance benchmarking across eight image resolutions and three Sobel implementations. Calculates execution time, throughput, speedup, time reduction, and other statistical measurements. |
| `timing.h` | Provides a shared high-resolution timing mechanism to ensure consistent execution time measurements across all three implementations. |
| `hardware_info.c` | Collects system information, including processor specifications, AVX2 support, RAM, operating system, compiler version, and assembler version. |
| `convert_outputs_to_jpg.c` | Converts generated PGM output images into grayscale JPG images for easier viewing, comparison, and documentation. |
| `stb_image_write.h` | Provides image-writing functions required by the PGM-to-JPG conversion utility. |
| `build.bat` | Automates the compilation and assembly of all project components, verifies compiler vectorization, and enables packed AVX2 magnitude processing. |
| `run_all.bat` | Automates the complete workflow, including compilation, correctness verification, performance benchmarking, and output image conversion. |

#### B. Newly Added Supporting Files

| File Name | Description |
|---|---|
| `convert_outputs_to_jpg.c` | Converts generated PGM output images into JPG format for easier visualization and comparison. |
| `stb_image.h` | Provides image-loading and grayscale conversion functions required by the input image converter. |

### II. Design Methodology

#### A. System Overview
<p align="justify">
The project focuses on comparing the performance of three implementations of the Sobel Edge Detection algorithm: Sequential C, Auto-Vectorized C, and AVX2 Assembly. The system uses grayscale PGM images with different resolutions to see how each implementation performs when processing images of different sizes. The same input images are used for all three implementations to make sure that the comparison is fair and that they produce the same results.
</p>
<p align="justify">
The process starts by preparing the input images which are then processed by each implementation to detect edges. The Sequential C implementation processes pixels one at a time and serves as the baseline for comparison. Meanwhile, the Auto-Vectorized C and AVX2 Assembly implementations use SIMD instructions to process multiple pixel values at the same time. After processing, each implementation produces an edge-detected image. The output images are compared pixel by pixel to check if they match while their execution times and speedups are measured to compare their performance across different image resolutions.
</p>

#### B. Sobel Edge Detection Algorithm
<p align="justify">
The Sobel Edge Detection algorithm is used to detect edges in an image by finding changes in pixel intensity between neighboring pixels. It uses two 3x3 kernels to calculate the horizontal gradient G<sub>x</sub> and vertical gradient G<sub>y</sub>. The horizontal gradient detects changes from left to right while the vertical gradient detects changes from top to bottom. These calculations help identify the edges and show where the pixel intensity changes the most.
</p>
<p align="justify">
After calculating the two gradients, the algorithm combines them using the gradient magnitude formula, G = √G<sup>2</sup><sub>x</sub>+G<sup>2</sup><sub>y</sub>, to determine the strength of each edge. Higher values indicate stronger edges while lower values indicate weaker edges or areas with little change in pixel intensity. The resulting values are rounded and limited to the range of 0 to 255 to match the valid grayscale pixel values. Since the algorithm needs a complete 3x3 group of neighboring pixels, the outermost row and column are assigned a value of zero. All three implementations follow the same algorithm to generate their edge-detected images. This allows their outputs to be compared fairly.
</p>

#### C. Implementation of the Three Approaches
<p align="justify">
The Sequential C implementation serves as the baseline for comparing the performance of the three approaches. It processes the image pixels one at a time and calculates the horizontal and vertical gradients using the Sobel algorithm. Compiler auto-vectorization is disabled so that the code processes the pixels sequentially. Its execution time is used as the basis for calculating the speedups of the other two implementations.
</p>
<p align="justify">
The Auto-Vectorized C implementation uses C code with compiler optimizations that allow GCC to generate SIMD instructions automatically. These instructions allow the processor to handle multiple pixel values at the same time instead of processing them one by one. This helps reduce the time needed to process the image. Compiler reports are also used to check if GCC has successfully vectorized parts of the code.
</p>
<p align="justify">
The AVX2 Assembly implementation uses x86-64 assembly language and AVX2 instructions to process multiple pixel values at the same time. It uses 256-bit YMM registers to handle groups of data in a single operation. Unlike the Auto-Vectorized C implementation where GCC generates the SIMD instructions, the AVX2 implementation uses instructions written directly in assembly language. This gives more control over how the pixel data is processed and aims to improve the speed of the Sobel algorithm.
</p>
<p align="justify">
All three implementations use the same Sobel algorithm and input images, but they differ in how they process the pixel data. This allows the project to compare their execution times and determine how each approach performs across different image resolutions.
</p>

#### D. Input, Process, and Output
A. Input
<p align="justify">
The system uses grayscale PGM images with different resolutions as input. Each pixel has a value ranging from 0 to 255 where 0 represents black and 255 represents white. Using grayscale images makes the process simpler because each pixel only needs one intensity value instead of separate red, green, and blue values.
</p>

B. Process
<p align="justify">
The input images are processed using the three implementations: Sequential C, Auto-Vectorized C, and AVX2 Assembly. Each implementation applies the Sobel algorithm to detect edges by calculating the horizontal and vertical gradients of the pixels. The Sequential C implementation processes pixels one at a time while the Auto-Vectorized C and AVX2 Assembly implementations use SIMD instructions to process multiple data values at the same time. All three implementations use the same input images and Sobel algorithm to make sure their results can be compared fairly.
</p>

C. Output
<p align="justify">
Each implementation produces an edge-detected PGM image that shows the edges found in the input image. The output images are compared pixel by pixel to check if all three implementations produce the same results. The system also records their execution times and calculates the speedups of the Auto-Vectorized C and AVX2 Assembly implementations compared to the Sequential C implementation. These results are used to compare the performance of the three implementations across different image resolutions.
</p>

### III. Testing Methodology

#### A. Correctness Verification
<p align="justify">
An automated correctness verification program, under the filename verify_outputs.c, was implemented to ensure that the optimization implementations produce the same output as the sequential implementation and an independent reference implementation. Each implementation is executed in correctness-only mode to avoid unnecessary performance measurements during verification. Additionally, the program also validates the dimensions of the generated images before performing pixel-by-pixel comparsions.
</p>

| No. | Test Case | Resolution | Purpose |
|---:|---|---|---|
| 1 | Black | 32 × 32 | Verify zero-intensity processing |
| 2 | White | 32 × 32 | Verify maximum-intensity processing |
| 3 | Uniform | 32 × 32 | Verify constant-intensity processing |
| 4 | Vertical | 35 × 32 | Validate horizontal gradient calculation |
| 5 | Horizontal | 35 × 32 | Validate vertical gradient calculation |
| 6 | Checkerboard | 32 × 32 | Evaluate alternating pixel intensities |
| 7 | Gradient | 32 × 32 | Evaluate gradual intensity changes |
| 8 | Random | 32 × 32 | Test varying pixel intensity combinations |
| 9 | Diagonal Pattern | 32 × 32 | Evaluate combined gradient calculations |
| 10 | Diagonal Edges | 32 × 32 | Verify diagonal edge detection |
| 11 | Low-Contrast Random | 32 × 32 | Validate magnitude calculation and rounding |
| 12 | Small 1×1 | 1 × 1 | Verify single-pixel border handling |
| 13 | Small 2×2 | 2 × 2 | Verify images without interior pixels |
| 14 | Small 3×3 | 3 × 3 | Verify the minimum valid Sobel neighborhood |
| 15 | Width 15 | 15 × 3 | Verify scalar-only processing |
| 16 | Width 16 | 16 × 3 | Verify scalar-only processing |
| 17 | Width 17 | 17 × 3 | Test below the first SIMD boundary |
| 18 | Width 18 | 18 × 3 | Verify one complete 16-pixel SIMD block |
| 19 | Width 19 | 19 × 3 | Verify one SIMD block with scalar cleanup |
| 20 | Width 31 | 31 × 3 | Verify SIMD processing with remaining pixels |
| 21 | Width 32 | 32 × 3 | Verify SIMD processing and scalar cleanup |
| 22 | Width 33 | 33 × 3 | Test below the second SIMD boundary |
| 23 | Width 34 | 34 × 3 | Verify two complete 16-pixel SIMD blocks |
| 24 | Width 35 | 35 × 3 | Verify two SIMD blocks with scalar cleanup |
| | **Total** | **24 test cases** | 

<p align="justify">
The SIMD boundary tests use image widths of 15, 16, 17, 18, 19, 31, 32, 33, 34, and 35 pixels to evaluate processing near vector block boundaries. Each test image, six comparisons were performed.
  - Sequential C vs Reference
  - Auto-Vectorized C vs. Reference
  - AVX2 Assembly vs. Reference
  - Sequential C vs. Auto-Vectorized C
  - Sequential C vs. AVX2 Assembly
  - Auto-Vectorized C vs. AVX2 Assembly
</p>

#### Correctness Test Results
| Implementation Comparison | Passed | Failed | Mismatches | MAE | Max Difference |
|---|---:|---:|---:|---:|---:|
| Sequential C vs. Reference | 24/24 | 0 | 0 | 0.000000 | 0 |
| Auto-Vectorized C vs. Reference | 24/24 | 0 | 0 | 0.000000 | 0 |
| AVX2 Assembly vs. Reference | 24/24 | 0 | 0 | 0.000000 | 0 |
| Sequential C vs. Auto-Vectorized C | 24/24 | 0 | 0 | 0.000000 | 0 |
| Sequential C vs. AVX2 Assembly | 24/24 | 0 | 0 | 0.000000 | 0 |
| Auto-Vectorized C vs. AVX2 Assembly | 24/24 | 0 | 0 | 0.000000 | 0 |
| **Total** | **144/144** | **0** | **0** | **0.000000** | **0** |

#### Intermediate AVX2 Test Results
| Verification Stage | Matching SIMD Lanes | Status |
|---|---:|---|
| Horizontal Gradient (Gx) | 4/4 | PASS |
| Vertical Gradient (Gy) | 4/4 | PASS |
| Squared Magnitude | 4/4 | PASS |
| Rounded Magnitude | 4/4 | PASS |
| Packed Output | 4/4 | PASS |
| **Total** | **20/20** | **PASS** |

#### B. Performance Benchmarking
<p align="justify">
To evaluate and compare the computational performance of Sequential C, Auto-Vectorized C, and AVX2 Assembly against varying image resolution. The procedure utilizes the Sequential C version as the baseline for the comparison and determines how different resolutions affect the execution time and optimization efficiency.
</p>

<p align="justify">
The procedure uses a single image, sample.pgm, as the source grayscale image, with the program automatically generating eight image resolutions ranging from 256 x 256 to 3840 x 2160 through nearest-neighbor resizing. This is done to ensure that all three implementations process identical input images to ensure a fair comparison.
</p>

<p align="justify">
The program records the following as its performance metrics:
  
  - Average execution time: Mean processing time per Sobel operation.
  - Median execution time: Middle value of the collected timing samples.
  - Minimum execution time: Fastest recorded sample.
  - Maximum execution time: Slowest recorded sample.
  - Standard deviation: Measures the variability and consistency of execution times.
  - Throughput: Number of megapixels processed per second.
  - Speedup: Performance improvement relative to Sequential C.
  - Time reduction: Percentage decrease in execution time relative to Sequential C.
</p>

#### C. Execution Procedure
<p align="justify">
The project includes two automated batch scripts, build.bat and run_all.bat, to simplify compilation, correctness verification, performance benchmarking, and output image conversion.
</p>

```bat
build.bat
```
<p align="justify">
The build script automatically performs the following stages:
</p>

| Stage | Description |
|---:|---|
| 1 | Builds the Sequential C baseline |
| 2 | Verifies the scalar baseline assembly |
| 3 | Builds the Auto-Vectorized C implementation |
| 4 | Assembles the AVX2 implementation |
| 5 | Builds the AVX2 C driver |
| 6 | Builds the input image converter |
| 7 | Builds the correctness verification program |
| 8 | Builds the kernel object files |
| 9 | Builds the automated benchmark collector |
| 10 | Builds the hardware information utility |
| 11 | Builds the PGM-to-JPG output converter |

```bat
run_all.bat
```
<p align="justify">
The script automatically calls `build.bat` before performing
the following four stages:
</p>

| Stage | Process | Description |
|---:|---|---|
| 1 | Correctness Verification | Executes 24 image test cases, 144 pixel-by-pixel comparisons, and five intermediate AVX2 tests |
| 2 | Source Image Validation | Checks whether the required grayscale source image exists |
| 3 | Performance Benchmarking | Benchmarks all three implementations across eight image resolutions |
| 4 | Output Image Conversion | Converts generated PGM output images into JPG format |

#### D. Generated Output Images
#### Sample Output Generation 

| Original Input | Sequential C | Auto-Vectorized C | AVX2 Assembly |
|:---:|:---:|:---:|:---:|
| <img width="256" alt="Original Input" src="https://github.com/user-attachments/assets/fb6e2812-cfe6-4755-b739-6b5fada4188b" /> | <img width="256" alt="Sequential C" src="https://github.com/user-attachments/assets/61088b83-c28f-4c47-828a-81443d808a3c" /> | <img width="256" alt="Auto-Vectorized C" src="https://github.com/user-attachments/assets/5769cb4b-2228-4754-9d1e-dd6e6e0906cd" /> | <img width="256" alt="AVX2 Assembly" src="https://github.com/user-attachments/assets/2c845210-7433-43a0-a05b-ef0d54a9664d" /> |

### IV. Results and Performance Analysis

The execution times of the three implementations were measured using eight grayscale images with different resolutions. Each implementation was tested using 30 samples, with 100 kernel executions per sample. The average execution time was used to compare their performance.

#### A. Execution-Time Comparison

<div align="center">
**Table 1. Average Execution Time Comparison**

| Resolution | Sequential C (ms) | Auto-Vectorized C (ms) | AVX2 Assembly (ms) |
|:---:|---:|---:|---:|
| 256×256 | 0.469908 | **0.302887** | 0.399009 |
| 512×512 | 2.165483 | 2.906802 | **2.165208** |
| 678×452 | 2.460280 | 1.267210 | **0.901495** |
| 1024×1024 | 7.286524 | 4.526057 | **3.179979** |
| 1280×720 | 6.491813 | 3.889522 | **2.760808** |
| 1920×1080 | 14.402970 | 8.980304 | **6.212372** |
| 2560×1440 | 27.823860 | 20.301370 | **12.134900** |
| 3840×2160 | 84.938770 | 45.194970 | **24.481790** |

*Note: Bold values indicate the lowest execution time for each resolution.*
</div>
<p align="justify">
The results show that AVX2 Assembly achieved the lowest average execution time in seven out of eight test cases. Auto-Vectorized C performed best for the 256×256 image, recording 0.302887 ms.
</p>
<p align="justify">
For the 512×512 image, Auto-Vectorized C recorded a higher execution time of 2.906802 ms compared to Sequential C at 2.165483 ms. AVX2 Assembly recorded 2.165208 ms, which was almost identical to the Sequential C result.
</p>
<p align="justify">
As image resolution increased, the advantage of AVX2 Assembly became more noticeable. For the largest image, 3840×2160, AVX2 Assembly completed the operation in 24.481790 ms, compared to 84.938770 ms for Sequential C. This shows that the AVX2 implementation was particularly effective when processing larger images.
</p>

#### B. Speedup Comparison
Speedup measures how much faster an implementation performs compared to the Sequential C implementation, which serves as the baseline.

It is calculated using the following formula:

$$
\text{Speedup} =
\frac{\text{Sequential C Average Time}}
{\text{Optimized Implementation Average Time}}
$$

A speedup greater than 1 indicates that the implementation is faster than Sequential C. A speedup below 1 indicates that it takes longer to execute.

<div align="center">
**Table 2. Speedup Comparison Against Sequential C**

| Resolution | Sequential C | Auto-Vectorized C | AVX2 Assembly |
|:---:|---:|---:|---:|
| 256×256 | 1.00× | 1.55× | 1.18× |
| 512×512 | 1.00× | 0.74× | 1.00× |
| 678×452 | 1.00× | 1.94× | 2.73× |
| 1024×1024 | 1.00× | 1.61× | 2.29× |
| 1280×720 | 1.00× | 1.67× | 2.35× |
| 1920×1080 | 1.00× | 1.60× | 2.32× |
| 2560×1440 | 1.00× | 1.37× | 2.29× |
| 3840×2160 | 1.00× | 1.88× | 3.47× |
</div>

<p align="justify">
The AVX2 Assembly implementation achieved its highest speedup of approximately 3.47× when processing the 3840×2160 image. This means that it completed the Sobel operation approximately 3.47 times faster than Sequential C for that resolution.
</p>
<p align="justify">
Auto-Vectorized C also achieved improvements in most test cases, with its highest speedup of approximately 1.94× for the 678×452 image. However, it recorded a speedup of only 0.74× for the 512×512 image, indicating that it performed slower than the baseline.
</p>
<p align="justify">
Overall, AVX2 Assembly provided the greatest speedup for most of the tested resolutions. The results demonstrate that explicit SIMD optimization can provide significant performance improvements, particularly when processing larger images.
</p>

#### C. Throughput Comparison
Throughput measures the number of pixels processed per second. It is expressed in megapixels per second (MP/s), where a higher value indicates that an implementation can process more pixels within the same amount of time.

Throughput is calculated using the following formula:

$$
\text{Throughput (MP/s)} =
\frac{\text{Total Pixels}}
{\text{Average Execution Time (ms)} \times 1000}
$$
<div align="center">
**Table 3. Throughput Comparison**

| Resolution | Sequential C (MP/s) | Auto-Vectorized C (MP/s) | AVX2 Assembly (MP/s) |
|:---:|---:|---:|---:|
| 256×256 | 139.47 | 216.37 | 164.25 |
| 512×512 | 121.06 | 90.18 | 121.07 |
| 678×452 | 124.56 | 241.84 | 339.94 |
| 1024×1024 | 143.91 | 231.68 | 329.74 |
| 1280×720 | 141.96 | 236.94 | 333.82 |
| 1920×1080 | 143.97 | 230.91 | 333.79 |
| 2560×1440 | 132.49 | 181.58 | 303.78 |
| 3840×2160 | 97.65 | 183.52 | 338.80 |
</div>
<p align="justify">
The results show that AVX2 Assembly achieved the highest throughput in seven out of eight test cases. Its highest recorded throughput was approximately 339.94 MP/s for the 678×452 image. For larger images, AVX2 Assembly maintained a throughput of approximately 303.78 to 338.80 MP/s. 
</p>
<p align="justify">
In comparison, Sequential C generally recorded lower throughput, ranging from approximately 97.65 to 143.97 MP/s. Auto-Vectorized C also achieved higher throughput than Sequential C in most tests. However, its throughput decreased to 90.18 MP/s for the 512×512 image, making it the slowest implementation for that test. 
</p>
<p align="justify">
These results indicate that AVX2 Assembly was generally able to process more pixels per second than the other implementations, especially for medium-sized and larger images.
</p>

#### D. Graphs and Output Image Comparison

To provide a clearer comparison of the three implementations, graphs and processed output images are used to present the experimental results.

##### 1. Average Execution Time Graph

<div align="center">
<img width="1189" height="590" alt="execution" src="https://github.com/user-attachments/assets/19f3c5fa-89a4-48de-bc92-2e795bb6ed1a" />
**Figure 1. Average Execution Time Comparison Across Different Image Resolutions**
</div>
<br>
<p align="justify">
The graph compares the average execution times of Sequential C, Auto-Vectorized C, and AVX2 Assembly across the eight tested resolutions.
</p>
<p align="justify">
The results show that execution time generally increases as image resolution increases because more pixels need to be processed. AVX2 Assembly has the lowest execution time for most of the tested resolutions, while Auto-Vectorized C performs best for the smallest image.
</p>

##### 2. Speedup Graph

<div align="center">
<img width="1189" height="590" alt="speedup" src="https://github.com/user-attachments/assets/ccdc4ab4-d1a1-4f6f-ba28-23c3937ba1bb" />
**Figure 2. Speedup Comparison Against Sequential C**
</div>
<br>
<p align="justify">
The speedup graph presents the performance improvements of Auto-Vectorized C and AVX2 Assembly relative to Sequential C. Sequential C serves as the baseline with a speedup of 1.00×. AVX2 Assembly achieved the highest speedup for most resolutions, with its largest improvement occurring at 3840×2160. Auto-Vectorized C also showed improvements in most tests, although its performance was less consistent.
</p>

##### 3. Throughput Graph

<div align="center">
<img width="3870" height="1916" alt="throughput" src="https://github.com/user-attachments/assets/d4dc0dc1-e43d-4ad0-8df5-ffba769d4de5" />
**Figure 3. Throughput Comparison Across Different Image Resolutions**
</div>
<br>
<p align="justify">
The throughput graph compares the number of megapixels processed per second by each implementation.
</p>
<p align="justify">
AVX2 Assembly achieved the highest throughput for most of the tested resolutions. It maintained relatively high throughput when processing larger images, demonstrating its ability to handle larger amounts of image data efficiently.
</p>

##### 4. Output Image Comparison

| Original Input | Sequential C |
|:---:|:---:|
| <img width="1024" height="1024" alt="sample_1024x1024" src="https://github.com/user-attachments/assets/fb6e2812-cfe6-4755-b739-6b5fada4188b" /> | <img width="1024" height="1024" alt="sample_1024x1024" src="https://github.com/user-attachments/assets/61088b83-c28f-4c47-828a-81443d808a3c" /> |
| Auto-Vectorized C | AVX2 Assembly |
| <img width="1024" height="1024" alt="sample_1024x1024" src="https://github.com/user-attachments/assets/5769cb4b-2228-4754-9d1e-dd6e6e0906cd" /> | <img width="1024" height="1024" alt="sample_1024x1024" src="https://github.com/user-attachments/assets/2c845210-7433-43a0-a05b-ef0d54a9664d" /> |
<div align="center">
**Figure 4. Original Input Image and Sobel Edge Detection Outputs (1024×1024)**
</div>
<br>
<p align="justify">
The output images are compared using the same grayscale input image to examine the results produced by the three implementations. The generated images show the edges detected by the Sobel filter.
All three implementations received a PASS status in the recorded correctness tests across all eight image resolutions. This indicates that their outputs passed the project's correctness checks.
The visual comparison helps demonstrate that the optimizations maintain the expected Sobel edge detection results while improving execution performance.
</p>


### V. AHA Moments
- **Prefetching eliminates Unified Memory page-fault spikes, not raw FLOPs:** Plain CUDA Unified Memory shows huge worst-case latency spikes (up to $7,637.312\ \mu\text{s}$ at $2^{20}$ elements, $256,582.855\ \mu\text{s}$ at $2^{26}$, and $1,492,041.260\ \mu\text{s}$ at $2^{28}$ for block size 256) caused by on-demand host-to-device page migrations during kernel execution. Adding `cudaMemPrefetchAsync` moves data proactively, stabilizing min/max execution times and lifting average speedup from single digits to roughly **$28\times$** at $2^{26}$ and $2^{28}$.
- **Extra Unified Memory hints add overhead at smaller problem sizes:** At $2^{20}$ elements, `CUDA Prefetch` alone at block size 256 achieves the fastest average time ($81.233\ \mu\text{s}$, $17.33\times$), whereas layering on page creation ($103.938\ \mu\text{s}$) or memory advice ($106.269\ \mu\text{s}$) introduces extra runtime/API overhead without improving throughput—and scaling up to 1024 threads per block further degrades small-vector performance ($171.421\ \mu\text{s}$ to $363.194\ \mu\text{s}$).
- **Speedup plateaus around $\sim 28\times$ because dot product is memory-bandwidth bound:** Across $2^{26}$ and $2^{28}$ elements, all prefetched variants (with or without page creation and memory advice) converge to nearly identical speedups ($27.84\times\text{--}28.80\times$) across block sizes 256, 512, and 1024. Once on-demand page-fault stalls are eliminated, execution is governed by GPU global memory bandwidth and parallel reduction synchronization rather than raw arithmetic throughput.
- **CPU `YMM` SIMD rivals un-prefetched CUDA Unified Memory on smaller datasets:** At $2^{20}$ elements, 256-bit `YMM` SIMD ($385.100\ \mu\text{s}$, $3.66\times$) approaches un-prefetched CUDA Unified Memory at block size 256 ($348.353\ \mu\text{s}$, $4.04\times$) and outperforms `CUDA Prefetch + Page Creation` at block size 1024 ($363.194\ \mu\text{s}$), demonstrating that wide CPU vector registers remain competitive when GPU memory-management overhead dominates short kernels.

#### A. Challenges Encountered

- **AVX2 Implementation:** Implementing packed gradient magnitude calculations, rounding, clamping, and output packing while maintaining the same numerical results as Sequential C.
- **SIMD Boundary Handling:** Ensuring that remaining pixels that do not fit into a complete SIMD block are correctly processed through scalar cleanup.
- **Correctness Verification:** Ensuring that all three implementations produce identical pixel values across different image patterns and resolutions.
- **Performance Measurement:** Maintaining consistent benchmarking conditions and minimizing external factors that may affect execution times.

#### B. Important Discoveries

- **Parallelization Does Not Always Guarantee Better Performance:** Auto-Vectorized C performed slower than Sequential C at the 512×512 resolution, achieving a speedup of only 0.74×.
- **AVX2 Is More Effective for Larger Images:** AVX2 Assembly achieved its highest speedup of 3.47× at the 3840×2160 resolution.
- **Manual Vectorization Provides Greater Control:** AVX2 Assembly allows direct control over instruction selection, register utilization, and pixel processing.
- **Optimization Can Preserve Numerical Correctness:** All 144 pixel-by-pixel comparisons passed with zero mismatches, demonstrating that SIMD optimization can improve performance without compromising correctness in the tested cases.
- **Image Resolution Influences Optimization Efficiency:** The performance improvements varied across image resolutions, showing that the effectiveness of SIMD optimization depends on the workload.

#### C. Lessons Learned

- Compiler-generated SIMD instructions should be verified through optimization reports or generated assembly code.
- Effective SIMD optimization requires proper data representation, register utilization, instruction selection, and boundary handling.
- Correctness verification is essential before evaluating the performance of optimized implementations.
- Repeated measurements and consistent testing conditions are necessary to obtain reliable benchmark results.
- Automating compilation, verification, and benchmarking improves the efficiency and reproducibility of experimental procedures.

### VI. Conclusion

<p align="justify">
The project successfully compared Sequential C, Auto-Vectorized C, and AVX2 Assembly across eight image resolutions, with all three implementations producing identical outputs in correctness testing. AVX2 Assembly achieved the best performance in seven out of eight resolutions, reaching a maximum speedup of 3.47×, while Auto-Vectorized C achieved 1.94×. Overall, the results demonstrate that SIMD optimization improves Sobel Edge Detection performance while maintaining numerical correctness, although its effectiveness varies depending on image resolution and implementation.
</p>

## Project Milestone #2
<p align="justify">
The mid-project milestone focuses on implementing the three versions of the Sobel Edge Detection algorithm and conducting initial tests to check their performance. The implementations include Sequential C, Auto-Vectorized C, and AVX2 Assembly. The output images are compared pixel by pixel to check if the three implementations produce correct and comparable results. Preliminary execution-time measurements are also collected to assess their performance. For this milestone, the tests were conducted using one sample image. Testing across different image resolutions and conducting more in-depth performance comparisons will be part of the final project (Milestone #3).
</p>

### I. Code Files
- **Sequential_C_version.c** – Implements the Sobel Edge Detection algorithm in C by processing image pixels sequentially. It calculates the horizontal and vertical gradients to detect edges and serves as the baseline for performance comparisons.
- **AutoVectorized_C_version.c** – Implements Sobel Edge Detection in C using compiler optimizations to encourage automatic vectorization. It allows the compiler to process multiple pixels at once.
- **AVX2_Assembly_version.asm** – Contains the initial assembly implementation of Sobel Edge Detection using AVX2 instructions and YMM registers to calculate the gradients of multiple pixels at once. Implementation will be further optimized in Milestone #3.
- **AVX2_C_driver.c** – Handles reading the input image, preparing the output buffer, calling the AVX2 assembly function, and saving the resulting image. It also measures execution time and calculates the average, median, and standard deviation of the benchmark results.
- **convert_images.c** – Prepares the sample images for testing by converting them into the required format (PGM) for the implementations.

### II. Benchmarking
<p align="justify">
Each implementation is tested over 30 benchmark runs, with the Sobel operation repeated 100 times per run. The average, median, and standard deviation are calculated to summarize the execution-time measurements.
</p>

### III. Compilation and Execution

#### Sequential C
```bash
gcc -Wall -std=c99 -O3 -fno-tree-vectorize -fno-tree-slp-vectorize Sequential_C_version.c -o sequential.exe -lm
./sequential.exe images/sample.pgm results/sample_sequential.pgm
```

#### Auto-Vectorized C
```bash
gcc -Wall -std=c99 -O3 -march=native -ftree-vectorize -ffast-math "-fopt-info-vec-all=vectorization.txt" AutoVectorized_C_version.c -o autovectorized.exe -lm
./autovectorized.exe images/sample.pgm results/sample_autovectorized.pgm
```

#### AVX2 Assembly
```bash
nasm -f win64 AVX2_Assembly_version.asm -o AVX2_Assembly_version.obj
gcc -Wall -std=c99 -O3 AVX2_C_driver.c AVX2_Assembly_version.obj -o avx2.exe -lm
./avx2.exe images/sample.pgm results/sample_avx2.pgm
```

## Project Milestone #1

### I. Abstract
<p align="justify">
Image filtering is a common operation in image processing and within the field of technology. Yet, it is not limited to just technology. Medical and industrial fields utilize this feature to reduce noise within images, clear and smooth out surroundings, and enhance visuals to perform optimally. However, applying filters to high-resolution images can involve substantial computational work due to the high amount of pixels needed to be processed. This process is usually done one at a time through sequential implementation, increasing the processing time as image resolution grows. This project aims to investigate the use of data-level parallelism to improve the performance of image filtering. <strong>The project will implement Sobel edge detection using three approaches: Sequential C, compiler-auto-vectorized C, and x86-64 AVX2 assembly</strong>. The performance of these implementations will be evaluated using images with different resolutions, with execution time and speedup serving as the primary metrics. <strong>The output images will also be compared pixel by pixel to check whether all three implementations produce the correct results</strong>. 
</p> 

### II. Proposed Project Description

#### A. Inputs
<p align="justify">
The inputs will be images in PNG and JPEG formats. These images will be converted into grayscale before being processed. This is because the Sobel Edge detection algorithm detects edges by calculating changes in pixel intensity between neighboring pixels. Converting the images first will allow the algorithm to work with only one intensity value per pixel instead of processing the red, green, and blue values separately. This will make the calculations simpler and reduce the amount of data that needs to be processed. The project will also use images with different dimensions to compare the execution times of the <strong>sequential C, compiler-auto-vectorized C, and x86-64 AVX2 assembly implementations</strong> and see how image size affects their performance.
<p align="justify">
Each pixel will be represented by an 8-bit unsigned integer with an intensity value ranging from 0 to 255, where 0 represents black and 255 represents white. The pixel values will be stored in a one-dimensional array. The image width and height will be used to determine the position of each pixel so that all three implementations will use the same input data when performing the Sobel calculations. Using the same images will also help ensure a fair comparison of their execution times and allow the project to check whether all three implementations produce the correct output.
</p>

#### B. Proposed Process
<p align="justify">
The project will focus on implementing the Sobel edge detection algorithm <strong>using three approaches: Sequential C, compiler-auto-vectorized C, and x86-64 AVX2 assembly. The project aims to identify and compare the performance of these implementations across different image resolutions and determine how their execution times and relative speedups change as the amount of image data increases.</strong>
<p align="justify">
Firstly, the input image will be converted into grayscale to simplify the process by representing each pixel using a single intensity value instead of separate red, green and blue values. This helps the Sobel algorithm detect changes in pixel intensity and makes the edge detection process more straightforward. Afterwards, the algorithm will calculate the horizontal G<sub>x</sub> and vertical G<sub>y</sub> intensity gradients of each pixel using the <strong>two 3x3 convolution kernels</strong>. These gradients will be combined using the gradient magnitude formula, G = √G<sup>2</sup><sub>x</sub>+G<sup>2</sup><sub>y</sub>, to determine the strength of the edges in the image. Pixels with larger gradient magnitudes will indicate more prominent edges, which will be highlighted in the resulting output image. <strong>The input grayscale pixels will use 8-bit unsigned integers, with values ranging from 0 to 255. The horizontal G<sub>x</sub> and vertical G<sub>y</sub> gradients will use 16-bit signed integers since their values can range from -1020 to 1020. The squared gradients and their sum will use 32-bit integers to prevent overflow during the calculation. The gradient magnitude will be rounded to the nearest integer, limited to the range of 0 to 255, and converted into an 8-bit unsigned integer before being stored in the output image.</strong>
<p align="justify">
To evaluate the benefits of data-level parallelism, the sequential implementation will serve as the baseline, processing the image pixel by pixel <strong>with compiler auto-vectorization disabled. Secondly, the compiler-auto-vectorized C version will use optimized C code and allow the compiler to generate SIMD instructions. The generated SIMD instructions will be verified using compiler optimization reports or generated assembly. Lastly, the AVX2 implementation</strong> will process multiple pixels simultaneously using x86-64 assembly instructions. <strong>AVX2 provides 256-bit vector registers, allowing eight 32-bit integer values or sixteen 16-bit integer values within a single vector register. The implementation will load neighboring pixels in groups, arrange the pixel values needed for the 3x3 Sobel neighborhoods, and apply the convolution coefficients using packed integer operations. The horizontal and vertical gradients will be combined using the gradient magnitude formula. The resulting intensities will then be limited to the range of 0 to 255 and packed into 8-bit output pixels.</strong>
<p align="justify">
<strong>The project will also explicitly handle image borders to prevent invalid memory accesses. Since the Sobel operator requires a complete 3x3 neighborhood, the outermost row and column will be assigned an output intensity of zero for both implementations. The convolution will only be applied to the interior pixels. For the compiler-autovectorized C and AVX2 implementations, a scalar cleanup loop will process any remaining interior pixels that do not fit into a complete SIMD group. All three implementations will also use the same border-handling procedure to ensure that the output comparison is consistent.</strong>
<p align="justify">
Research done by Jain et al. (2016), who investigated parallel Sobel edge detection using CUDA C and compared its performance with sequential execution. Although their implementation uses GPU-based parallelism, this project will explore CPU-based SIMD parallelism using compiler auto-vectorization and AVX2. Their research provides reference for investigating parallel Sobel processing but does not establish the performance improvement that the proposed implementations will achieve. <strong>Furthermore, a study done by Almomany et al. (2020) evaluates Sobel implementations using different image sizes but focuses primarily on FPGA-based acceleration and CPU comparisons. In contrast, Peng-O and Chaikan (2021), investigates software optimizations using C, AVX intrinsics, and OpenMP to improve processing time and energy efficiency. The studies provide a foundation for examining resolution-dependent performance and SIMD optimization. However, these studies primarily address resolution based performance and implementation based optimization separately. This study aims to address both aspects by comparing all implementations across multiple image resolutions.</strong>
<p align="justify">
All three implementations will use the same input images at several resolutions to ensure fair comparison. Their execution times will be measured across different image resolutions. Speedup will be calculated by dividing the sequential C execution time by the parallel execution time across different image resolutions to evaluate performance. <strong>The comparison will examine whether compiler auto-vectorization and manually implemented AVX2 instructions improve execution time and whether the observed speedups change with image resolution. To verify correctness, the output images produced by all three implementations will be compared pixel by pixel to check whether they produce matching intensity values. </strong>
</p>

#### C. Outputs
<p align="justify">
The main outputs of the project will be the edge-detected images saved to disk in the target output format, along with detailed execution measurements. These outputs will provide performance benchmarks <strong>comparing sequential execution, compiler-auto-vectorized execution, and AVX2-accelerated execution</strong> across various image resolutions.
<p align="justify">
<strong>The results will also include a comparison of the execution times and speedups of the compiler-auto-vectorized C and AVX2 implementations against the sequential C implementation.</strong> The outputs of all three implementations will be compared pixel by pixel to check whether they produce matching edge-detected images. The execution times and speedups will be presented in tables to make it easier to compare their performance across different image resolutions.
</p>

### III. Target Platform
<p align="justify">
<strong>The project will use C for the sequential implementation and compiler auto-vectorization, and x86-64 AVX2 assembly language for the AVX2 implementation.</strong> The assembly kernel will be called from the C program. Development and testing will be performed on a computer that supports AVX2. GCC and NASM will be used to compile and execute the program. <strong>The computer used for testing must support AVX2 instructions to execute the AVX2 implementation. Compiler optimization reports or generated assembly will be used to verify that GCC generates SIMD instructions for the compiler-auto-vectorized C implementation.</strong>
<p align="justify">
Performance will be evaluated by comparing the execution times of all three implementations across different image resolutions. <strong>The speedup of the compiler-auto-vectorized C and AVX2 implementations will also be calculated relative to the sequential C implementation.</strong>
</p>

### IV. Mid-Project Milestone
<p align="justify">
<strong>By week 10, the sequential C implementation, compiler-auto-vectorized C implementation, and an initial version of the AVX2 assembly implementation of the Sobel edge detection algorithm should be completed.</strong> All three implementations will be tested using sample images to verify that they produce correct and comparable edge-detected outputs. <strong>Preliminary execution-time measurements will also be collected using images with different resolutions to assess the performance of the compiler-auto-vectorized C and AVX2 implementations compared to the sequential baseline. The output images will also be compared pixel by pixel to check for correctness.</strong> Any errors or performance issues identified during testing will be addressed before the final demonstration.
</p>

## References

Almomany, A., Al-Omari, A., Jarrah, A., Tawalbeh, M., & Alqudah, A. (2020). An OpenCL-based parallel acceleration of aSobel edge detection algorithm Using IntelFPGA technology. South African Computer Journal, 32(1). https://doi.org/10.18489/sacj.v32i1.749

Jain, A., Namdev, A., & Chawla, M. (2016). Parallel edge detection by SOBEL algorithm using CUDA C. IEEE Students Conference on Electrical, Electronics and Computer Science, 1–6. https://doi.org/10.1109/sceecs.2016.7509360

Moukthika. (2025, May 6). Edge detection using OpenCV. OpenCV. https://opencv.org/edge-detection-using-opencv/ 

Peng-O, T., & Chaikan, P. (2021). High performance and energy efficient sobel edge detection. Microprocessors and Microsystems, 87, 104368. https://doi.org/10.1016/j.micpro.2021.104368
