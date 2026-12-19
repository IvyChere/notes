我们假设：

1. 内球与外球均发生纯滚动，不存在滑动
2. 忽略液面晃动
3. 内部重球在运动过程中几乎贴底，即$\beta \approx 0, \ \dot{\beta} \approx 0$
4. 外部的阻力恒定

我们选取如下的广义坐标：

1. $$φ$$：外球滚动角度；
2. $$β$$：内球球心相对**重力方向**的偏角；β=0 在最低点；

右：

符号约定.png

---

我们可以给出体系的总动能
$$
T=\frac12J\dot\phi^2+B(\beta)\dot\phi\dot\beta+\frac12C_\beta\dot\beta^2
$$
其中
$$
J=(M_s+m_b)R^2+I_s+\frac{I_bR_i^2}{r^2},
$$

$$
B(\beta)=m_baR\cos(\alpha+\beta)+\frac{I_bR_ia}{r^2},\qquad
C_\beta=a^2\left(m_b+\frac{I_b}{r^2}\right).
$$

与势能
$$
V=-Dφ-W_b a \cosβ，D=MgR \sinα ， W_b=(m_b-m_d)g
$$

---

考虑广义力，由欧拉拉格朗日方程可以得到：
$$
J\ddot\phi+B\ddot\beta-m_baR\sin(\alpha+\beta)\dot\beta^2
=D-T_0-b_{\rm eff}\dot\phi,
$$

$$
B\ddot\phi+C_\beta\ddot\beta+W_ba\sin\beta=Q_\beta.
$$

由于我们取$\beta \approx 0$​，故
$$
J\ddot\phi+b_{\rm eff}\dot\phi+T_0=D.
$$
稳定时：
$$
\boxed{v_\infty=\frac{R(D-T_0)}{b_{\rm eff}}
=\frac{MgR^2}{b_{\rm eff}}\sin\alpha-\frac{RT_0}{b_{\rm eff}}}
$$
当斜坡角度接近$\alpha = \arcsin \dfrac{T_0}{MgR}$时，$v_{\infin} \rightarrow 0$，蜗牛球缓慢运动。

---

通过我们这个模型，我们也可以得出蜗牛球不均匀的运动速度

8.0度_无接缝模型_vt.png
