#  IDSC 2026: Brugada Syndrome Detection Using 1D-CNN

**Team Name:** Koala  
**Competition:** International Data Science Challenge (IDSC) 2026 - Math Meets Hope  
**Dataset Modality:** 12-Lead ECG for Brugada Syndrome (Brugada-HUCA)

##  Deskripsi Proyek
Proyek ini dikembangkan oleh Tim Koala untuk berpartisipasi dalam IDSC 2026. Kami membangun model **Deep Learning (1D Convolutional Neural Network)** untuk mengklasifikasikan rekaman detak jantung (12-Lead ECG) menjadi dua kelas: Normal dan Sindrom Brugada. 

Fokus utama pipeline kami tidak hanya pada performa model, tetapi juga pada **Interpretability (Explainable AI)**. Kami mengimplementasikan metode *Gradient-based Saliency Maps* agar keputusan model dapat dijelaskan dan memberikan *insight* klinis bagi tenaga medis, mengubah AI dari "black box" menjadi alat diagnostik yang transparan.

##  Fitur Pipeline
1. **Data Preprocessing:** Ekstraksi data mentah dari `.dat` & `.hea` menjadi format representasi Numpy Array, dilengkapi dengan standarisasi Z-Score.
2. **Imbalance Handling:** Menggunakan `class_weight` untuk mengatasi dominasi data pasien Normal dan meningkatkan fokus model pada deteksi Brugada.
3. **Deep Learning Model:** Arsitektur 1D-CNN yang dirancang khusus untuk menangkap pola deret waktu (time-series) pada sinyal jantung.
4. **Clinical Evaluation:** Pengukuran performa menggunakan F1-Score dan Confusion Matrix untuk menilai spesifisitas dan sensitivitas di ranah medis.
5. **Explainable AI (Saliency Maps):** Memvisualisasikan area gelombang ECG yang memicu keputusan positif model terhadap Brugada.

##  Prasyarat & Instalasi (Requirements)
Pastikan lingkungan Python Anda telah menginstal pustaka berikut agar kode dapat dijalankan ulang (*reproducible*):

```
pip install pandas numpy matplotlib seaborn wfdb scikit-learn tensorflow
```

##  Cara Menjalankan Kode (How to Run)
1. Unduh dataset resmi Brugada-HUCA dari PhysioNet.
2. Letakkan folder `files/` (berisi raw `.dat` dan `.hea`) sejajar dengan file `.ipynb`.
3. Buka file `Brugada_End_to_End_Pipeline.ipynb` menggunakan Jupyter Notebook, VS Code, atau Google Colab.
4. Jalankan sel berurutan dari atas ke bawah untuk mereproduksi hasil ekstraksi, pelatihan AI, dan evaluasi klinis model kami.

##  Sitasi Dataset 
Proyek ini secara eksklusif menggunakan dataset terbuka dari PhysioNet sesuai dengan aturan kompetisi IDSC 2026. Kami berterima kasih kepada pembuat dataset dengan sitasi berikut:

1. Costa Cortez, N., & Garcia Iglesias, D. (2026). *Brugada-HUCA: 12-Lead ECG Recordings for the Study of Brugada Syndrome (version 1.0.0)*. PhysioNet. RRID:SCR_007345. https://doi.org/10.13026/0m2w-dy83
2. Goldberger, A., Amaral, L., Glass, L., Hausdorff, J., Ivanov, P. C., Mark, R., ... & Stanley, H. E. (2000). *PhysioBank, PhysioToolkit, and PhysioNet: Components of a new research resource for complex physiologic signals*. Circulation [Online]. 101 (23), pp. e215–e220. RRID:SCR_007345.


*Dibuat dengan sepenuh hati oleh Tim Koala untuk membawa harapan di bidang kesehatan.*