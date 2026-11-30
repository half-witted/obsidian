## Limit Tak Hingga
### Bentuk Pecahan
| <center>Kondisi derajat tertinggi</center> | <center>Hasil</center>                                             |
| ------------------------------------------ | ------------------------------------------------------------------ |
| Pembilang $>$ penyebut                     | $\displaystyle \lim_{ x \to \infty } \frac{x^3}{x^2}=\infty$       |
| Pembilang $=$ penyebut                     | $\displaystyle\lim_{ x \to \infty } \frac{3x^2}{2x^2}=\frac{3}{2}$ |
| Pembilang $<$ penyebut                     | $\displaystyle \lim_{ x \to \infty } \frac{x^2}{x^3}=0$            |
### Bentuk Akar
$\sqrt{ ax^2+bx+c }-\sqrt{ px^2+qx+r }$

| <center>Kondisi</center> | <center>Hasil</center>                  |
| ------------------------ | --------------------------------------- |
| $a>p$                    | $\infty$                                |
| $a=p$                    | $\displaystyle \frac{b-q}{2\sqrt{ a }}$ |
| $a<p$                    | $-\infty$                               |
### Bentuk Trigonometri
#### Langkah-langkah:
1. Permisalan $\displaystyle\frac{1}{x}=a\to x=\frac{1}{a}$
2. Ganti $\displaystyle\lim_{ x \to \infty }\to \lim_{ a \to 0 }$
3. Lanjut limit fungsi trigonometri
#### Sifat dan Teorema
- Sifat
	- $\displaystyle\lim_{ x \to \infty } x\sin\frac{a}{x}=a$
	- $\displaystyle\lim_{ x \to \infty }x\tan \frac{a}{x}=a$
	- $\displaystyle\lim_{ x \to \infty }x^2\left( 1-\cos \frac{a}{x} \right)=\frac{a^2}{2}$
	- $\displaystyle\lim_{ x \to \infty }\cos \frac{a}{x}=1$
- Teorema apit
	$\displaystyle0\leq \frac{\sin ax}{x},\frac{\cos ax}{x}\leq 0$
## Limit Trigonometri
### Sifat Dasar
Jika bentuk subs fungsi jd gk tentu $\to \frac{0}{0}, \frac{A}{0}$
#### Koefisien
| <center>Koefisien sama</center>           | <center>Koefisien beda</center>                       |
| ----------------------------------------- | ----------------------------------------------------- |
| $\lim_{ x \to 0 }\frac{\sin x}{x} = 1$    | $\lim_{ x \to 0 }\frac{\sin ax}{bx}=\frac{a}{b}$      |
| $\lim_{ x \to 0 }\frac{x}{\sin x}=1$      | $\lim_{ x \to 0 }\frac{ax}{\sin bx}=\frac{a}{b}$      |
| $\lim_{ x \to 0 }\frac{\tan x}{x}=1$      | $\lim_{ x \to 0 }\frac{\tan ax}{bx}=\frac{a}{b}$      |
| $\lim_{ x \to 0 }\frac{x}{\tan x}=1$      | $\lim_{ x \to 0 }\frac{ax}{\tan bx}=\frac{a}{b}$      |
| $\lim_{ x \to 0 }\frac{\sin x}{\tan x}=1$ | $\lim_{ x \to 0 }\frac{\sin ax}{\tan bx}=\frac{a}{b}$ |
| $\lim_{ x \to 0 }\frac{\tan x}{\sin x}=1$ | $\lim_{ x \to 0 }\frac{\tan ax}{\sin bx}=\frac{a}{b}$ |
| $\lim_{ x \to 0 }\frac{\sin x}{\sin x}=1$ | $\lim_{ x \to 0 }\frac{\sin ax}{\sin bx}=\frac{a}{b}$ |
| $\lim_{ x \to 0 }\frac{\tan x}{\tan x}=1$ | $\lim_{ x \to 0 }\frac{\tan ax}{\tan bx}=\frac{a}{b}$ |
#### Lain
| $\lim_{ x \to 0 }\sin ax=0$ | $\lim_{ x \to 0 }\tan ax=0$ | $\lim_{ x \to 0 }\cos ax=1$ |
| --------------------------- | --------------------------- | --------------------------- |
### Memuat Cosinus
Jika saat disubs cosinus yg menyebabkan bentuk tk tentu $\to$ ubah pake rumus trigonometri
### Rumus Trigonometri
#### Identitas
- Dasar
	- $\sin^2x+\cos^2x=1$
	- $1+\tan^2x=\sec^2x$
	- $1+\cot^2x=\csc^2x$
- Perbandingan
	- $\displaystyle\cot x=\frac{1}{\tan x}$
	- $\displaystyle\sec x=\frac{1}{\cos x}$
	- $\displaystyle\csc x=\frac{1}{\sin x}$
#### Sudut Rangkap
- $\sin 2x=2\sin x\cos x$
- $\displaystyle\cos ax=1-2\sin^2 \frac{a}{2}x$
- $\displaystyle\cos ax=\cos^2 \frac{a}{2}x-\sin^2 \frac{a}{2}x$
- $\displaystyle\cos ax=2\cos^2 \left( \frac{ax}{2} \right)-1$
#### Cosinus
-  $\displaystyle\cos A+\cos B=2\sin\frac{A+B}{2}\sin\frac{A-B}{2}$
- $\displaystyle\cos A-\cos B=-2\sin\frac{A+B}{2}\sin\frac{A-B}{2}$