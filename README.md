# fermi-surfaces-mlx

Tracks the Fermi surface of an anisotropic tight-binding band as filling changes. Counts every Bloch state on an Apple GPU with MLX and checks against theory.

<p align="center">
  <img src="fermi_surface.gif" alt="Fermi surface as the band fills" width="480">
</p>

Coloured by group velocity. Topology changes at $n = 0.139$, $0.700$, $1.300$ and $1.861$ electrons per cell.

## Run

Needs an Apple silicon Mac and Python 3.12+.

```bash
git clone https://github.com/kv2304/fermi-surfaces-mlx.git
cd fermi-surfaces-mlx
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python surface.py
```

Prints the checks, saves `fermi_surface.gif` and opens the animation.

## Using MLX

$g(E)$ is a histogram of $E(\mathbf{k})$ over the Brillouin zone.

| Grid | States | Error against (3) | GPU | CPU |
|---|---|---|---|---|
| 64³ | 2.6 × 10⁵ | 3.6% | 2 ms | 5 ms |
| 128³ | 2.1 × 10⁶ | 0.9% | 6 ms | 35 ms |
| 256³ | 1.7 × 10⁷ | 1.3% | 19 ms | 0.27 s |
| 512³ | 1.3 × 10⁸ | 1.2% | 0.09 s | 2.2 s |

Error is over $E - E_0 < 0.1 t_x$. Times are on an M2.

## Equations

Simple cubic lattice, $t_x = t_y$, $t_z = 0.4 t_x$, $k_BT = 0.01 t_x$.

```math
E(\mathbf{k}) = -2t_x \cos(k_x a) - 2t_y \cos(k_y a) - 2t_z \cos(k_z a) \qquad (1)
```

```math
m_i = \frac{\hbar^2}{2 t_i a^2}, \qquad m^* = (m_x m_y m_z)^{1/3} \qquad (2)
```

```math
g(E) = \frac{a^3}{4\pi^2}\left(\frac{2m^*}{\hbar^2}\right)^{3/2}(E - E_0)^{1/2} \qquad (3)
```

```math
n = 2\int \frac{g(E)}{e^{(E - \mu)/k_B T} + 1}\, dE \qquad (4)
```

```math
\mathbf{v} = \frac{1}{\hbar}\nabla_{\mathbf{k}} E \qquad (5)
```

(2) and (3) hold near the band minimum $E_0$. The surface drawn is $E(\mathbf{k}) = \mu(n)$. Follows Singleton, *Band Theory and Electronic Properties of Solids*.
