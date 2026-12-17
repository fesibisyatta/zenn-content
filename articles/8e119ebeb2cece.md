---
title: "標準 ベイズ統計学 第3章 演習問題 解答例"
emoji: "🌏"
type: "idea"
topics:
  - "ベイズ統計学"
published: true
published_at: "2026-04-04 16:18"
---

https://zenn.dev/honwakasan/articles/e149866170f3f0 の第3章の解答例です.

## 演習問題 3.1

### (a)
$Y_i \sim Bin(1, \theta)$ とする. 仮定より, 条件付き独立性が成り立っているので次のように変形できる.

$$
\begin{aligned}
P(Y_1 = y_1, \cdots, Y_{100} = y_{100} \mid \ \theta) &= \prod_{i= 1}^{100} P(Y_i = y_i \mid \ \theta) \\

&= \prod_{i= 1}^{100} \theta^{y_i} (1 - \theta)^{1 - y_i} \\

&= \theta^{\sum_{i = 1}^n y_i} (1 - \theta)^{n - \sum_{i = 1}^n y_i} 

\end{aligned}
$$

である. また, $Y_i \sim Bin(1, \theta)$ なので, $\ \sum_{i=1}^n Y_i \sim Bin(100, \theta)$ である. 故に

$$
P \left( \sum_{i=1}^{100} Y_i = y \mid \theta \right) = {}_{100}C_y \theta^y (1 - \theta)^{100 - y}  $$

である.

### (b)
以下のコードにより, 二項分布を出力する.
```python
import numpy as np
import pandas as pd
import japanize_matplotlib
import matplotlib.pyplot as plt
import seaborn as sns
import math

plt.style.use("ggplot")

# 二項分布の確率関数
def binom_dist(theta, n, y):
    return math.comb(n, y) * (theta**y) * ((1 - theta)**(n - y))

# θ = 0 ~ 1 を 0.1刻みで生成
theta_vals = np.arange(0, 1.01, 0.1)

# 値を計算
y_vals = [binom_dist(theta, 100, 57) for theta in theta_vals]

# 棒グラフ
plt.style.use("ggplot")
plt.bar(theta_vals, y_vals, width=0.08)  # 幅を少し狭くすると見やすい

plt.xlabel(r"$\theta$")
plt.ylabel("確率")
plt.title(r"各 $\theta$ ごとの二項分布の確率関数 $(n=100, y=57)$")
plt.savefig("3-1-a.png")
plt.show()
```
以下の描画結果を得る. 
![](https://storage.googleapis.com/zenn-user-upload/2f068f92e853-20260404.png)

### (c)
事後分布を求める. $P(\theta)$ が一定であることを考慮すると

$$
\begin{aligned}
P \left(\theta\ \middle |\ \sum_{i = 1}^n Y_i = y \right) 

&= \frac{P \left(\sum_{i = 1}^n Y_i = y \ \middle |\ \theta\  \right) P(\theta)}{ P \left(\sum_{i = 1}^n Y_i = y  \right) } \\

&= \frac{P \left(\sum_{i = 1}^n Y_i = y \ \middle |\ \theta\  \right) P(\theta)}{ \sum_{\theta} P \left(\sum_{i = 1}^n Y_i = y  \mid \theta \right) P(\theta)} \\

&= \frac{P \left(\sum_{i = 1}^n Y_i = y \ \middle |\ \theta\  \right)}{ \sum_{\theta} P \left(\sum_{i = 1}^n Y_i = y  \mid \theta \right) } \\
\end{aligned}
$$

となる. $\ y = 57, n = 100, \theta \in \{ 0, 0.1, 0.2, \ldots, 1.0\}$ として, 事後分布の値およびその描画結果は以下のコードで出力できる.
```python
# 二項分布の確率関数
def binom_dist(theta, n, y):
    return math.comb(n, y) * (theta**y) * ((1 - theta)**(n - y))

# θ = 0 ~ 1 を 0.1刻みで生成
theta_vals = np.arange(0, 1.01, 0.1)

# 値を計算
y_vals = [binom_dist(theta, 100, 57) for theta in theta_vals]

# 分母
bunbo = sum(y_vals)

# 棒グラフ
plt.style.use("ggplot")
plt.bar(theta_vals, y_vals/bunbo, width=0.08)  # 幅を少し狭くすると見やすい

plt.xlabel(r"$\theta$")
plt.ylabel("確率")
plt.title(r"各 $\theta$ ごとの二項分布の確率関数 $(n=100, y=57)$")
plt.savefig("3-1-c.png")
plt.show()
```

![](https://storage.googleapis.com/zenn-user-upload/dbb7cce01364-20260404.png)

また, 以下のコードにより各 $\theta$ ごとの値も手に入る.

```python
pd.DataFrame(
    {
        r"$\theta$":theta_vals,
        r"P($\theta \mid \sum_{i = 1}^{100} Y_i = 57$)":y_vals/bunbo
    }
)
```

| index | $θ$   | $P(θ \mid Σ_{i=1}^{100} Y_i = 57)$ |
|------:|-----|-----------------------------|
| 0     | 0.0 | 0.000000e+00               |
| 1     | 0.1 | 4.153701e-30               |
| 2     | 0.2 | 3.780824e-15               |
| 3     | 0.3 | 1.321705e-07               |
| 4     | 0.4 | 2.311695e-03               |
| 5     | 0.5 | 3.040939e-01               |
| 6     | 0.6 | 6.748515e-01               |
| 7     | 0.7 | 1.874172e-02               |
| 8     | 0.8 | 1.014907e-06               |
| 9     | 0.9 | 9.502335e-17               |
| 10    | 1.0 | 0.000000e+00               |

### (d)
$P(\theta) = 1$ より

$$
\begin{aligned}
P(\theta) P \left(\sum_{i = 1}^{100} Y_i = 57 \ \middle |\ \theta\  \right) 

&=  P \left(\sum_{i = 1}^{100} Y_i = 57 \ \middle |\ \theta\  \right) \\

&= {}_{100} C_{57} \theta^{57} (1 - \theta)^{43} 
\end{aligned}
$$

である. これを任意の $\theta \in [0, 1]$ に対して描画する.

```python
# θ = 0 ~ 1 を 0.0001刻みで生成
theta_vals = np.arange(0, 1.01, 0.0001)

# 値を計算
y_vals = [binom_dist(theta, 100, 57) for theta in theta_vals]

# 棒グラフ
plt.style.use("ggplot")
plt.plot(theta_vals, y_vals)  # 幅を少し狭くすると見やすい

plt.xlabel(r"$\theta$")
plt.ylabel("確率")
plt.title(r"各 $\theta$ ごとの二項分布の確率関数 $(n=100, y=57)$")
plt.savefig("3-1-d.png")
plt.show()
```
描画結果は以下である.
![](https://storage.googleapis.com/zenn-user-upload/82f8534c8d84-20260404.png)

### (e)
以下のコードで, 事後分布を可視化する.
```python
theta_vals = np.arange(0, 1.01, 0.0001)

# 値を計算
y_vals = [beta.pdf(theta, 58, 44) for theta in theta_vals]

# 棒グラフ
plt.style.use("ggplot")
plt.plot(theta_vals, y_vals)

plt.xlabel(r"$\theta$")
plt.ylabel("確率")
plt.title(r"事後分布の密度関数 $(\alpha=58, \beta=44)$")
plt.savefig("3-1-e.png")
plt.show()
```
![](https://storage.googleapis.com/zenn-user-upload/858f49783ac2-20260404.png)

## 演習問題3.2
### (a)
以下で描画用の関数を作成しておく.
```python
import numpy as np
import pandas as pd
from scipy.stats import beta
from scipy.stats import binom
import matplotlib.pyplot as plt

plt.style.use("ggplot")

def subplots_distribution(ax, x, y, title):

    ax.plot(x, y)
    ax.set_xlabel(r"$\theta$")
    ax.set_ylabel("CDF")
    ax.set_title(title)
    ax.grid(True)
```
パラメータは以下.
```python
# パラメータ
a = 2 
b = 8 
n = 43 # 投獄された人数
y = 15 # 再犯者数
```
$p(\theta),\, p(y \mid \theta),\, p(\theta \mid y)$ を以下で描画する.
```python
fig, axes = plt.subplots(1, 3, figsize=(15, 4))

x = np.linspace(0, 1, 200)
title = fr"$p(\theta)$ (a={a}, b={b})"
cdf = beta.pdf(x, a, b)
subplots_distribution(axes[0], x, cdf, title)

p = np.linspace(0, 1, 500)
cdf = binom.pmf(y, n, p)
title = fr"$p(y \mid \theta)$ (n = {n}, y={y})" 
subplots_distribution(axes[1], p, cdf, title)

title = fr"$p(\theta \mid y)$ (a = {a}, b = {b}, n = {n}, y = {y})"
cdf = beta.pdf(x, y + a, n - y + b)
subplots_distribution(axes[2], x, cdf, title)

plt.tight_layout()
plt.show()
```
![](https://storage.googleapis.com/zenn-user-upload/118691adc6d1-20260417.png)

事後期待値, 事後モード, 事後標準偏差は以下で算出する.
```python
E_post = (a + y) / (a + b + n)
mode_post = (a + y - 1) / (a + b + n - 2)
std_var= np.sqrt((E_post * (1 - E_post)) / (a + b + n + 1))

print("事後期待値 : ", E_post)
print("事後モード : ", mode_post)
print("事後標準偏差 : ", float(std_var))
print("95%ベイズ信用区間：", beta.ppf(np.array([0.025, 0.975]), a + y, b + n - y))
```
結果は以下. 
```python
事後期待値 :  0.32075471698113206
事後モード :  0.3137254901960784
事後標準偏差 :  0.0635188989834093
95%ベイズ信用区間： [0.20329779 0.45102398]
```

### (b)
$a = 8,\, b = 2$ の時の結果は以下で出力する.
```python
# パラメータ
a = 8
b = 2
n = 43
y = 15

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

x = np.linspace(0, 1, 200)
title = fr"$p(\theta)$ (a={a}, b={b})"
cdf = beta.pdf(x, a, b)
subplots_distribution(axes[0], x, cdf, title)

p = np.linspace(0, 1, 500)
cdf = binom.pmf(y, n, p)
title = fr"$p(y \mid \theta)$ (n = {n}, y={y})" 
subplots_distribution(axes[1], p, cdf, title)

title = fr"$p(\theta \mid y)$ (a = {a}, b = {b}, n = {n}, y = {y})"
cdf = beta.pdf(x, y + a, n - y + b)
subplots_distribution(axes[2], x, cdf, title)

plt.tight_layout()
plt.show()
```
![](https://storage.googleapis.com/zenn-user-upload/75a254bd7561-20260417.png)

統計量の算出は以下.
```python
E_post = (a + y) / (a + b + n)
mode_post = (a + y - 1) / (a + b + n - 2)
std_var= np.sqrt((E_post * (1 - E_post)) / (a + b + n + 1))

print("事後期待値 : ", E_post)
print("事後モード : ", mode_post)
print("事後標準偏差 : ", float(std_var))
print("95%ベイズ信用区間：", beta.ppf(np.array([0.025, 0.975]), a + y, b + n - y))
```

```python
事後期待値 :  0.4339622641509434
事後モード :  0.43137254901960786
事後標準偏差 :  0.06744531631926798
95%ベイズ信用区間： [0.30469562 0.5679528 ]
```

### (c)
```python
x = np.linspace(0, 1, 200)

a = 2; b = 8
title_2_8 = fr"$p(\theta)$ (a={a}, b={b})"
cdf_2_8 = beta.pdf(x, a, b)

a = 8; b = 2
title_8_2 = fr"$p(\theta)$ (a={a}, b={b})"
cdf_8_2= beta.pdf(x, a, b)

title = fr"$p(\theta)$, mixture beta(2, 8) and beta(8, 2)"
```

(a), (b) はともに, $\theta = 0.4$ くらいのところで山がある. 一方, 下記の一番右の画像を見ると, `0.1` ~ `0.2` のところと, `0.8` ~ `0.9` のところに山がある. これは, 再犯率には, 低い場合と高い場合で二極化していることを意味している. 
![](https://storage.googleapis.com/zenn-user-upload/37d1f8a43e46-20260417.png)

### (d)
#### (1)

$p(\theta)\, p(y \mid \theta)$ を求めると

$$
\begin{aligned}
p(\theta) p(y \mid \theta)
 
 &= \frac{1}{4} \frac{\Gamma(10)}{\Gamma(2)\Gamma(8)} (3 \theta(1 - \theta)^7 + \theta^7 (1 - \theta))\, \cdot \, {}_{43}C_{15} \theta^{15} (1 - \theta)^{43 - 15} \\

 &= \frac{1}{4} \frac{\Gamma(10)}{\Gamma(2)\Gamma(8)} \frac{\Gamma(44)}{\Gamma(16)\Gamma(29)} \left(3 \theta(1 - \theta)^7 + \theta^7 (1 - \theta) \right)\, \cdot \, \theta^{15} (1 - \theta)^{28}  \\

 &= \frac{1}{4} \frac{\Gamma(10)}{\Gamma(2)\Gamma(8)} \frac{\Gamma(44)}{\Gamma(16)\Gamma(29)} \left(3 \theta^{16} (1 - \theta)^{35} + \theta^{22} (1 - \theta)^{29} \right)
\end{aligned}
$$

となる. 

さらに, 事後分布 $p(\theta \mid y)$ を求めることを考える. 混合事前分布 $p(\theta)$ が

$$
p(\theta) = \frac{1}{4}\frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}\left(3\theta(1- \theta)^7 + \theta^7 (1- \theta) \right)
$$

であり, 反応変数の分布 $p(y \mid \theta)$ は

$$
p(y \mid \theta) = \frac{\Gamma(44)}{\Gamma(16)\Gamma(29)} \theta^{15}(1- \theta)^{28}
$$

である. 

$$
\begin{aligned}
\int_0^1 \theta^{16}(1 - \theta)^{35} d\theta = \frac{\Gamma(17)\Gamma(36)}{\Gamma(53)}, \quad
\int_0^1 \theta^{22}(1 - \theta)^{29} d\theta = \frac{\Gamma(23)\Gamma(30)}{\Gamma(53)}
\end{aligned}
$$

なので

$$
\begin{aligned}
\int_0^1p(y\mid\theta) p(\theta) d\theta 

    &= \frac{3}{4}\frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}\frac{\Gamma(36)\Gamma(17)}{\Gamma(53)} + \frac{1}{4}\frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}\frac{\Gamma(23)\Gamma(30)}{\Gamma(53)}
\end{aligned}
$$

を得る. 

$$
\begin{aligned}
p(y\mid\theta) p(\theta)

    &= \frac{1}{4}\frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}\frac{\Gamma(44)}{\Gamma(16)\Gamma(29)} 
    \left( 3\theta(1 - \theta)^7 + \theta (1 - \theta)^7 \right)\theta^{15}(1 - \theta)^{28}
\end{aligned}
$$

であるので, 事後分布 $p(\theta \mid y)$ は

$$
\begin{aligned}
p(\theta \mid y) 

    &= \frac{p(y\mid\theta) p(\theta)}{
\int_0^1p(y\mid\theta) p(\theta) d\theta} \\

    &= \frac{\displaystyle\frac{1}{4}\frac{\Gamma(44)}{\Gamma(16)\Gamma(29)} \left(3\theta^{16}(1- \theta)^{35} + \theta^{22}(1- \theta)^{29} \right)}{\displaystyle\frac{3}{4}\frac{\Gamma(36)\Gamma(17)}{\Gamma(53)} + \frac{1}{4}\frac{\Gamma(23)\Gamma(30)}{\Gamma(53)}}
\end{aligned}
$$

となる.

#### (2)
$(1)$ より, 第一項が $Beta(17, 36)$ に従い, 第二項が $Beta(23, 30)$ に従う.

#### (3)
pythonで, $(1)$ の関数 $p(\theta)\, p(y \mid \theta)$ を描画するコードは以下.
```python
from scipy.special import gammaln

# θの範囲
theta = np.linspace(0, 1, 500)

# 定数部分（logで計算）
log_const = (
    np.log(1/4)
    + gammaln(10) - gammaln(2) - gammaln(8)
    + gammaln(44) - gammaln(16) - gammaln(29)
)

const = np.exp(log_const)

# 関数本体
y = const * (
    3 * theta**16 * (1 - theta)**35
    + theta**22 * (1 - theta)**29
)

# プロット
plt.figure()
plt.plot(theta, y)
plt.xlabel(r"$\theta$")
plt.ylabel(r"$p(\theta)\, p(y \mid \theta)$")
plt.title(r"$p(\theta)\, p(y \mid \theta)$")
plt.grid(True)
plt.show()
```
出力結果は以下である. 
![](https://storage.googleapis.com/zenn-user-upload/a3cffc74adde-20260417.png)

## 演習問題3.3
### (a)
#### 事後分布
一般に $i = 1,\dots, m$ に対し

$$
\begin{aligned}
\theta &\sim gamma(a,\, b) \\
y_i \mid \theta &\sim Po(\theta)
\end{aligned}
$$

のとき $\theta$ の事後分布 $\theta \mid y_1, \dots, y_m$ は, 条件付き独立性を用いることで

$$
\begin{aligned}
P(\theta \mid y_{1}, \dots, y_{m}) &\propto P(y_{1}, \dots, y_{m} \mid \theta) P (\theta) \\

 &= \left(\prod_{i = 1}^m P(y_{i} \mid \theta) \right) P(\theta) \\

 &= \left(\prod_{i = 1}^m \frac{\theta^{y_{i}}}{y_{i} !}e^{-\theta} \right) \frac{b^{a}}{\Gamma(a)} \theta^{a-1} e^{-b \theta} \\

 &\propto \theta_A^{\sum_{i = 1}^m y_{i}} e^{-m \theta} \theta^{a-1} e^{-b\, \theta} \\

 &= \theta^{\sum_{i = 1}^m y_{i} + a - 1} e^{-(m + b)\, \theta}

\end{aligned}
$$

となる. 従って

$$
\theta \mid y_{1}, \dots, y_{m} \sim gamma \left(\sum_{i = 1}^m y_{i} + a,\, m + b \right)
$$

という事後分布を得る. これを $\theta_A$ や $\theta_B$ の条件に当てはめていけば良い. 問題文より

$$\sum_{i = 1}^m y_{Ai} = 117,\quad m = 10,\quad \theta_A \sim gamma(120, 10) $$

なので

$$
\theta_A \mid y_{A1}, \dots, y_{Am} \sim gamma(237, 20)
$$

である. 同様にして, $\theta_B$ について, 問題文より, 

$$\sum_{i = 1}^n y_{Bi} = 113,\quad n = 13,\quad \theta_B \sim gamma(12, 1) $$

であるので, 事後分布は

$$
\theta_B \mid y_{B1}, \dots, y_{Bm} \sim gamma(125, 14)
$$

となる.

#### 事後平均
$\theta \sim gamma(a, b)$ のときの期待値は

$$
E[\theta] = \frac{a}{b}
$$

だったことを思い出すと

$$
\theta_A \mid y_{A1}, \dots, y_{Am} \sim gamma(237, 20), \quad \theta_B \mid y_{B1}, \dots, y_{Bm} \sim gamma(125, 14)
$$

なので

$$
E[\theta_A] = \frac{237}{20}, \quad E[\theta_B] = \frac{125}{14}
$$

である.

#### 事後分散
$\theta \sim \operatorname{gamma}(a, b)$ のときの分散は

$$
Var(\theta) = \frac{a}{b^2}
$$

だったことを思い出すと

$$
\theta_A \mid y_{A1}, \dots, y_{Am} \sim \operatorname{gamma}(237, 20), \quad \theta_B \mid y_{B1}, \dots, y_{Bm} \sim \operatorname{gamma}(125, 14)
$$

なので

$$
Var(\theta_A) = \frac{237}{400}, \quad Var(\theta_B) = \frac{125}{196}
$$

である.

#### 事後モード
$\theta \sim gamma(a, b)$ のときのmodeは

$$
\operatorname{mode}(\theta) =
\begin{cases}
\dfrac{a - 1}{b} & (a > 1), \\
0                & (a \le 1).
\end{cases}
$$

だったことを思い出すと

$$
\theta_A \mid y_{A1}, \dots, y_{Am} \sim gamma(237, 20), \quad \theta_B \mid y_{B1}, \dots, y_{Bm} \sim gamma(125, 14)
$$

なので

$$
mode (\theta_A) = \frac{59}{5}, \quad mode(\theta_B) = \frac{63}{7}
$$

である.

#### 分位点に基づく95%信用区間
事後分布の $100(1-\alpha)$%信用区間を求めるには

$$
\begin{aligned}
P(\theta < \theta_{\alpha/2} \mid Y = y) &= \alpha / 2 \\
P(\theta > \theta_{1 -\alpha/2} \mid Y = y) &= \alpha / 2 \\
\theta_{\alpha/2} &< \theta_{1-\alpha/2}
\end{aligned}
$$

を満たす $\theta_{\alpha / 2},\, \theta_{1 -\alpha / 2}$ を求めれば良い. 

$\theta_A \mid y_{A1}, \dots, y_{Am} \sim gamma(237, 20)$ より, Pythonで以下のようにして求める.

```python
from scipy.stats import gamma

#　事後分布のパラメータ 
a = 237; b = 20

# 分位点を求める関数, scaleは1/bする.
lower = gamma.ppf(0.025, a=a, scale=1/b)
upper = gamma.ppf(1-0.025, a=a, scale=1/b)
print([float(lower), float(upper)])
```
以下の結果を得る. 
```python
[10.389238190941795, 13.405448325642006]
```

$\theta_B \mid y_{B1}, \dots, y_{Bn} \sim gamma(125, 14)$ より, Pythonで以下のようにして求める.

```python
from scipy.stats import gamma

#　事後分布のパラメータ 
a = 237; b = 20

# 分位点を求める関数, scaleは1/bする.
lower = gamma.ppf(0.025, a=a, scale=1/b)
upper = gamma.ppf(1-0.025, a=a, scale=1/b)
print([float(lower), float(upper)])
```
以下の結果を得る. 
```python
[7.432064219464302, 10.560308149242363]
```

### (b)
問題文および (a)より

$$
\theta_B \sim gamma(12n_0 + 113,\, n_0 + 13)
$$

であり, 事後期待値は

$$
\begin{aligned}
E[\theta_B \mid y_{B1}, \dots, y_{Bn}] &= \frac{12n_0 + 113}{n_0 + 13}
\end{aligned}
$$

である. (a)の結果を用いると

$$
\begin{aligned}
E[\theta_A \mid y_{A1}, \dots, y_{Am}] =  E[\theta_B \mid y_{B1}, \dots, y_{Bn}] &\Leftrightarrow \frac{12n_0 + 113}{n_0 + 13} = \frac{237}{20}\\ 

 &\Leftrightarrow n_0 = \frac{821}{3} \approx 273.666\dots
\end{aligned}
$$

となる. $n_0 = 273$ および $n_0 = 274$ のとき

$$
\begin{aligned}
E[\theta_A \mid y_{A1}, \dots, y_{Am}] - E[\theta_B \mid y_{B1}, \dots, y_{Bn}] &= -0.00034965 \dots \\

E[\theta_A \mid y_{A1}, \dots, y_{Am}] - E[\theta_B \mid y_{B1}, \dots, y_{Bn}] &= 0.000174216

\end{aligned}
$$

となるので, $n_0 =274$ のときほぼ近い値を取る.

また, 以下のコードで, 事後期待値を可視化する.

```python
import numpy as np
import matplotlib.pyplot as plt

def gamma_mean(n_0):
    return (12 * n_0 + 113)/ (n_0 + 13)

n_0 = np.arange(1, 51)

plt.figure(figsize=(6, 4))
plt.plot(n_0, gamma_mean(n_0))
plt.xlabel("n_0")
plt.ylabel("posterior mean")
plt.title("Gamma Mean as a Function of n_0")
plt.grid(True)
plt.tight_layout()
plt.show()
```
出力結果は以下である.
![](https://static.zenn.studio/user-upload/6562cc0bc131-20260425.png)

### (c)
問題文より, 「B系統のマウスはA系統のマウスと関連性がある」と記載されているが[^引用252],  $p(\theta_A, \theta_B) = p(\theta_A) p(\theta_B)$ と仮定すると, 独立であることを意味してしまうので, 適切ではない. 


## 演習問題3.4
あらかじめ必要なライブラリや関数を作成しておく.
```python
import numpy as np

from scipy.stats import beta
from scipy.stats import binom

import matplotlib.pyplot as plt

plt.style.use("ggplot")

def subplots_distribution(ax, x, y, title):

    ax.plot(x, y)
    ax.set_xlabel(r"$\theta$")
    ax.set_ylabel("CDF")
    ax.set_title(title)
    ax.grid(True)
```

### (a)
$\theta$ の事前分布を $beta(2, 8)$ としたときの $p(\theta),\, p(y \mid \theta),\, p(\theta \mid y)$ を可視化するコードは以下を使用した.

```python
# パラメータ
a = 2
b = 8
n = 43
y = 15

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

x = np.linspace(0, 1, 200)
title = fr"$p(\theta)$ (a={a}, b={b})"
cdf = beta.pdf(x, a, b)
subplots_distribution(axes[0], x, cdf, title)

p = np.linspace(0, 1, 500)
cdf = binom.pmf(y, n, p)
title = fr"$p(y \mid \theta)$ (n = {n}, y={y})" 
subplots_distribution(axes[1], p, cdf, title)

title = fr"$p(\theta \mid y)$ (a = {a}, b = {b}, n = {n}, y = {y})"
cdf = beta.pdf(x, y + a, n - y + b)
subplots_distribution(axes[2], x, cdf, title)

plt.tight_layout()
plt.show()
```
出力結果は以下である.
![](https://static.zenn.studio/user-upload/0edd7609a9ad-20260425.png)

統計量は以下のコードで作成した.
```python
E_post = (a + y) / (a + b + n)
mode_post = (a + y - 1) / (a + b + n - 2)
std_var= np.sqrt((E_post * (1 - E_post)) / (a + b + n + 1))

print("事後期待値 : ", E_post)
print("事後モード : ", mode_post)
print("事後標準偏差 : ", float(std_var))
print("95%ベイズ信用区間：", beta.ppf(np.array([0.025, 0.975]), a + y, b + n - y))
```
結果は以下である.
```python
事後期待値 :  0.32075471698113206
事後モード :  0.3137254901960784
事後標準偏差 :  0.0635188989834093
95%ベイズ信用区間： [0.20329779 0.45102398]
```

### (b)
事前分布を $beta(8, 2)$ とした場合の結果は以下のコードで可視化した.
```python
# パラメータ
a = 8
b = 2
n = 43
y = 15

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

x = np.linspace(0, 1, 200)
title = fr"$p(\theta)$ (a={a}, b={b})"
cdf = beta.pdf(x, a, b)
subplots_distribution(axes[0], x, cdf, title)

p = np.linspace(0, 1, 500)
cdf = binom.pmf(y, n, p)
title = fr"$p(y \mid \theta)$ (n = {n}, y={y})" 
subplots_distribution(axes[1], p, cdf, title)

title = fr"$p(\theta \mid y)$ (a = {a}, b = {b}, n = {n}, y = {y})"
cdf = beta.pdf(x, y + a, n - y + b)
subplots_distribution(axes[2], x, cdf, title)

plt.tight_layout()
plt.show()
```
![](https://static.zenn.studio/user-upload/669241fff9c2-20260425.png)


統計量は以下で算出した.

```python
E_post = (a + y) / (a + b + n)
mode_post = (a + y - 1) / (a + b + n - 2)
std_var= np.sqrt((E_post * (1 - E_post)) / (a + b + n + 1))

print("事後期待値 : ", E_post)
print("事後モード : ", mode_post)
print("事後標準偏差 : ", float(std_var))
print("95%ベイズ信用区間：", beta.ppf(np.array([0.025, 0.975]), a + y, b + n - y))
```

```python
事後期待値 :  0.4339622641509434
事後モード :  0.43137254901960786
事後標準偏差 :  0.06744531631926798
95%ベイズ信用区間： [0.30469562 0.5679528 ]
```

### (c)

```python
x = np.linspace(0, 1, 200)

a = 2; b = 8
title_2_8 = fr"$p(\theta)$ (a={a}, b={b})"
cdf_2_8 = beta.pdf(x, a, b)

a = 8; b = 2
title_8_2 = fr"$p(\theta)$ (a={a}, b={b})"
cdf_8_2= beta.pdf(x, a, b)

title = fr"$p(\theta)$, mixture beta(2, 8) and beta(8, 2)"

fig, axes = plt.subplots(1, 3, figsize=(15, 4))

subplots_distribution(axes[0], x, cdf_2_8, title_2_8)
subplots_distribution(axes[1], x, cdf_8_2, title_8_2)

title = r"$p(\theta)$, mixture beta(2, 8) and beta(8, 2)"
subplots_distribution(axes[2], x, cdf_2_8 * 0.75 + cdf_8_2 * 0.25, title)

plt.tight_layout()
plt.savefig("3-4-c.png")
plt.show()
```
![](https://static.zenn.studio/user-upload/4df56682a1a2-20260425.png)


### (d)
ガンマ関数を用いると

$$
\begin{aligned}
p(y \mid \theta) 

 &= \binom{n}{y} \theta^y (1 - \theta)^{n - y} \\

 &= \frac{n!}{y! (n - y)!} \theta^y (1 - \theta)^{n - y} \\

 &= \frac{\Gamma(n + 1)}{\Gamma(y + 1) \Gamma(n - y + 1)}\, \theta^y (1 - \theta)^{n - y}
\end{aligned}
$$

であることに注意する.
#### (1)
$n = 43, y = 15$ とすると上式より

$$
\begin{aligned}
p(\theta) p(y \mid \theta) 

 &= \frac{1}{4}\frac{\Gamma(10)}{\Gamma(2) \Gamma(8)} \left(3\theta (1 - \theta)^7 + \theta^7 (1 - \theta) \right)* \frac{\Gamma(44)}{\Gamma(16) \Gamma(29)}\, \theta^{15} (1 - \theta)^{28} \\

 &= \frac{1}{4} \frac{\Gamma(10) \Gamma(44)}{\Gamma(2)\Gamma(8)\Gamma(16) \Gamma(29)} \left(3 (1 - \theta)^6 + \theta^6 \right)\, \theta^{16} (1 - \theta)^{29}
\end{aligned}
$$

と表される.

#### (2)
(1)の結果をもう少し変形する.

$$
\begin{aligned}
p(\theta) p(y \mid \theta) 

 &\propto \frac{3}{4} \theta^{16} (1 - \theta)^{35} + \frac{1}{4}\theta^{22} (1 - \theta)^{29}
\end{aligned}
$$

となる. これは, $beta(17, 36)$ および $beta(23, 29)$ の混合分布である.


#### (3)
(1)で求めた $p(\theta) p(y \mid \theta)$ を可視化する. 使用したコードは以下である. なお, ガンマ関数部分は, 階乗が含まれており, 数値計算上の問題から, 先に `gammaln` を使って計算することで対応した.

```python
from scipy.special import gammaln

# θの範囲
theta = np.linspace(0, 1, 500)

# 定数部分（logで計算）
log_const = (
    np.log(1/4)
    + gammaln(10) - gammaln(2) - gammaln(8)
    + gammaln(44) - gammaln(16) - gammaln(29)
)

const = np.exp(log_const)

# 関数本体
y = const * (
    3 * theta**16 * (1 - theta)**35
    + theta**22 * (1 - theta)**29
)

# プロット
plt.figure()
plt.plot(theta, y)
plt.xlabel(r"$\theta$")
plt.ylabel(r"$p(\theta)\, p(y \mid \theta)$")
plt.title(r"$p(\theta)\, p(y \mid \theta)$")
plt.grid(True)
plt.show()
```
以下の結果を得た. 
![](https://static.zenn.studio/user-upload/044d3be34d01-20260425.png)

事後モードは

$$
\begin{aligned}
\theta_{mode} 

 &= \arg\max_{\theta}\, p(\theta \mid y) \\
 
 &= \arg\max_{\theta}\, p(y \mid \theta)\, p(\theta) \\

 &= \arg\max_{\theta}\, \frac{3}{4} \theta^{16} (1 - \theta)^{35} + \frac{1}{4}\theta^{22} (1 - \theta)^{29}

\end{aligned}
$$

により求められる. 以下のコードを用いて, 数値的に求める.

```python
from scipy.optimize import minimize_scalar

# 事後分布の数式
def f(theta):
    return (3/4)*theta**16*(1-theta)**35 + (1/4)*theta**22*(1-theta)**29

# 符号を反転して最小化
res = minimize_scalar(lambda x: -f(x), bounds=(0, 1), method='bounded')

theta_max = res.x
f_max = f(theta_max)

print("最頻値：", theta_max)
```
出力結果は以下である. 
```python
最頻値： 0.3140865716397876
```
(a), (b)の事後モードと並べると次のようになる. (a)のときの値に近い.

| 項目 | 値 |
|------|---------------------|
| (a)の事後モード  | 0.3137254901960784  |
| (b)の事後モード  | 0.43137254901960786 |
| (d)の事後モード  | 0.3140865716397876  |


### (e)
混合分布の重みを一般化する. つまり, (d)において, $w \in [0, 1]$ として

$$
p(\theta) = \frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}(w\, \theta(1- \theta)^7 + (1 - w)\, \theta^7 (1- \theta))
$$

を考える. このとき


$$
\begin{aligned}
p(\theta \mid y) &\propto p(y \mid \theta)\, p(\theta) \\
&=\frac{\Gamma(n + 1)}{\Gamma(y + 1) \Gamma(n - y + 1)}\, \theta^y (1 - \theta)^{n - y} \\

&\quad \times \frac{\Gamma(10)}{\Gamma(2)\Gamma(8)}(w\, \theta(1- \theta)^7 + (1 - w)\, \theta^7 (1- \theta)) \\

&\propto w\, \theta^{y + 1}(1 - \theta)^{n - y + 7} + (1 - w)\, \theta^{y + 7} (1 - \theta)^{n - y + 1} 
\end{aligned}
$$

である. また, 事後分布の定数部分を求める.

$$
\begin{aligned}
\int_0^1 w\, \theta^{y + 1}(1 - \theta)^{n - y + 7}  d\theta &= w B(y+2, n-y+8) \\
 &= w\,\frac{\Gamma(y + 2)\Gamma(n - y + 8)}{\Gamma(n + 10)} \\

\int_0^1  (1 - w)\, \theta^{y + 7} (1 - \theta)^{n - y + 1} d\theta &= (1- w)B(y + 8, n - y + 2) \\

&= (1 - w)\, \frac{\Gamma(y + 8)\Gamma(n - y + 2)}{\Gamma(n + 10)}
 
\end{aligned}
$$

を用いることで

$$
p(\theta \mid y) = \frac{w\, \theta^{y + 1}(1 - \theta)^{n - y + 7} + (1 - w)\, \theta^{y + 7} (1 - \theta)^{n - y + 1} }{\displaystyle w\,\frac{\Gamma(y + 2)\Gamma(n - y + 8)}{\Gamma(n + 10)} + (1 - w)\, \frac{\Gamma(y + 8)\Gamma(n - y + 2)}{\Gamma(n + 10)}}
$$

を得る.[^解釈]

## 演習問題3.5
### (a)
3.3節にあるように パラメータ $\phi$ の共役事前分布 を

$$
p(\phi \mid n_k, t_k) = \kappa(n_k, t_k) c(\phi)^{n_k} e^{n_k t_k \phi}
$$

とおくと

$$
\begin{aligned}
p(\theta \mid y_1, \cdots, y_n) &\propto p(y_1, \cdots, y_n \mid \theta) p(\theta) \\
    &= \prod_{i = 1}^n \left(c(\theta) h(y_i) \exp(\theta t(y_i)) \right) \cdot \sum_{k = 1}^K w_k p_k(\theta) \\
    &\propto c(\theta)^n \exp \left(\theta \sum_{i = 1}^n t(y_i) \right) \left( \sum_{k = 1}^K w_k p_k(\theta) \right) \\
    &= c(\theta)^n \exp \left(\theta \sum_{i = 1}^n t(y_i) \right) \left( \sum_{k = 1}^K w_k \kappa_k(n_k, t_k) c(\theta)^{n_k} e^{n_k t_k \theta} \right) \\
    &= \sum_{k = 1}^K w_k \kappa_k(n_k, t_k) c(\theta)^{n + n_k} \exp \left( \left(n_k t_k + \sum_{i = 1}^n t(y_i) \right) \theta \right) 
\end{aligned}
$$

を得る.

### (b)
$y_i \mid \theta \sim \operatorname{Poisson}(\theta),\,  p_k \sim \operatorname{dgamma}(\theta,a_k,b_k)$ とする. ただし, $i = 1, \cdots, n,\, k = 1, \cdots, K$ である.

$$
\begin{aligned}
p(\theta \mid y_1, \cdots, y_n) &\propto \tilde{p}(\theta)p(y_1,\ldots,y_n\mid\theta)
\\[6pt]
&= \prod_{i=1}^{n}
\frac{\theta^{y_i}}{y_i!}e^{-\theta}
\times
\sum_{k=1}^{K}w_kp_k(\theta)
\\[6pt]
&\propto
\theta^{n\bar{y}}e^{-n\theta}
\times
\left(
\sum_{k=1}^{K}w_k
\frac{{b_k}^{a_k}}{\Gamma(a_k)}
\theta^{a_k -1}e^{-b_k \theta}
\right)
\\[6pt]
&= \sum_{k=1}^{K}w_k
\frac{{b_k}^{a_k}}{\Gamma(a_k)}
\theta^{n\bar{y}+a_k -1}
e^{-(n+b_k)\theta}
\\[6pt]
&= \sum_{k=1}^{K}w_k
\frac{{b_k}^{a_k}}{\Gamma(a_k)}
\times
\frac{(n+b_k)^{n\bar{y}+a_k}}
{\Gamma(n\bar{y}+a_k)}
\theta^{n\bar{y}+a_k-1}
e^{-(n+b_k)\theta}
\times
\frac{\Gamma(n\bar{y}+a_k)}
{(n+b_k)^{n\bar{y}+a_k}}
\\[6pt]

&= \sum_{k=1}^{K} w_k
\frac{\Gamma(n \bar{y} + a_k)}{\Gamma(a_k)}

\frac{{b_k}^{a_k}}{(n+b_k)^{n\bar{y}+a_k}}
\operatorname{dgamma}
(\theta,n\bar{y}+a_k,n+b_k)
\end{aligned}
$$

である.

## 演習問題3.6
### (a)

$\displaystyle \int c(\phi) h(y) e^{\phi t(y)} d y = 1$ より, 両辺を $\phi$ で微分し, 微分と積分の順序交換を認めると

$$
\begin{aligned}

\int c^\prime(\phi) h(y) e^{\phi t(y)} + c(\phi) h(y) t(y) e^{\phi t(y)}dy = 0

\end{aligned}
$$

となるので, まとめると

$$
\begin{aligned}

\int c(\phi) h(y)e^{\phi t(y)} \left(\frac{c^\prime(\phi)}{c(\phi)}  + t(y)  \right) dy = 0

\end{aligned}
$$

となるので

$$
\begin{aligned}

E \left[ t(y) \mid \phi \right] = - \frac{c^\prime(\phi)}{c(\phi)}

\end{aligned}
$$

となる.

### (b)

$\phi$ の事前分布が, $p(\phi) = \kappa (n_0, t_0) c(\phi)^{n_0} e^{n_0 t_0 \phi}$ で与えられるので

$$
\frac{dp(\phi)}{d \phi} = n_0 \kappa (n_0, t_0) c(\phi)^{n_0} e^{n_0 t_0 \phi} \left( \frac{c^\prime(\phi)}{c(\phi)} + t_0  \right)
$$

である. 両辺を積分すると, 左辺は

$$
\int \frac{dp(\phi)}{d \phi} d \phi = \frac{d}{d \phi} \int p(\phi) d \phi = 0
$$

である. 一方, 右辺は

$$
\int n_0 \kappa (n_0, t_0) c(\phi)^{n_0} e^{n_0 t_0 \phi} \left( \frac{c^\prime(\phi)}{c(\phi)} + t_0  \right) d \phi = n_0 E \left[\frac{c^\prime(\phi)}{c(\phi)} + t_0 \right]
$$

となる. 以上より

$$
E \left[ - \frac{c^\prime(\phi)}{c(\phi)} \right] = t_0
$$

を得る.

## 演習問題3.7
### (a)

$$
\theta \sim I(0, 1), \quad y_1 \mid \theta \sim \operatorname{binom}(n_1, \theta) 
$$

とする. 事後分布を求めると

$$
p(\theta \mid y_1) \propto p(y_1 \mid \theta) p(\theta) \propto \theta^{y_1} (1 - \theta)^{n_1 - y_1}
$$

である. 

$$
\begin{aligned}
\int_0^1 \theta^{n_1} (1 - \theta)^{n_1 - y_1} d\theta = \frac{\Gamma(y_1 + 1) \Gamma(n_1 - y_1 + 1)}{\Gamma(n_1 + 2)}
\end{aligned}
$$

なので

$$
p(\theta \mid y_1) =\frac{\Gamma(n_1 + 2)}{\Gamma(y_1 + 1) \Gamma(n_1 - y_1 + 1)}\, \theta^{y_1} (1 - \theta)^{n_1 - y_1}
$$

を得る. $n_1 = 15, y_1 = 2$ を代入すると

$$
p(\theta \mid y_1) = \frac{\Gamma(17)}{\Gamma(3) \Gamma(14)} \theta^{2} (1 - \theta)^{13}
$$

である. 描画結果は以下のようになる.

![](/images/section-3/3-7-a.png)

期待値, 標準偏差, モードは以下である.

$$
\begin{aligned}
E[\theta \mid y_1 = 2] &= \frac{3}{17}\\
\operatorname{mode}[\theta \mid y_1 = 2] &= \frac{2}{15} \\
\operatorname{Var}[\theta \mid y_1 = 2] &= \frac{7}{867} \\
\operatorname{sd}[\theta \mid y_1 = 2] &= \frac{\sqrt{21}}{51} \\
\end{aligned}
$$


### (b)
#### (ⅰ)
$p(Y_2 = y_2 \mid Y_1 = 2)$ は, $p(Y_2 = y_2, \theta \mid Y_1 = 2)$ を $\theta$ で積分した周辺分布と見做せるので

$$
\begin{aligned}
p(Y_2 = y_2 \mid Y_1 = 2) 
    &= \int_0^1 p(Y_2 = y_2, \theta \mid Y_1 = 2)\, d \theta \\
    &= \int_0^1 p(Y_2 = y_2 \mid \theta, Y_1 = 2)\, p(\theta \mid  Y_1 = 2) d \theta \\
\end{aligned}
$$

となる. 等式

$$
\int_0^1 p(Y_2 = y_2 \mid \theta, Y_1 = 2)\, p(\theta \mid  Y_1 = 2) d \theta = \int_0^1 p(Y_2 = y_2 \mid \theta)\, p(\theta \mid  Y_1 = 2) d \theta 
$$

が成り立つためには

$$
\begin{aligned}
&p\, (Y_2 = y_2 \mid \theta, Y_1 = 2) = p\, (Y_2 = y_2 \mid \theta) \\
\Leftrightarrow \quad &p\, (Y_2 = y_2 \mid \theta, Y_1 = 2)p\, (Y_1 = 2 \mid \theta) = p\, (Y_2 = y_2 \mid \theta) p\, (Y_1 = 2 \mid \theta) \\
\Leftrightarrow \quad &p\, (Y_1 = 2, Y_2 = y_2 \mid \theta) = p\, (Y_2 = y_2 \mid \theta) p\, (Y_1 = 2 \mid \theta) \\
\end{aligned}
$$

という仮定が必要である. 

#### (ⅱ)(ⅲ)

$$
\begin{aligned}
p(\theta \mid Y_1 = y_1) &= \frac{\Gamma(n_1 + 2)}{\Gamma(y_1 + 1) \Gamma(n_1 - y_1 + 1)}\, \theta^{y_1} (1 - \theta)^{n_1 - y_1} \\

p(Y_2 = y_2 \mid \theta) &= {}_{n_2} C_{y_2} \theta^{y_2} (1 - \theta)^{n_2 - y_2} = \frac{\Gamma(n_2 + 1)}{\Gamma(y_2 + 1) \Gamma(n_2 - y_2 + 1)}\theta^{y_2} (1 - \theta)^{n_2 - y_2} \\

\end{aligned}
$$

より与えられた積分に代入して整理すると

$$
\begin{aligned}
p(Y_2 = y_2 \mid Y_1 = y_1) 
    &= \int_0^1 p(Y_2 = y_2 \mid \theta)\, p(\theta \mid  Y_1 = y_1) d \theta \\
    &=  \frac{\Gamma(n_1 + 2)}{\Gamma(y_1 + 1) \Gamma(n_1 - y_1 + 1)}  \frac{\Gamma(n_2 + 1)}{\Gamma(y_2 + 1) \Gamma(n_2 - y_2 + 1)} \\
    &\quad \cdot \int_0^1 \theta^{y_1 + y_2} (1 - \theta)^{n_1 + n_2 - y_1 - y_2} d \theta \\
    &= \frac{\Gamma(n_1 + 2)}{\Gamma(y_1+1)\Gamma(n_1 - y_1 + 1)}\frac{\Gamma(n_2 + 1)}{\Gamma(y_2+1)\Gamma(n_2 - y_2 + 1)} \\
    &\quad \cdot \frac{\Gamma(y_1 + y_2 + 1)\Gamma(n_1 + n_2 - y_1 - y_2 + 1)}{\Gamma(n_1 + n_2 + 2)} \\
\end{aligned}
$$

となる. $n_1 = 15, y_1 = 2, n_2 = 278$ を代入することで

$$
\begin{aligned}
p(Y_2 = y_2 \mid Y_1 = 2) 
    &= \frac{\Gamma(17)}{\Gamma(3)\Gamma(14)}\cdot \frac{\Gamma(279)}{\Gamma(y_2+1)\Gamma(279 - y_2)} \cdot \frac{\Gamma(y_2 + 3)\Gamma(292 - y_2)}{\Gamma(295)} \\
\end{aligned}
$$

を得る.

### (c)

### (d)

## 演習問題3.8
### (a)
以下のコードで, ベータ分布の混合分布による描画を行う. なお, 元のベータ分布は

$$
\begin{aligned}
\operatorname{dbeta}(\theta_1, a_1, b_1), \quad \operatorname{dbeta}(\theta_2, a_2, b_2) 
\end{aligned}
$$

とすると, 2つの分布の混合分布は, 重みを $w_j$ とすれば

$$
\sum_{j = 1}^2 w_j \operatorname{dbeta}(\theta, a_j, b_j)
$$

として表される. 本問では, $a_1 = 5, b_1 = 5$ および $a_2 = 4, b_2 = 8$ であるので, $w_1 = 0.2$ とすると, $\theta$ の事前分布は

$$
\theta \sim \frac{1}{5} \operatorname{dbeta}(\theta, 5, 5) + \frac{4}{5} \operatorname{dbeta}(\theta, 4, 8)
$$

である.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import beta

plt.rcParams['font.family'] = 'Hiragino Sans'
plt.style.use('ggplot')  # Use ggplot style for better aesthetics

theta = np.linspace(0, 1, 1000)

a1, b1 = 5, 5
a2, b2 = 4, 8

p1 = beta.pdf(theta, a1, b1)
p2 = beta.pdf(theta, a2, b2)
prior = 0.2 * p1 + 0.8 * p2

plt.plot(theta, p1, color="royalblue", linestyle="--", label=f"a = {a1}, b = {b1}")
plt.plot(theta, p2, color="steelblue", linestyle="-.", label=f"a = {a2}, b = {b2}")
plt.plot(theta, prior, color="red", linestyle="-", label="mixture prior")

plt.xlabel(r"$\theta$")
plt.ylabel("Density")
plt.legend()
plt.show()
```

![](/images/section-3/3-8-a.png)

### (b)
50回コインを振るのが面倒だったので, 手元の平成4年の10円硬貨を10回投げることにした. 結果は以下であり, 表が出れば1, 裏であれば0を格納.

```python
# 50回以上を投げるのは大変なので10回までにした（平成4年 10円硬貨）
table = np.array([1, 0, 0, 1, 1, 0, 1, 1, 0, 0])
```

### (c)

$$
\begin{aligned}
p(\theta\mid y)
&\propto p(y\mid\theta)p(\theta)\\
&=\sum_{j=1}^{2}
\binom{n}{y}\theta^y(1-\theta)^{n-y}
\times w_j
\times\frac{1}{B(a_j,b_j)}
\theta^{a_j-1}(1-\theta)^{b_j-1}\\
&=\sum_{j=1}^{2}
w_j\frac{\binom{n}{y}}{B(a_j,b_j)}
\theta^{y+a_j-1}(1-\theta)^{n-y+b_j-1}\\
&=\sum_{j=1}^{2}
\left(
w_j\frac{\binom{n}{y}}{B(a_j,b_j)}
\times B(y+a_j,n-y+b_j)
\right)\\
&\qquad\times
\frac{1}{B(y+a_j,n-y+b_j)}
\theta^{y+a_j-1}(1-\theta)^{n-y+b_j-1}\\
&\propto \sum_{j=1}^{2}
\underbrace{
w_j\frac{B(y+a_j,n-y+b_j)}{B(a_j,b_j)}
}_{w_j^*} \operatorname{dbeta}(\theta,y+a_j,n-y+b_j) \\
&= \sum_{j=1}^{2} w_j^* \operatorname{dbeta}(\theta,y+a_j,n-y+b_j) \\


\end{aligned}
$$

であるので, 正規化定数を考慮すると

$$
\begin{aligned}
p(\theta\mid y) 
 &= \sum_{j=1}^{2} \left(
    \frac{w_j\frac{\displaystyle B(y+a_j,n-y+b_j)}{\displaystyle B(a_j,b_j)}}{\displaystyle \sum_{l = 1}^2 w_l\frac{B(y+a_l,n-y+b_l)}{B(a_l,b_l)}} \right)
    \operatorname{dbeta}(\theta,y+a_j,n-y+b_j) \\
\end{aligned}
$$

となる. (b) の結果を代入すると, $n = 10, y = 5$ であるので

$$
\begin{aligned}
\theta \mid y &\sim \frac{B(10, 10)B(4, 8)}{B(10, 10)B(4, 8)+ 4 B(9 , 13)B(5, 5)} \operatorname{dbeta}(\theta, 10 , 10) \\
&\qquad + \frac{4 B(9 , 13)B(5, 5)}{B(10, 10)B(4, 8) + 4 B(9 , 13)B(5, 5)} \operatorname{dbeta}(\theta, 9 , 13)
\end{aligned}
$$

となる.

### (d)
手元の100円硬貨で, 10回試行したところ

```python
np.array([0, 0, 1, 1, 0, 0, 0, 1, 0, 0])
```

であった.

```python
lam = 0.7

# 2枚目のコインの事前分布
a2 = np.concatenate([a, a_post])
b2 = np.concatenate([b, b_post])
w2 = np.concatenate([
    (1 - lam) * w,
    lam * w_post
])

# 2枚目のコインの観測データ
n2, y2 = 10, 3

# 事後分布のパラメータ
a2_post = a2 + y2
b2_post = b2 + n2 - y2

# 事後混合比率
w2_post = softmax(
    np.log(w2)
    + betaln(a2_post, b2_post)
    - betaln(a2, b2)
)

# 事前分布と事後分布
prior2 = sum(
    wi * beta.pdf(theta, ai, bi)
    for wi, ai, bi in zip(w2, a2, b2)
)

posterior2 = sum(
    wi * beta.pdf(theta, ai, bi)
    for wi, ai, bi in zip(w2_post, a2_post, b2_post)
)

plt.plot(theta, prior, ":", label="Original prior")
plt.plot(theta, prior2, "--", label="Prior (coin 2)")
plt.plot(theta, posterior2, label="Posterior (coin 2)")
plt.xlabel(r"$\theta$")
plt.ylabel("Density")
plt.legend()
plt.show()
```

![](/images/section-3/3-8-b.png)


## 演習問題3.9

### (a)
$\theta \sim \operatorname{Galenshore}(b, \tau)$ とすると

$$
\begin{aligned}
p(\theta \mid y) &\propto p(y \mid \theta) p(\theta) \\
    &= \frac{2}{\Gamma(a)} \theta^{2a} y^{2a - 1} e^{- \theta^2 y^2} \cdot \frac{2}{\Gamma(b)} \tau^{2b} \theta^{2b - 1} e^{- \tau^2 \theta^2} \\
    &\propto \theta^{2(a + b) - 1} e^{- (\tau^2 + y^2)\theta^2}
\end{aligned}
$$

となる.  従って

$$
\theta \mid y \sim \operatorname{Galenshore}(a + b, \sqrt{\tau^2 + y^2})
$$

なので, 事後分布もGalenshore分布に従う. よって, 共役事前分布として, $\operatorname{Galenshore}(b, \tau)$ がある.

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import gamma

# ggplotスタイルを適用
plt.style.use('ggplot')


def galenshore_pdf(y, a, theta):
    """Galenshore分布の確率密度関数"""
    return (2 / gamma(a)) * (theta**(2 * a)) * (y**(2 * a - 1)) * np.exp(-(theta**2) * (y**2))

# y軸（定義域: y > 0）の設定
y = np.linspace(0.001, 4.0, 500)

# プロットの準備
fig, ax = plt.subplots(figsize=(8, 5), dpi=100)

# パラメータ (a, theta) の組み合わせ
params = [
    (1.0, 1.0, 'a=1.0, θ=1.0 (Rayleigh)'),
    (1.5, 1.0, 'a=1.5, θ=1.0 (Maxwell)'),
    (3.0, 1.0, 'a=3.0, θ=1.0'),
    (1.5, 1.5, 'a=1.5, θ=1.5')
]

# 各パラメータで描画
for a, theta, label in params:
    pdf = galenshore_pdf(y, a, theta)
    ax.plot(y, pdf, linewidth=2.2, label=label)

# グラフの装飾
ax.set_title('Probability Density Function of Galenshore Distribution', fontsize=13, pad=12)
ax.set_xlabel('y', fontsize=11)
ax.set_ylabel('Density p(y | a, θ)', fontsize=11)
ax.set_xlim(0, 4.0)
ax.set_ylim(0, None)
ax.legend(frameon=True, facecolor='white', fontsize=10)

plt.tight_layout()
plt.show()
```
描画結果は以下の通り. Galenshore分布はいくつかの確率分布（レイリー分布やマクスウェル分布など）と関連がある.
![画像の説明](/images/section-3/3-9-a.png)


### (b)

$$Y_1, \cdots, Y_n \sim \operatorname{i.i.d}\, \operatorname{Galenshore}(a, \theta)$$

とする. また, $\theta$ の共役事前分布として

$$\theta \sim \operatorname{Galenshore}(b, \tau)$$

を考える. このとき, $\theta$ の事後分布は

$$
\begin{aligned}
p(\theta \mid y_1, \cdots, y_n) &\propto p(y_1, \cdots, y_n \mid \theta) p(\theta) \\
    &= \left( \prod_{i = 1}^n \frac{2}{\Gamma(a)} \theta^{2a} y_i^{2a - 1} e^{- \theta^2 y_i^2} \right) \cdot \frac{2}{\Gamma(b)} \tau^{2b} \theta^{2b - 1} e^{- \tau^2 \theta^2} \\
    &\propto \theta^{2(na + b) - 1} e^{- (\tau^2 + \sum_{i = 1}^n y_i^2)\theta^2} \\ 
\end{aligned}
$$

より事後分布は

$$
\theta \mid y_1, \cdots, y_n \sim \operatorname{Galenshore} \left(na + b, \sqrt{\tau^2 + \sum_{i = 1}^n y_i^2} \right)
$$

となる.

### (c)

$$
\begin{aligned}
\frac{p(\theta_a \mid y_1, \cdots, y_n)}{p(\theta_b \mid y_1, \cdots, y_n)} 
    &= \frac{\theta_a^{2(na+b) - 1}e^{-(\tau^2 + \sum_{i = 1}^n y_i^2)\theta^2_a}}{\theta_b^{2(na+b) - 1}e^{-(\tau^2 + \sum_{i = 1}^n y_i^2)\theta^2_b}} \\
    &= \left(\frac{\theta_a}{\theta_b} \right)^{2(na+b) - 1}e^{-(\tau^2 + \sum_{i = 1}^n y_i^2)(\theta^2_a - \theta^2_b)} \\
\end{aligned}
$$

である. 従って

$$T := \sum_{i = 1}^n Y_i^2$$

とおけば, $T$ が十分統計量である.

### (d)
$Y \sim \operatorname{Galenshore}(a, \theta)$ のとき

$$
E[Y \mid \theta] = \frac{\Gamma(a + \frac{1}{2})}{\theta \Gamma(a)}
$$

より, $\theta \mid y_1, \cdots, y_n \sim \operatorname{Galenshore} \left(na + b, \sqrt{\tau^2 + \sum_{i = 1}^n y_i^2} \right)$ のとき

$$
E[\theta \mid y_1, \cdots, y_n] = \frac{\Gamma(na + b + \frac{1}{2})}{\Gamma(na + b) \sqrt{\tau^2 + \sum_{i = 1}^n y_i^2}}
$$

を得る.

### (e)

$$
\begin{aligned}
p(\tilde{y} \mid y_1, \cdots, y_n) 
    &= \int_0^\infty p(\tilde{y}, \theta \mid y_1, \cdots, y_n) d\theta \\
    &= \int_0^\infty p(\tilde{y} \mid \theta, y_1, \cdots, y_n)p(\theta \mid y_1, \cdots, y_n) d\theta \\
    &= \int_0^\infty \frac{2}{\Gamma(a)} \theta^{2a} \tilde{y}^{2a - 1} e^{- \theta^2 \tilde{y}^2} \cdot \frac{2}{\Gamma(na + b)} \left(\tau^2 + \sum_{i = 1}^n y_i^2 \right)^{na + b} \theta^{2(na + b) - 1} e^{-(\tau^2 + \sum_{i = 1}^n y_i^2)\theta^2} d\theta \\
    &= \frac{4}{\Gamma(a)\Gamma(na + b)} \tilde{y}^{2a - 1}  \left(\tau^2 + \sum_{i = 1}^n y_i^2 \right)^{na + b} \int_0^\infty \theta^{2((n + 1)a + b) - 1} e^{-(\tau^2 + \tilde{y}^2 + \sum_{i = 1}^n y_i^2) \theta^2} d\theta \\
    &= \frac{2\Gamma((n+1)a + b)}{\Gamma(a)\Gamma(na + b)} \tilde{y}^{2a - 1} \frac{\left(\tau^2 + \sum_{i = 1}^n y_i^2 \right)^{na + b}}{\left(\tilde{y}^2 + \tau^2 +  \sum_{i = 1}^n y_i^2 \right)^{(n + 1)a + b}} \\

    &= \frac{2}{B(a, na + b)}  \frac{1}{\tilde{y}} \left(\frac{\tau^2 + \sum_{i = 1}^n y_i^2}{\tilde{y}^2 + \tau^2 + \sum_{i = 1}^n y_i^2} \right)^{na + b}\left(\frac{\tilde{y}^2}{\tilde{y}^2 + \tau^2 + \sum_{i = 1}^n y_i^2} \right)^{a}


\end{aligned}
$$


## 演習問題3.10
### (a)
$\theta \sim \operatorname{beta}(a, b)$ とし, $\displaystyle \psi = \log \left(\frac{\theta}{1 - \theta} \right)$ とすると

$$
h(\psi) = \frac{e^{\psi}}{1 + e^{\psi}}
$$

であるので

$$
\begin{aligned}
p_\psi(\psi) 
    &= p_\theta (h(\psi)) \cdot \left|\frac{d h(\psi)}{d \psi} \right| \\
    &= \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \left(\frac{e^\psi}{1 + e^\psi} \right)^{a - 1}\left(\frac{1}{1 + e^\psi} \right)^{b - 1} \cdot \frac{e^\psi}{(1 + e^\psi)^2} \\
    &= \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \left(\frac{e^\psi}{1 + e^\psi} \right)^{a} \left(\frac{1}{1 + e^\psi} \right)^{b}
\end{aligned}
$$

となる. 

```python
import numpy as np
import matplotlib.pyplot as plt

plt.style.use("ggplot")

def prob_psi_a(psi):
    return np.exp(psi) / (1 + np.exp(psi))**2

# 乱数を発生させる. a = b = 1の時は一様分布になる.
theta_list = np.random.uniform(0, 1, size=1000)
psi_list = np.log(theta_list / (1 - theta_list))

plt.scatter(
    psi_list,
    prob_psi_a(psi_list)
)

plt.savefig("3-10-a.png")
plt.show()
```
結果は以下である.
![](/images/section-3/3-10-a.png)




### (b)
$\theta \sim \operatorname{gamma}(a, b)$ とし, $\psi = \log \theta$ とすると, (a) と同様にして

$$
p_\psi(\psi) = \frac{b^a}{\Gamma(a)} (e^\psi)^{a - 1} \cdot e^{- b e^\psi} \cdot e^\psi = \frac{b^a}{\Gamma(a)} e^{a\psi} \cdot e^{- b e^\psi} 
$$

を得る.


```python
def prob_psi_b(psi_list):
    return np.exp(-psi_list)

a = 1
b = 1
theta_list = np.random.gamma(shape=a, scale=1/b, size=1000)
psi_list = np.log(theta_list)

plt.scatter(
    psi_list,
    prob_psi_b(psi_list)
)
plt.savefig("3-10-b.png")
plt.show()
```

![](/images/section-3/3-10-b.png)



## 演習問題3.11
### (a)

$p(y \mid \theta) = {}_n \mathrm{C}_y \theta^y (1 - \theta)^{n - y}$ より


$$
\begin{aligned}
\log p(y \mid \theta) &= \log {}_n \mathrm{C}_y + y \log \theta + (n - y) \log (1 - \theta) \\
\frac{\partial }{\partial \theta} \log p(y \mid \theta) &= \frac{y}{\theta} - \frac{n - y}{1 - \theta} \\
\frac{\partial^2 }{\partial \theta^2} \log p(y \mid \theta) &= - \frac{y}{\theta^2} - \frac{n - y}{(1 - \theta)^2} \\
\end{aligned}
$$

となる. $E[Y] = n \theta$ であることを用いると

$$
\begin{aligned}

E \left[ \frac{\partial^2 }{\partial \theta^2} \log p(y \mid \theta) \right] 
    &= - \frac{n}{\theta} - \frac{n}{1 - \theta} \\
    &= - \frac{n}{\theta(1 - \theta)} \\
\end{aligned}
$$

となるので

$$
\begin{aligned}
I(\theta) = \frac{n}{\theta(1 - \theta)}
\end{aligned}
$$

を得る. 従って

$$
p_J(\theta) \propto \sqrt{\frac{n}{\theta (1 - \theta)}}
$$

を得る.

### (b)

$$
\begin{aligned}
p(y \mid \psi) &=  {}_n \mathrm{C}_y e^{\psi y} (1 + e^{\psi})^{-n} \\
\log p(y \mid \psi) &= \log {}_n \mathrm{C}_y + y \psi - n \log (1 + e^\psi) \\
\frac{\partial }{\partial \psi} \log p(y \mid \psi) &= y - \frac{n e^{\psi}}{1 + e^\psi} \\
\frac{\partial^2 }{\partial \psi^2} \log p(y \mid \psi) &= - n \cdot \frac{e^\psi(1 + e^\psi) - e^\psi \cdot e^\psi }{(1 + e^\psi)^2} = - \frac{n e^\psi }{(1 + e^\psi)^2} \\
\end{aligned}
$$

であるので

$$
I(\psi) = \frac{n e^\psi}{(1 + e^\psi)^2}
$$

を得る. 従って

$$
p_J (\psi) \propto \sqrt{\frac{n e^\psi}{(1 + e^\psi)^2}}
$$

を得る.

### (c)
$\psi = \log \frac{\theta}{1 - \theta}$ より

$$
\theta = \frac{e^\psi}{1 + e^\psi}
$$

であるので, (a)のジェフリーズ事前分布をもとに, 演習問題3.10の変数変換を行うと

$$
\begin{aligned}
p_\psi (\psi) &= p_J (h(\psi)) \cdot \left|\frac{d h(\psi)}{d \psi} \right| \\
    &\propto \sqrt{\frac{n}{\frac{e^\psi}{1 + e^\psi} \cdot \frac{1}{1 + e^\psi}}} \cdot  \frac{e^\psi}{(1 + e^{\psi})^2} \\
    &= \sqrt{\frac{n e^\psi}{(1 + e^\psi)^2}} 
\end{aligned}
$$

を得るので, (b) で得た結果と一致する.

## 演習問題3.12
### (a)
$\displaystyle p(Y = y \mid \theta) = \frac{\theta^y}{y!}e^{-\theta}$ より

$$
\begin{aligned}
\frac{\partial^2 }{\partial \theta^2} \log p(Y = y \mid \theta) = - \frac{y}{\theta^2}
\end{aligned}
$$

なので, フィッシャー情報量 $I(\theta)$ は

$$
I(\theta) = \frac{1}{\theta}
$$

である. 従って, ジェフリーズ事前分布 $p_J(\theta)$ は

$$
p_J(\theta) \propto \sqrt{I(\theta)} = \frac{1}{\sqrt{\theta}}
$$

となる.

$$
\int_0^\infty \frac{1}{\sqrt{\theta}} d\theta =\infty
$$

より, 発散してしまうので, 確率密度関数とはならない.   

$\theta$ の事前分布として, ガンマ分布 $\operatorname{gamma}(a, b)$ を用いた場合, 事後分布は 

$$\theta \mid y \sim \operatorname{dgamma}(\theta, a + y, b + 1)$$

である. ジェフリーズの方法による事後分布は

$$
p(\theta \mid y) \propto p(y \mid \theta) p_J(\theta) = \frac{\theta^{y - \frac{1}{2}}}{y!} e^{-\theta} = \frac{1}{\Gamma(y + 1)} \theta^{y + 1/2 -1}e^{-\theta} \sim \operatorname{dgamma} \left(\theta, y + \frac{1}{2}, 1 \right)
$$

である. 

### (b)

$$
\begin{aligned}
f(\theta, y) \propto \sqrt{I(\theta)} \cdot p(y \mid \theta) = \frac{\theta^{y - \frac{1}{2}}}{y!} e^{-\theta}
\end{aligned}
$$


である. また

$$
\begin{aligned}
\frac{f(\theta, y)}{\displaystyle \int_0^\infty f(\theta, y) d\theta} = \frac{\theta^{y - \frac{1}{2}}e^{-\theta}}{\Gamma(y + \frac{1}{2})}
\end{aligned}
$$

であり, これは $\operatorname{dgamma} \left(\theta, y + \frac{1}{2}, 1 \right)$ である.


## 演習問題3.13

### (a)
$Y_1,\ldots,Y_n \sim \operatorname{Bin}(1,\theta), p(y \mid \theta) = \theta^y(1-\theta)^{1-y}$ であるので

$$
\begin{aligned}
L(\theta \mid y_1,\ldots,y_n)
&= \prod_{i=1}^{n}\theta^{y_i}(1-\theta)^{1-y_i}\\
&= \theta^{\sum_{i=1}^{n}y_i}
(1-\theta)^{n-\sum_{i=1}^{n}y_i}
\end{aligned}
$$



$$
\begin{aligned}
\ell(\theta \mid y_1,\ldots,y_n)
&= \left(\sum_{i=1}^{n}y_i\right)\log\theta
+ \left(n-\sum_{i=1}^{n}y_i\right)\log(1-\theta)\\
&= n\bar{y}\log\theta
+ n(1-\bar{y})\log(1-\theta)
\end{aligned}

$$

である.

$$
\frac{\partial\ell}{\partial\theta}
= \frac{n\bar{y}}{\theta}
- \frac{n(1-\bar{y})}{1-\theta}
= 0
$$

より

$$

\boxed{\hat{\theta}_{\mathrm{MLE}}=\bar{y}}

$$

を得る. また

$$
\frac{\partial\ell}{\partial\theta}
= \frac{n\bar{y}}{\theta}
- \frac{n(1-\bar{y})}{1-\theta}, \qquad

\frac{\partial^2\ell}{\partial\theta^2}
= -\frac{n\bar{y}}{\theta^2}
- \frac{n(1-\bar{y})}{(1-\theta)^2}
$$

であるから

$$
\begin{aligned}
J(\theta)
&= -\frac{\partial^2\ell}{\partial\theta^2}\\
&= \frac{n\bar{y}}{\theta^2}
+ \frac{n(1-\bar{y})}{(1-\theta)^2}\\
&= \frac{
n\bar{y}(1-\theta)^2+n(1-\bar{y})\theta^2
}{
\theta^2(1-\theta)^2
}\\
&= \frac{
n\bar{y}-2n\bar{y}\theta+n\theta^2
}{
\theta^2(1-\theta)^2
}
\end{aligned}

$$

$$
\begin{aligned}
J(\hat{\theta})
&= -\left.
\frac{\partial^2\ell}{\partial\theta^2}
\right|_{\theta=\hat{\theta}}\\
&= -\left(
-\frac{n\bar{y}}{\bar{y}^2}
-\frac{n(1-\bar{y})}{(1-\bar{y})^2}
\right)\\
&= \frac{n}{\bar{y}}+\frac{n}{1-\bar{y}}\\
&= n\left(
\frac{1-\bar{y}+\bar{y}}{\bar{y}(1-\bar{y})}
\right)\\
&= \frac{n}{\bar{y}(1-\bar{y})}
\end{aligned}
$$

$$
\boxed{
\frac{J(\hat{\theta})}{n}
=\frac{1}{\bar{y}(1-\bar{y})}
}
$$

を得る.

### (b)

$$
\begin{aligned}
\log p_U(\theta)
&= \frac{\ell(\theta \mid y)}{n}+c\\
&= \bar{y}\log\theta
+(1-\bar{y})\log(1-\theta)+c
\end{aligned}
$$

より

$$
\begin{aligned}
p_U(\theta)
&= \exp\left\{
\bar{y}\log\theta
+(1-\bar{y})\log(1-\theta)+c
\right\}\\
&= e^c\theta^{\bar{y}}(1-\theta)^{1-\bar{y}} \\
&= c^\prime \theta^{\bar{y}}(1-\theta)^{1-\bar{y}}
\end{aligned}

$$

である. 事前分布は, パラメータ全域で積分すると1になるので

$$

\begin{aligned}
\int_0^1 p_U(\theta)d\theta=1
&\iff c^\prime \int_0^1
\theta^{\bar{y}}(1-\theta)^{1-\bar{y}}d\theta=1\\
&\iff c^\prime B(1+\bar{y},2-\bar{y})=1\\
&\iff c^\prime =\frac{1}{B(1+\bar{y},2-\bar{y})}
\end{aligned}
$$

である. つまり

$$
\begin{aligned}
p_U(\theta)
&= \frac{1}{B(1+\bar{y},2-\bar{y})}
\theta^{\bar{y}}(1-\theta)^{1-\bar{y}}\\
\end{aligned}
$$

である.

$$
\therefore\quad
\boxed{
\theta\sim\operatorname{Beta}(1+\bar{y},2-\bar{y})
}
$$

また

$$

\begin{aligned}
\log p_U(\theta)
&= \bar{y}\log\theta + (1-\bar{y})\log(1-\theta)  - \log B(1+\bar{y},2-\bar{y}) \\
\frac{\partial}{\partial\theta}\log p_U(\theta) &= \frac{\bar{y}}{\theta} - \frac{1-\bar{y}}{1-\theta} \\

\frac{\partial^2}{\partial\theta^2}\log p_U(\theta)
&= -\frac{\bar{y}}{\theta^2} - \frac{1-\bar{y}}{(1-\theta)^2}
\end{aligned}
$$


より

$$

\boxed{
-\frac{\partial^2}{\partial\theta^2}\log p_U(\theta)
= \frac{\bar{y}}{\theta^2}
+ \frac{1-\bar{y}}{(1-\theta)^2}
}

$$

### (c)

$$
\begin{aligned}
&p_0(\theta)p(y_1,\ldots,y_n \mid \theta)
\\[6pt]
&= \frac{1}{B(1+\bar{y},2-\bar{y})}
\theta^{\bar{y}}(1-\theta)^{1-\bar{y}}
\times \prod_{i=1}^{n}
\theta^{y_i}(1-\theta)^{1-y_i}
\\[6pt]
&= \frac{1}{B(1+\bar{y},2-\bar{y})}
\theta^{\bar{y}+n\bar{y}}
(1-\theta)^{1-\bar{y}+n-n\bar{y}}
\\[6pt]
&= \frac{1}{B(1+\bar{y},2-\bar{y})}
\theta^{(n+1)\bar{y}}
(1-\theta)^{(n+1)(1-\bar{y})}
\\[6pt]
&\propto \operatorname{dbeta}
\left(
\theta,
(n+1)\bar{y}+1,
(n+1)(1-\bar{y})+1
\right)
\end{aligned}
$$

$$
\therefore\quad
\boxed{
\theta \mid y_1,\ldots,y_n
\sim \operatorname{Beta}
\left(
(n+1)\bar{y}+1,
(n+1)(1-\bar{y})+1
\right)
}
$$

### (d)
#### (a)
$Y_1,\ldots,Y_n \overset{\mathrm{i.i.d.}}{\sim}\operatorname{Poisson}(\theta)$ とする.

$$
\begin{aligned}
L(\theta \mid y_1,\ldots,y_n)
&= \prod_{i=1}^{n}
\left(
\frac{\theta^{y_i}}{y_i!}e^{-\theta}
\right) = \frac{1}{\displaystyle\prod_{i=1}^{n}y_i!}
\theta^{n\bar{y}}e^{-n\theta} \\

\ell(\theta \mid y_1,\ldots,y_n)
&= n\bar{y}\log\theta-n\theta -\sum_{i=1}^{n}\log(y_i!) \\

\frac{\partial\ell}{\partial\theta} &= \frac{n\bar{y}}{\theta}-n \\

\end{aligned}
$$

より 

$$
\frac{\partial\ell}{\partial\theta}=0\iff \boxed{\hat{\theta}_{\mathrm{MLE}}=\bar{y}}
$$

である. さらに

$$
\frac{\partial^2\ell}{\partial\theta^2}
= -\frac{n\bar{y}}{\theta^2}
$$

より

$$
\begin{aligned}
\frac{J(\hat{\theta})}{n}
&= \frac{1}{\bar{y}}
\end{aligned}
$$

$$
\boxed{\frac{J(\hat{\theta})}{n}=\frac{1}{\bar{y}}}
$$

#### (b)

$$
\begin{aligned}
\log p_U(\theta)
&= \frac{\ell(\theta \mid y)}{n}+c\\
&= \bar{y}\log\theta-\theta -\frac{1}{n}\sum_{i=1}^{n}\log(y_i!)+c
\end{aligned}
$$

$$
\begin{aligned}
p_U(\theta)
&= c'e^{\bar{y}\log\theta-\theta}\\
&= c'\theta^{\bar{y}}e^{-\theta}
\end{aligned}
$$

$$
\begin{aligned}
\int_0^\infty p_0(\theta)d\theta=1
&\iff C'\int_0^\infty
\theta^{\bar{y}}e^{-\theta}d\theta=1\\[6pt]
&\iff C'\Gamma(\bar{y}+1)=1\\[6pt]
&\iff C'=\frac{1}{\Gamma(\bar{y}+1)}
\end{aligned}
$$

$$
\boxed{
p_U(\theta)
=\frac{1}{\Gamma(\bar{y}+1)}
\theta^{\bar{y}}e^{-\theta}
}
$$

つまり

$$
\boxed{
\theta\sim\operatorname{Gamma}(\bar{y}+1,1)
}
$$

である.

$$
\begin{aligned}

\log p_U(\theta) &= \bar{y}\log\theta-\theta-\log\Gamma(\bar{y}+1) \\

\frac{\partial}{\partial\theta}\log p_U(\theta) &= \frac{\bar{y}}{\theta}-1 \\

\frac{\partial^2}{\partial\theta^2}\log p_0(\theta) &= -\frac{\bar{y}}{\theta^2} \\
\end{aligned}
$$

$$
\therefore\quad
\boxed{
-\frac{\partial^2}{\partial\theta^2}\log p_0(\theta)
= \frac{\bar{y}}{\theta^2}
}
$$

#### (c)

$$
\begin{aligned}
&p_U(\theta)p(y_1,\ldots,y_n \mid \theta)
\\[6pt]
&= \frac{1}{\Gamma(\bar{y}+1)}
\theta^{\bar{y}}e^{-\theta}
\times
\prod_{i=1}^{n}
\left(
\frac{\theta^{y_i}}{y_i!}e^{-\theta}
\right)
\\[6pt]
&= \frac{1}{\displaystyle\prod_{i=1}^{n}y_i!}
\frac{1}{\Gamma(\bar{y}+1)}
\theta^{(n+1)\bar{y}}e^{-(n+1)\theta}
\\[6pt]
&\propto
\frac{(n+1)^{(n+1)\bar{y}+1}}
{\Gamma((n+1)\bar{y}+1)}
\theta^{(n+1)\bar{y}}e^{-(n+1)\theta}
\\[6pt]
&= \operatorname{dgamma}
\left(
\theta,(n+1)\bar{y}+1,n+1
\right)
\end{aligned}
$$

$$
\therefore\quad
\boxed{
\theta \mid y_1,\ldots,y_n
\sim \operatorname{Gamma}
\left((n+1)\bar{y}+1,n+1\right)
}
$$

[^解釈]: 解釈まではよくわからなかった. 誰か詳しい人がいたらコメントが欲しいです.
[^引用252]: p252の3.3の問題文