# UAS Machine Learning – Clustering & Reinforcement Learning

Repositori ini berisi pengerjaan tugas UAS Machine Learning menggunakan implementasi manual berbasis **NumPy**, **pandas**, dan **matplotlib** tanpa menggunakan `scikit-learn` pada bagian inti, dilengkapi perbandingan dengan `scikit-learn` pada bagian Bonus.

## Identitas & Konfigurasi
* **Nama:** Jeffrey Filbert Yustinus Samosir
* **NIM:** 221011403347
* **Random State:** `47` (`RANDOM_STATE = 47`)

## Struktur Berkas
* `tugas_UAS.ipynb` — Notebook utama berisi seluruh kode, output tabel/grafik, dan analisis (Bagian A, Bagian B, Bagian C, Bagian D, dan Bonus).
* `Kopi_Data.csv` — Dataset untuk analisis clustering pada Bagian A (dan perbandingan Bonus).
* `Smartphone_Data.csv` — Dataset untuk analisis PCA dan clustering pada Bagian B (dan perbandingan Bonus).
* `Maze_Map.csv` — Peta labirin untuk eksperimen Q-Learning pada Bagian C.

## Ringkasan Pengerjaan
* **Bagian A & Bagian B (Clustering & PCA):** Pra-pemrosesan (`StandardScaler`), reduksi dimensi (`PCA`), serta segmentasi cluster (`KMeans` dan `silhouette_score`) secara manual, termasuk segmentasi data smartphone menjadi 4 cluster (`Flagship`, `Mid-Range`, `Gaming`, dan `Entry-Level`).
* **Bagian C (Reinforcement Learning – Q-Learning):** Modifikasi `GridWorld` (mendukung sel lumpur `M` dengan reward `-10` dan `done = False`), pengujian random agent 1.000 episode, pelatihan `QLearning`, analisis jalur/policy, eksperimen reward lumpur, dan eksperimen hyperparameter (`alpha` serta `epsilon_decay`).
* **Bagian D (Pemahaman Konsep):** Penjelasan konseptual mengenai tipe pembelajaran mesin, inertia vs. silhouette score, informasi hilang pada PCA, dilema exploration vs. exploitation, dan desain reward.
* **Bonus:** Perbandingan hasil implementasi manual dengan `StandardScaler`, `KMeans`, `PCA`, dan `silhouette_score` dari `scikit-learn`.

## Dependensi & Cara Menjalankan
* **Library utama:** `numpy`, `pandas`, `matplotlib` (serta `scikit-learn` untuk menjalankan bagian Bonus).
* **Langkah menjalankan:**
  1. Buka `tugas_UAS.ipynb` pada *environment* Python yang memiliki dependensi terkait dan berada di folder yang sama dengan file `.csv`.
  2. Jalankan seluruh sel dari awal sampai akhir (**Run All**) agar seluruh hasil, tabel, dan grafik tersimpan di dalam notebook.
