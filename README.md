# 📊 Comparison of K-Means Clustering and Gaussian Mixture Models Algorithms in Analyzing UMKM Data in Indonesia 2022

_This research presents a comprehensive comparative analysis between K-Means Clustering and Gaussian Mixture Models (GMM) algorithms for analyzing Indonesian Micro, Small, and Medium Enterprises (UMKM) data from 2022. The study reveals that while both algorithms successfully identify similar clustering patterns, separating three dominant Java provinces from other regions, GMM demonstrates superior computational efficiency with faster execution times. The research uncovers significant economic insights, including the surprising finding that DKI Jakarta, despite being the national economic hub, ranks lower in UMKM concentration compared to Jawa Barat, Jawa Tengah, and Jawa Timur. These findings provide valuable guidance for researchers and practitioners in selecting appropriate clustering algorithms based on data characteristics, desired outcome representation, and computational requirements_

## 🔰 Introduction

Indonesia's Micro, Small, and Medium Enterprises (UMKM) sector represents a crucial component of the nation's economic landscape, serving as the backbone of employment and economic growth. Understanding the distribution patterns of these enterprises across different provinces is essential for policy-making, resource allocation, and strategic economic planning. This research employs unsupervised learning techniques to analyze UMKM data from all 34 Indonesian provinces in 2022, focusing on two powerful clustering algorithms: K-Means and Gaussian Mixture Models.
The primary objective of this study is to compare the performance, effectiveness, and efficiency of these two algorithms in the context of Indonesian UMKM data analysis. By examining factors such as clustering patterns, result representation, and computational efficiency, this research aims to provide practical insights for data scientists, economists, and policymakers working with similar datasets.

## ✍🏻 Research Methodology

### 🔖 Data Collection and Preparation

The research utilizes comprehensive UMKM data from 2022, sourced from Indonesia's Ministry of Cooperatives, Small and Medium Enterprises, through CNBC Indonesia Research. The dataset encompasses information from all 34 Indonesian provinces, with the primary variable being the number of UMKM units per province. This data provides a complete geographical representation of Indonesia's micro, small, and medium enterprise landscape.

The data preparation process involved standardization of numerical values to ensure fair comparison between provinces and normalization to prevent biases caused by scale differences. The dataset's relatively small size (34 records) and single dimensionality make it particularly suitable for comparing algorithmic efficiency and effectiveness.

### ⚙️ Optimal Cluster Determination

A critical first step in clustering analysis is determining the optimal number of clusters. This research employed the Elbow Method, a widely recognized technique for identifying the ideal cluster count in K-Means algorithms.

The Elbow Method operates by plotting the within-cluster sum of squared errors (SSE) against different numbers of clusters. The optimal cluster number is identified at the "elbow point", where the rate of SSE reduction significantly decreases, indicating diminishing returns from additional clusters. This visual approach provides an intuitive method for measuring cluster cohesion and determining the ideal number of clusters based on SSE values.

## 🔨 Algorithm Implementation

### 🎯 K-Means Clustering

K-Means Clustering is a partition-based algorithm that divides data into k distinct clusters. The algorithm operates iteratively:
Initialization: Randomly select k centroids as initial cluster centers

1. Assignment: Assign each data point to the nearest centroid
2. Update: Recalculate centroids as the mean of assigned points
3. Iteration: Repeat steps 2-3 until convergence

K-Means assumes spherical cluster shapes that converge toward their centroids, making it computationally efficient but potentially limited in handling complex cluster structures.

### 🧠 Gaussian Mixture Models (GMM)

Gaussian Mixture Models represent a probabilistic approach to clustering, assuming data points are generated from a mixture of Gaussian distributions with unknown parameters. Unlike K-Means' hard assignments, GMM provides soft assignments by calculating the probability of each data point belonging to each cluster.

GMM offers greater flexibility in modeling cluster boundaries compared to K-Means. While K-Means assumes spherical clusters, GMMs can represent cluster boundaries as hyperellipsoids, resulting in more accurate capture of complex cluster structures.

### 📝 Evaluation Metrics

The Davies-Bouldin Index (DBI) serves as the primary evaluation metric for clustering quality in this research. DBI measures clustering quality based on two fundamental principles:

- Cohesion: The similarity of data points within a cluster to its centroid (lower intra-cluster distance indicates better cohesion)
- Separation: The distance between different cluster centroids (greater inter-cluster distance indicates better separation)

The DBI is calculated as the ratio of cohesion to separation, with lower DBI values indicating better clustering quality. An optimal cluster configuration demonstrates high separation between clusters and high cohesion within clusters.

## 📋 Results and Analysis

### 🎯 Output Analysis

The outputs generated by both algorithms were analyzed, including the graphs representing the clusters identified by each algorithm. The numerical values produced by the algorithms were analyzed to gain insights into the patterns and clusters within the UMKM data.

The output graph generated by the K-Means Clustering algorithm and the Gaussian Mixture Model (GMM) simultaneously is shown in the figure below as a direct comparison.

<div align="center">

<img width="682" height="278" alt="image" src="https://github.com/user-attachments/assets/b56b9d5a-6033-41e9-9a20-0ea98c202557" />

_The output graph of both K-Means Clustering (left) and Gaussian Mixture Model or GMM (right) algorithm_

</div>

As an individual output, the graph can be shown by Figure 7 for K-Means Clustering and Figure 8 for Gaussian Mixture Model.

The comparison between the K-Means Clustering and Gaussian Mixture Models (GMM) algorithms in analyzing UMKM data in Indonesia in 2022 revealed that both algorithms 
produced similar clustering patterns. However, a notable distinction was observed in the graphical representation of the clusters. The K-Means Clustering algorithm 
displayed distinct centroids, which served as reference points for each cluster, while the GMM algorithm presented a smooth probability distribution without explicit centroids. 

The presence of centroids in the K-Means Clustering algorithm facilitated a clear understanding of the cluster centers and their extent. In contrast, the GMM algorithm provided a more nuanced representation of the data distribution within each cluster, accommodating complex and overlapping patterns. The choice between the two algorithms depends on the specific objectives and preferences of the analysis, considering the interpretability of cluster centers in K-Means Clustering and the flexibility of probabilistic modeling in GMM.

### ⌛ Execution Analysis

The execution time of both algorithms was recorded and compared to evaluate their efficiency. The output showed the execution time for each algorithm, allowing for a comparison of their computational performance as shown below.

<div align="center">

| Algorithm | Execution Time (s) |
|-----------|--------------------|
| K-Means Clustering | 0.1039 |
| Gaussian Mixture Model | 0.0170 |

_Table of Execution Time of K-Means Clustering and Gaussian Mixture Model_

</div>

The execution time for the K-Means Clustering algorithm was 0.1039 seconds, while the Gaussian Mixture Model (GMM) algorithm achieved significantly faster execution, completing the task in just 0.0170 seconds. This indicates a notable time difference of 0.0869 seconds between the two algorithms. 

The percentage difference in execution time highlights the efficiency of the GMM algorithm, which outperformed the K-Means algorithm by approximately 83.6%. This substantial improvement demonstrates the GMM algorithm's ability to process and analyze UMKM data in Indonesia in 2022 more swiftly. The GMM algorithm's faster execution can be attributed to its probabilistic 
modeling approach and the utilization of the expectation-maximization technique, enabling it to capture complex patterns and relationships within the dataset more efficiently. On the 
other hand, the K-Means algorithm's iterative centroid updating process can lead to longer execution times, particularly for larger datasets.

It is essential to consider the computational efficiency when selecting a clustering algorithm for UMKM data analysis. However, it should be noted that the actual execution time may vary depending on factors such as dataset characteristics, hardware configurations, and implementation details.

## 🗒️ Conclusion

In this study, we compared the performance of the K-Means Clustering and Gaussian Mixture Models (GMM) algorithms for analyzing UMKM data in Indonesia in 2022. The evaluation was conducted based on various aspects, including clustering quality, computational efficiency, and output interpretation. 

From the analysis, it was observed that both algorithms yielded similar clustering patterns for the UMKM data. The Elbow Method was employed to determine the optimal number of clusters, resulting in the selection of two clusters. The clusters were evaluated using the Davies-Bouldin Index (DBI), which yielded a score of 0.2308968125690838, indicating an optimal clustering outcome. The evaluation also revealed that the K-Means algorithm exhibited a more distinct centroid representation for each cluster, whereas the GMM algorithm took a probabilistic approach without explicit centroid representation. 

Regarding computational efficiency, the execution time of the K-Means algorithm was recorded as 0.1039 seconds, while the GMM algorithm demonstrated faster execution with a time of 0.0170 seconds. This significant difference in execution time highlights the computational advantage of the GMM algorithm over K-Means. Based on these findings, it can be 
concluded that both the K-Means Clustering and GMM algorithms are effective for analyzing UMKM data in Indonesia. 

Researchers and practitioners can consider these algorithms based on their specific requirements. The K-Means algorithm provides more interpretable cluster centroids, while the GMM algorithm offers faster execution time. Future research can explore additional evaluation metrics and apply these algorithms to larger UMKM datasets to further validate their performance and practical 
applications. 

## 🪜 Algorithm processing comparison

_P.S.: Some text describing/commenting using Indonesian._

#### Import Library 

```
import pandas as pd 
import numpy as np 
import matplotlib.pyplot as plt 
from sklearn.cluster import KMeans 
from sklearn.mixture import 
GaussianMixture 
import time
```

#### Data Acquisition

```
# Membaca data dari file CSV 
data = pd.read_csv('*The CSV file') 
# Mengubah format data jumlah unit menjadi numerik 
data['Unit'] = data['Unit'].str.replace(',', '').astype(int) 
# Menambahkan kolom peringkat 
data['Peringkat'] = data['Unit'].rank(ascending=False).astype (int) 
# Menentukan fitur yang akan digunakan 
dalam clustering 
X = data[['Peringkat', 'Unit']]
```

#### K-Means Clustering

```
# Melakukan K-Means Clustering 
start_time = time.time() 
kmeans = KMeans(n_clusters=2, 
random_state=42)
kmeans.fit(X) 
kmeans_labels = kmeans.labels_ 
kmeans_cluster_centers = kmeans.cluster_centers_ 
kmeans_execution_time = time.time() - 
start_time 
```

#### Gaussian Mixture Model 

```
# Melakukan Gaussian Mixture Model (GMM) 
start_time = time.time() 
gmm = GaussianMixture(n_components=2, random_state=42) 
gmm.fit(X) 
gmm_labels = gmm.predict(X) 
gmm_execution_time = time.time() - start_time
```

#### Printing Clustering Output 

```
# Menampilkan hasil clustering 
data['KMeans_Cluster'] = kmeans_labels 
data['GMM_Cluster'] = gmm_labels 
print("Hasil K-Means Clustering:") 
print(data[['Provinsi', 'Peringkat', 
'Unit', 'KMeans_Cluster']]) 
print("\nHasil Gaussian Mixture Model (GMM):") 
print(data[['Provinsi', 'Peringkat', 'Unit', 'GMM_Cluster']])
```

#### Printing Execution Time 

```
# Menampilkan waktu eksekusi 
print("\nWaktu Eksekusi K-Means Clustering: %.4f detik" % kmeans_execution_time) 
print("Waktu Eksekusi Gaussian Mixture Model (GMM): %.4f detik" % gmm_execution_time)
```

#### Showing Plot Graph

```
# Menampilkan grafik hasil clustering 
plt.figure(figsize=(10, 4)) 
plt.subplot(1, 2, 1) 
plt.scatter(X['Peringkat'], X['Unit'], c=kmeans_labels) 
plt.scatter(kmeans_cluster_centers[:, 0], kmeans_cluster_centers[:, 1], c='red', marker='^', s=100) 
plt.xlabel('Peringkat')
plt.ylabel('Unit') 
plt.title('K-Means Clustering') 
plt.subplot(1, 2, 2) 
plt.scatter(X['Peringkat'], X['Unit'], c=gmm_labels) 
plt.xlabel('Peringkat') 
plt.ylabel('Unit') 
plt.title('Gaussian Mixture Model (GMM)') 
plt.tight_layout() 
plt.show() 
```

### 📚 References

> [1] Rizky Rahmattullah, Indwiarti, Aniq Atiqi Rohmawati. Clustering Harga Rumah: Perbandingan Model K-Means dan Gaussian Mixture Model. Universitas Telkom. e-Proceeding of Engineering: Vol.10, No.3, June 2023. Page 3441. ISSN: 2355-9365.

> [2] Yuwono, Muhammad J. (2015). Penghitungan Kepadatan Kendaraan Di Jalan Tol Menggunakan Metode Gaussian Mixture Model dan Kalman Filter. Telkom University.

> [3] L. Handayani. (2012). Identifikasi Area Kanker Ovarium pada Citra CT Scan Abdomen Menggunakan Metode Expectation Maximization. UINSUSKA.

>[4] Patel, Eva., & Kushwaha, Dharmender S. (2020). Clustering Cloud Workloads: K-Means vs Gaussian Mixture Model. Elsevier. doi: 10.1016/j.procs.2020.04.017

>[5] Mirzal, Andri. (2020). Statistical Analysis of Microarray Data Clustering using NMF, Spectral Clustering, K-Means, and GMM. IEEE/ACM Transactions on Computational Biology and Bioinformatics. doi: 10.1109/TCBB.2020.3025486

>[6] Nanjundan, S., Sankaran, S., Arjun, C.R., & Paavai Anand, G. (2019). Identifying the number of clusters for K-Means: A hypersphere density-based approach. SRM Institute of Science and Technology.

>[7] Saputra, D.M., Saputra, D., & Oswari, L.D. (2020). Effect of Distance Metrics in Determining K-Value in K-Means Clustering Using Elbow and Silhouette Method. Atlantis Press SARL. doi: 10.2991/aisr.k.200424.051

> [8] Syakur, M.A., Khotimah, B.K., Rochman, E.M.S., & Satoto, B.D. (2018). Integration K-Means Clustering Method and Elbow Method for Identification of the Best Customer Profile Cluster. IOP Conference Series: Materials Science and Engineering, Volume 336, Issue 1.

> [9] Umargono, E., Suseno, J.E., & Gunawan, V.G.S.K. (2020). K-Means Clustering Optimization using the Elbow Method and Early Centroid Determination Based on Mean and Median. Proceedings of the International Conferences on Information System and Technology (CONRIST 2019), pp. 234–240. SCITEPRESS–Science and Technology Publications. doi: 10.5220/0009908402340240

> [10] Dewi, D.A.I.C., & Pramita, D.A.K. (2019). Analisis Perbandingan Metode Elbow dan Silhouette pada Algoritma Clustering K-Medoids dalam Pengelompokan Produksi Kerajinan Bali. Jurnal Matrix, Vol. 9, No. 3, November 2019. doi: 10.31940/matrix.v9i3

> [11] Wirawan, M.F.F., Fahmi, Y.K., & Suprapto, Y.K. (2017). Segmentation and distribution of watershed using K-Modes clustering algorithm and Davies Bouldin Index based on geographic information system (GIS). Proceedings of the 2016 International Seminar on Application of Technology for Information and Communication (ISEMANTIC 2016).

> [12] Aulia Mutiara Hatia Putri. Source: Ministry of Cooperatives, Small and Medium Enterprises via CNBC Indonesia Research, 2022.
