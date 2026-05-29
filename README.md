# Image Compression using Truncated Singular Value Decomposition (TSVD)

This project explores the application of Truncated Singular Value Decomposition (TSVD) as a lossy image compression method. It was developed as a term project for the Numerical Methods in Computer Engineering course at Istanbul Technical University (ITU).

## 🚀 Key Features

* **Custom TSVD Implementation:** The core decomposition is built entirely from scratch without relying on built-in linear algebra solvers (like `numpy.linalg.svd` or `scipy.linalg.svd`).
* **Power Iteration & Deflation:** The algorithm utilizes the Power Iteration method to find the dominant eigenvalues and eigenvectors of $A^TA$, combined with a deflation process to extract multiple eigenpairs.
* **Multi-Channel Processing:** Applies TSVD independently to the Red, Green, and Blue channels of RGB images before recombining them.
* **Performance Analysis:** Evaluates the trade-off between image reconstruction quality (measured via **Frobenius Error**) and storage requirements across different rank approximations ($r = 2, 4, 8, 16, 32, 64$).

## 📂 Project Structure

* `tsvd_image_compression.ipynb`: The main Jupyter Notebook containing the algorithm implementation, image processing pipeline, error calculation, and visualization of results.
* `images/`: Directory containing the original test images (e.g., Brueghel painting and Mandrill).
* `TSVD_Image_Compression_Report.pdf`: The comprehensive project report detailing the mathematical foundation, methodology, challenges (like numerical instability), and comparative discussion of the results.

## 🧠 Methodology & Results

The project approximates an original image matrix $A$ by keeping only the $r$ largest singular values:
$$A_{r}=U_{r}\Sigma_{r}V_{r}^{T}$$

This rank-$r$ approximation minimizes the Frobenius norm $||A - A_r||_F$. Experiments showed that lower ranks capture the dominant structures (colors and general shapes), while higher ranks are necessary to reconstruct fine details and sharp edges. For both tested images, a rank of $r=32$ offered a highly effective compromise between visual fidelity and storage reduction.

*For detailed mathematical proofs, storage calculations, and plotted error vs. rank graphs, please refer to the included PDF report.*

## ⚙️ How to Run

1.  Ensure you have a Python environment with Jupyter Notebook installed.
2.  Install the required dependencies:
    ```bash
    pip install numpy matplotlib pillow
    ```
    *(Note: OpenCV `cv2` or `imageio` can also be used alternatively for image reading/writing depending on your local setup).*
3.  Open `tsvd_image_compression.ipynb` and execute the cells. The code will generate compressed images at various ranks and output the error plots.