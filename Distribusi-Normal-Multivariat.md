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


