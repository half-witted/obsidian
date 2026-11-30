## Pendahuluan
### Pengertian
- <mark style="background:#d4b106">Vektor:</mark> besaran yg memiliki <mark style="background:#d4b106">magnitude, arah.</mark>
- <mark style="background:#d4b106">Skalar:</mark> besaran yg hanya memiliki <mark style="background:#d4b106">magnitude.</mark>
### Menentukan Vektor
| <center>No</center> | <center>Kondisi</center>                                                | <center>Rumus</center>                                          |
| ------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------- |
| <center>1</center>  | 2 titik $A(x_{A},y_{A})$ dan $B(x_{B},y_{B})$                           | $\vec{AB}=\begin{bmatrix}x_{B}-x_{A}\\y_{B}-y_{A}\end{bmatrix}$ |
| <Center>2</center>  | Vektor berlawanan                                                       | $\vec{AB}=-\vec{BA}$                                            |
| <center>3</center>  | $p$ membagi $AB$<br>- Perbandingan $AP:PB=m:n$<br>- Posisi $A=a$, $B=b$ | $\displaystyle\vec{p}=\frac{n \vec{a}+m \vec{b}}{m+n}$          |
### Panjang Vektor (Magnitude)
| <center>Kondisi</center> | <center>Rumus</center>                    |
| ------------------------ | ----------------------------------------- |
| 2 dimensi                | $\vert\vec{a}\vert=\sqrt{ x^2+y^2 }$      |
| 3 dimensi                | $\vert\vec{a}\vert=\sqrt{ x^2+y^2+z^2 }$  |
| Reverse                  | $\vert \vec{AB}\vert=\vert \vec{BA}\vert$ |
## Paralel dan Kolinear
- 2 vektor <mark style="background:#40a9ff">paralel</mark> jika $\to \vec{a}=k \vec{b}$
- 2 atau lebih vektor <mark style="background:#40a9ff">kolinear</mark> jika terletak pd <mark style="background:#40a9ff">1 garis lurus.</mark> Utk memeriksa, vektor2 yg dibentuk dr <mark style="background:#40a9ff">titik2</mark> tsb harus <mark style="background:#40a9ff">paralel.</mark>
- Jika P, Q, dan R kolinear serta Q berada di antara P dan R $\to \vec{PR}=\vec{PQ}+\vec{QR}$
- Jika magnitude $PQ:QR=m:n$, maka panjang $PR=(m+n)$ bagian
## Vektor Satuan (Unit)
Memiliki magnitude 1, menunjukkan arah suatu vektor
$\displaystyle \hat{v}=\frac{1}{\vert \vec{v}\vert}\vec{v}$
## Dot Product dan Sudut
| <center>Rumus</center>                           | <center>Perumusan</center>                                        |
| ------------------------------------------------ | ----------------------------------------------------------------- |
| Dot product                                      | $\vec{a}*\vec{b}=a_{1}b_{1}+a_{2}b_{2}+\dots+a_{n}b_{n}$          |
| Dot product dgn sudut antar vektor               | $\vec{a}*\vec{b}=\vert \vec{a}\vert\vert \vec{b}\vert \cos\theta$ |
| Dot product 2 vektor tegak lurus (perpendicular) | $\vec{a}*\vec{b}=0$                                               |
Jika dot product <mark style="background:#40a9ff">positif</mark> $\to$ sudut <mark style="background:#40a9ff">lancip,</mark> <mark style="background:#40a9ff">negatif</mark> $\to$ <mark style="background:#40a9ff">tumpul,</mark> <mark style="background:#40a9ff">nol</mark> $\to{90}^{\circ}$
## Proyeksi
|                             | <center>Proyeksi skalar</center>                                                                                                                                                                              | <center>Vektor satuan (unit)</center>                      | <center>Proyeksi vektor</center>                                                       |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Penjelasan**              | Seberapa panjang                                                                                                                                                                                              | Arahnya ke mana                                            | Seberapa panjang + arahnya ke mana                                                     |
| **Rumus**<br>**(a pada b)** | $\displaystyle comp_{\vec{b}}\vec{a} = \frac{\vec{a} * \vec{b}}{\vert\vec{b}\vert}$<br>Jika diminta panjang $\displaystyle \to comp_{\vec{b}}\vec{a} = \frac{\vert\vec{a} * \vec{b}\vert}{\vert\vec{b}\vert}$ | $\displaystyle\hat{v}=\frac{1}{\vert \vec{v}\vert}\vec{v}$ | $\displaystyle proj_{\vec{b}}\vec{a} = \frac{\vec{a} * \vec{b}}{\|\vec{b}\|^2}\vec{b}$ |
## Panjang Resultan 2 Vektor
| <center>Rumus</center> | <center>Perumusan</center>                                                                                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Penjumlahan            | $\vert \vec{a}+\vec{b}\vert=\sqrt{ \vert \vec{a}\vert^2+\vert \vec{b}\vert^2+2\vert \vec{a}\vert\vert \vec{b}\vert\cos\theta }$ |
| Pengurangan            | $\vert \vec{a}-\vec{b}\vert=\sqrt{ \vert \vec{a}\vert^2+\vert \vec{b}\vert^2-2\vert \vec{a}\vert\vert \vec{b}\vert\cos\theta }$ |
## Cross Product
Menghasilkan vektor <mark style="background:#40a9ff">tegak lurus trhdp 2 vektor asal.</mark>

| <center>Rumus</center>                            | <center>Perumusan</center>                                                                                                                                                                                                     |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| $A(a_{1},a_{2},a_{3})$ dan $B(b_{1},b_{2},b_{3})$ | ${ \vec a\times\vec b= \begin{vmatrix} i&j&k\\ a_1&a_2&a_3\\ b_1&b_2&b_3 \end{vmatrix} }$<br>Pola tanda $\to +,-,+$<br>$i=$ selain 1st baris, 1st kolom<br>$j=$ selain 1st baris, 2nd kolom<br>$k=$ selain 1st baris 3rd kolom |
| Sifat penting                                     | $\vec{a}\times \vec{b}=-(\vec{b}\times \vec{a})$<br>$\vert \vec{a}\times \vec{b}\vert=\vert \vec{a}\vert\vert \vec{b}\vert\sin\theta$                                                                                          |
| 2 vektor sejajar                                  | $\vec{a}\|\vec{b}\to\ \vec{a}\times \vec{b}=0$                                                                                                                                                                                 |
