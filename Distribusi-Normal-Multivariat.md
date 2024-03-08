## Pengenalan Distribusi Normal Bivariat
Distribusi normal bivariat adalah distribusi probabilitas dua dimensi yang menggambarkan hubungan antara dua variabel acak yang terdistribusi secara normal. Distribusi ini ditentukan oleh dua parameter: vektor rata-rata (miu) yang menunjukkan pusat distribusi, dan matriks kovarians yang menggambarkan bagaimana dua variabel berfluktuasi bersama-sama.

Secara matematis, distribusi normal bivariat didefinisikan sebagai berikut: \
$`f(x_1,x_2) =\frac{1}{2\pi\sqrt{\sigma_{11}\sigma_{22}(1-\rho^2_{12})}}`$x $`exp(-\frac{1}{2(1-\rho^2_{12})}[[(\frac{x_1-\mu_1}{\sqrt{\sigma_{11}}})^2]+[(\frac{x_2-\mu_2}{\sqrt{\sigma_{22}}})^2]-2\rho_{12}(\frac{x_1-\mu_1}{\sqrt{\sigma_{11}}})(\frac{x_2-\mu_2}{\sqrt{\sigma_{22}}})])`$

Jika dibuat secara multivariat maka secara matematis dapat ditulis menggunakan bantuan matriks:

$f(x,y) = \frac{1}{2\pi \sqrt{\det(\Sigma)}} e^{-\frac{1}{2}(x-\mu)^T \Sigma^{-1} }$

## Kontour Ellips Distribusi Bivariat Normal
Plotting distribusi normal bivariat dapat dilakukan dengan dua metode, yaitu menggunakan grafik 3D dan grafik kontur. Grafik kontur adalah cara untuk menampilkan 3 dimensi dalam plot 2D. Grafik 3D kadang-kadang sulit untuk divisualisasikan dengan baik. Hal ini disebabkan karena untuk memahami gambar 3D dengan baik, kita perlu melihatnya dari beberapa sudut yang berbeda. Ketika kita melihat gambar/plot 3D pada layar komputer, kita melihatnya dari satu sudut tertentu. Grafik kontur hanya menampilkan dua dimensi (misalnya sumbu $x$ dan sumbu $y$). Dimensi ketiga didefinisikan oleh warna. Jika dua titik memiliki warna yang sama dalam grafik kontur, maka mereka memiliki nilai yang sama untuk dimensi ketiga mereka (misalnya jika $z$ adalah dimensi ketiga, maka dua titik memiliki nilai $z$ yang sama). Grafik kontur biasanya disertai dengan legenda yang menghubungkan warna dengan nilai.

Mari kita buat plot untuk distribusi bersama $X_1$ dan $X_2$ yang keduanya terdistribusi normal standar. Kita akan mempertimbangkan tiga kasus: ketika $X_1$ dan $X_2$ tidak berkorelasi, berkorelasi positif (kita menggunakan korelasi 0.7 sebagai contoh), dan berkorelasi negatif (kita menggunakan korelasi -0.7 sebagai contoh).

### Kasus 1: $X_1$, $X_2$ $\sim \mathcal{N}(0,1)$ dengan korelasi 0.

Persamaan untuk korelasi $\rho$ diberikan oleh $\rho = \frac{\sigma_{12}}{\sqrt{\sigma_{11}\sigma_{22}}}$. Oleh karena itu $\sigma_{12} = \rho\sqrt{\sigma_{11}\sigma_{22}}$. Ketika $\rho=0$, $\sigma_{11}=1$ dan $\sigma_{22}=1$, $\sigma_{12}=\rho=0$.

Kita substitusi $\mu_1, \mu_2=0, \sigma_{11}, \sigma_{22}=1$ dan $\sigma_{12}=0$ dalam Persamaan (1) dan dapatkan plot 3D dan plot kontur berikut. Bentuk distribusi normal bivariat ini lagi-lagi mirip dengan lonceng. Distribusi normal multivariat mencapai puncaknya pada ($\mu_1, \mu_2$). Jadi dalam contoh ini, maksimum dicapai pada (0,0). Di sini, karena $X_1$ dan $X_2$ tidak berkorelasi, kontur yang terbentuk adalah lingkaran sempurna.


![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/e1cb99a1-15de-48ab-8b25-b4faed4f6bd5)
![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/1ea8e151-51f0-495d-97a4-2573dcb3141f)

### Kasus 2: $ X_1$ , $X_2$ $\sim\mathcal{N}(0,1)$ dengan korelasi 0.7.

Karena $\rho=0.7$ dan $\sigma_{12}=\rho\sqrt{\sigma_{11}\sigma_{22}}$, maka $\sigma_{12}=0.7$. Dengan memasukkan nilai-nilai mean, varians, dan kovariansi ke dalam Persamaan (1), kita mendapatkan plot berikut. Sekali lagi, kita mendapatkan distribusi bivariat berbentuk lonceng. Karena korelasi antara $X_1$ dan $X_2$ positif, kita mendapatkan kontur berbentuk elips. Ini seperti mengambil kontur lingkaran dari kasus yang tidak berkorelasi dan memanjangkannya sepanjang diagonal $`x_2=x_1`$.

![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/30e1dc0d-8924-4b33-b421-5f4923e591b7)
![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/236b8201-f453-4288-9d32-98bc612e708c)


### Menggambar Kontour Ellips dari Nilai dan Vektor Eigen
- Untuk Normal Bivariat, Kamu bisa mendapatkan ellipse dari persamaan berikut:

$(x-\mu)'\Sigma^{-1}(x-\mu)=c^2$

yang mana $(x1,x2)$ pasangan dengan probabilitas konstan

- Ellips dipanggil sebagai contour dan semua bercenter pada $\mu$

Definisi

- {all $x$ such that $(x-\mu)'\Sigma^{-1}(x-\mu)=c^2$}
-  $(x-\mu)'\Sigma^{-1}(x-\mu) ~ \chi^2$
-  $(x-\mu)'\Sigma^{-1}(x-\mu)\leq c^2=\chi^2_{p}(\alpha)$

Diketahui $x~N_2$

$`\mathbf{\mu} = (5, 10) `$

$\Sigma$=$`\begin{bmatrix}
9 & 16 \\
16 & 64 \\
\end{bmatrix}
`$ dan $\rho=0.667$
dengan 95% probbailitas kontur.

Tentu, berikut adalah kode yang Anda minta:

```python
import numpy as np
import matplotlib.pyplot as plt
from matplotlib.patches import Ellipse
from scipy.stats import chi2

### Mean vector
mu = np.array([5, 10])

### Covariance matrix
covariance_matrix = np.array([[9, 16], [16, 64]])

### Compute eigenvalues and eigenvectors
eigenvalues, eigenvectors = np.linalg.eig(covariance_matrix)
```

Dengan kode di atas, Anda mengimpor NumPy untuk operasi numerik, Matplotlib untuk visualisasi data, dan SciPy untuk statistik. Kemudian, Anda mendefinisikan vektor mean `mu` dan matriks kovarians `covariance_matrix`. Terakhir, Anda menghitung eigenvalues dan eigenvectors dari matriks kovarians menggunakan fungsi `np.linalg.eig()`.

Didapatkan nilai Eigen value dan Eigen vektor sebagai berikut

![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/71e7664d-fae2-4f09-8581-5353196c372d)
![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/4de55cbc-69b5-443e-b1eb-a8435f6be550)

### Mayor Axis

![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/b9626796-7b4b-453c-95bd-f4a956862982)

Berikut adalah kode Python untuk menghitung mayor axis dari elips kontur:

```python
# Menentukan derajat kebebasan (degrees of freedom) dan tingkat signifikansi (alpha)
df = 2  # Contoh: derajat kebebasan
alpha = 0.05  # Contoh: tingkat signifikansi

# Menghitung nilai kritis (critical value)
chi_square = chi2.ppf(1 - alpha, df)

# Menghitung mayor axis
mayor_axis1 = mu + (np.sqrt(chi_square) * np.sqrt(eigenvalues[1]) * np.abs(eigenvectors[1]))
print(mayor_axis1)
mayor_axis2 = mu - (np.sqrt(chi_square) * np.sqrt(eigenvalues[1]) * np.abs(eigenvectors[1]))
print(mayor_axis2)

```

Dalam kode di atas, Anda menggunakan distribusi Chi-squared untuk menghitung nilai kritis untuk tingkat signifikansi tertentu. Kemudian, Anda menggunakan eigenvalues dan eigenvectors yang telah dihitung sebelumnya untuk menghitung mayor axis dari elips kontur.

### Minor Axis
```python
minor_axis1= mu+(np.sqrt(chi_square)*np.sqrt(eigenvalues[0])*(eigenvectors[0]))
print(minor_axis1)
minor_axis2= mu-(np.sqrt(chi_square)*np.sqrt(eigenvalues[0])*(eigenvectors[0]))
print(minor_axis2)
```


Hasil output:

![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/b1d6c776-9701-4d31-a737-c987b171e005)


### Menggambar Kontour 95%

```python
# Buat plot dan tambahkan ellips kontur
fig, ax = plt.subplots()
ellipse = Ellipse(xy=mu, width=np.sqrt(chi_square * eigenvalues[1]) * 2,
                  height=np.sqrt(chi_square * eigenvalues[0]) * 2,
                  angle=np.rad2deg(np.arccos(eigenvectors[1, 0])), edgecolor='r', fc='None')
ax.add_patch(ellipse)

# Tambahkan titik-titik Mayor Axis 1 dan 2
plt.plot([mu[0], mayor_axis1[0]], [mu[1], mayor_axis1[1]], 'bo-')
plt.plot([mu[0], mayor_axis2[0]], [mu[1], mayor_axis2[1]], 'bo-')

# Tambahkan titik-titik Minor Axis 1 dan 2
plt.plot([mu[0], minor_axis1[0]], [mu[1], minor_axis1[1]], 'bo-')
plt.plot([mu[0], minor_axis2[0]], [mu[1], minor_axis2[1]], 'bo-')


# Atur batas sumbu
plt.xlim(-15, 20 )
plt.ylim(-20, 35)

# Tampilkan plot
plt.gca().set_aspect('equal', adjustable='box')
plt.show()

```

![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/7ce6a2ef-67f2-4ce4-811f-375f21d70402)


### 3D Kontour Bivariat Normal

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Definisikan vektor miu dan matriks varians-kovarians (contoh)
miu = np.array([5, 10])  # titik pusat
cov_matrix = np.array([[9, 16], [16, 64]])  # matriks varians-kovarians

# Hitung nilai eigen dan vektor eigen dari matriks varians-kovarians
eigenvalues, eigenvectors = np.linalg.eig(cov_matrix)

# Buat data titik untuk plot
x = np.linspace(-25, 35, 100)
y = np.linspace(-25, 35, 100)
X, Y = np.meshgrid(x, y)
Z = np.zeros_like(X)

# Hitung nilai Z (tinggi) untuk setiap titik X, Y
for i in range(X.shape[0]):
    for j in range(X.shape[1]):
        point = np.array([X[i, j], Y[i, j]])
        Z[i, j] = np.exp(-0.5 * np.dot((point - miu).T, np.dot(np.linalg.inv(cov_matrix), point - miu)))

# Plot 3D
fig = plt.figure()
ax = fig.add_subplot(111, projection='3d')
ax.plot_surface(X, Y, Z, cmap='viridis')

# Atur label sumbu
ax.set_xlabel('X1')
ax.set_ylabel('X2')
ax.set_zlabel('f(x1,x2)')

# Tampilkan plot
plt.show()

```
![image](https://github.com/regitapermata30/Analisis-Multivariat/assets/46920825/03a7ac51-fae0-4b73-9d2b-15e421f05244)

