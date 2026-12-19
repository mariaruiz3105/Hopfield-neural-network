# 2D Hopfield Neural Network Simulation

C++ and Python implementation of a 2D Hopfield associative memory network using Metropolis Monte Carlo dynamics. The project explores pattern retrieval from noisy or random initial states, thermal phase transitions, and network storage capacity.

> **Note:** The full technical report (`Hopfield_María-Ruiz.pdf`) is written in Spanish.

## Key Features & Results
- **Monte Carlo Simulation (C++):** Simulates spin-lattice dynamics with Hebbian learning weights, optimizing local energy-update calculations for large grids.
- **Pattern Retrieval & Phase Transitions:** Tracks the overlap parameter $m(t)$ against Monte Carlo steps and temperature $T$ for single-pattern and three-pattern memories, starting from both random (`aleatorio/`) and deformed (`con_deformacion/`) initial states.
- **Storage Capacity:** Evaluates the maximum number of retrievable patterns as a function of network size, reproducing the theoretical storage limit within ~10%.
- **Visualization (Python):** Automated plotting of overlap curves and animation of the 2D lattice evolution across temperatures.

![Phase transition](un_patron/con_deformacion/GIFS30/im1_T0.0160.gif)
![Storage capacity](muchos_patrones/nombre_de_tu_grafica.png)

## Selected Results

![Phase transition](ruta/a/figura4_m_vs_T.png)
*Overlap $|m|$ vs. temperature $T$ after 150 Monte Carlo steps for a single stored pattern ($128 \times 128$ lattice), showing the order–disorder phase transition around $T_c \approx 0.021$ for both random and 30% deformed initial states.*

![Storage capacity](ruta/a/figura10_capacidad.png)
*Number of recalled patterns ($|m^\mu| > 0.75$) vs. stored patterns for a 400-neuron network ($N = 20$, $T = 0.0001$). Memory collapses around $P_c \approx 50$ ($\alpha_c = 0.125$, within ~9.4% of the theoretical thermodynamic limit $\alpha_c \approx 0.138$).*


## Repository Structure

```text
.
├── Hopfield_María-Ruiz.pdf   # Full project report (in Spanish)
├── animacion.py              # Script to animate lattice evolution at different temperatures
├── im1*, im2*, im3*          # Input binary patterns
├── un_patron/                # Single-pattern retrieval (C++ code, data, plots & animations)
│   ├── aleatorio/            # Outputs starting from random initial configurations
│   └── con_deformacion/      # Outputs starting from noisy/deformed patterns
├── tres_patrones/            # Three-pattern retrieval (same structure as un_patron/)
│   ├── aleatorio/
│   └── con_deformacion/
└── muchos_patrones/          # Storage capacity analysis (C++ code, data & plotting script)
```

### Code Overview
- **Main Hopfield simulations (`un_patron/`, `tres_patrones/`):** Generate `s_historial_T_[T].txt` (full lattice history for animations) and `m_T_[T].txt` (overlap vs. Monte Carlo steps).
- **Temperature-sweep variants (`guardar_m_T*.cpp`):** Compute the overlap across many temperatures (`m_vs_T.txt`) without writing the full spin matrix $s$ at each step to speed up execution and avoid large output files
- **Plotting scripts (`*.py`):** Generate the overlap vs. Monte Carlo steps and overlap vs. temperature figures included in the report.




<!-- Este repositorio contiene el código fuente, los datos de salida y las animaciones correspondientes. Está organizado en tres carpetas correspondientes a cada apartado de resultados del informe: un_patron, tres_patrones y muchos_patrones. Fuera de esas carpetas se encuentra animacion.py, usado para animar la evolución del sistema para varias temperaturas, los 3 archivos que empiezan por im1, im2, im3 que son los patrones utilizados y el informe Hopfield_María-Ruiz.pdf 

En las dos primeras carpetas un_patron y tres_patrones están los códigos correspondientes en C++ del modelo de Hopfield, con el cual se obtuvieron los datos s_historial_T_[temperatura].txt y m_T_[temperatura].txt para hacer la animación de la evolución del sistema y para realizar la gráfica del solapamiento frente a los pasos Monte Carlo. El .cpp que empieza por guardar_m_T es una variación del anterior para obtener el solapamiento a muchas temperaturas y no tener que guardar la matriz s en cada paso, los datos obtenidos están en m_vs_T.txt. Los datos obtenidos y animaciones se encuentran en las carpetas aleatorio y con_deformacion dependiendo de cuál era el patrón inicial. Para obtener las gráficas del informe del solapamiento frente a los pMc o frente a la temperatura T basta con ejecutar los archivos .py.

En la carpeta muchos_patrones se encuentra el código en C++ utilizado junto a los datos obtenidos y al código en python para realizar la gráfica. -->
