# 電気回路 公式メモ
> 電気回路論Ⅱ — 重要公式・チェック値まとめ（notes/circuits.md を編集して更新）

## 基本素子のインピーダンス・アドミタンス [1. 素子]

| 素子 | インピーダンス $Z$ | アドミタンス $Y$ | 直流 ($\omega=0$) | 高周波 ($\omega\to\infty$) | 電圧の位相 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **抵抗 $R$** | $Z_R = R$ | $Y_R = \dfrac{1}{R}$ | $R$ | $R$ | $0^\circ$（同相） |
| **インダクタ $L$** | $Z_L = j\omega L$ | $Y_L = \dfrac{1}{j\omega L}$ | 短絡 ($0$) | 開放 ($\infty$) | $+90^\circ$（進み） |
| **キャパシタ $C$** | $Z_C = \dfrac{1}{j\omega C} = -\dfrac{j}{\omega C}$ | $Y_C = j\omega C$ | 開放 ($\infty$) | 短絡 ($0$) | $-90^\circ$（遅れ） |

> 時間領域：$v_L = L\dfrac{di_L}{dt}$ ／ $i_C = C\dfrac{dv_C}{dt}$　｜　逆回路：$Z_L Z_C = \dfrac{L}{C} = R^2$（$L$ と $C$ がペア）

## 1次回路（RL直列・RC並列） [2. 周波数特性]

$$\frac{V_R}{E_0} = \frac{1}{1 + j\frac{\omega L}{R}}, \qquad \frac{I_R}{I_0} = \frac{1}{1 + j\omega CR}$$

$$H(x) = \frac{1}{1 + jx} \implies |H| = \frac{1}{\sqrt{1+x^2}},\quad \arg H = -\arctan x$$

- $x = 0$：$1,\ 0^\circ$
- $x = 1$（遮断点）：$\dfrac{1}{\sqrt{2}},\ -45^\circ$（RL直列 $\omega_L = \frac{R}{L}$ ／ RC並列 $\omega_C = \frac{1}{CR}$）
- $x \to \infty$：$0,\ -90^\circ$

## 偏角・$\arctan$ の計算ルール [3. 計算基本]

$$\frac{r_1 e^{j\theta_1}}{r_2 e^{j\theta_2}} = \frac{r_1}{r_2}e^{j(\theta_1 - \theta_2)} \implies \arg\!\left(\frac{A}{B}\right) = \arg A - \arg B$$

$$\arg(a + jb) = \arctan\!\left(\frac{b}{a}\right) \quad (a > 0)$$

- $\arctan(0) = 0^\circ$ ／ $\arctan(1) = 45^\circ$ ／ $\arctan(\infty) = 90^\circ$
- $\arctan = \tan^{-1}$（傾きから角度を逆算。$\frac{1}{\tan}$ ではない）
