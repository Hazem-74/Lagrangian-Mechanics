# Lagrangian Mechanics Simulations

This repository contains a collection of Jupyter notebooks that explore various classical mechanics problems using the Lagrangian formalism. Lagrangian mechanics provides an elegant and powerful framework for deriving equations of motion for complex systems, particularly advantageous for systems with constraints or multiple degrees of freedom.

The project demonstrates the derivation of Lagrangians, application of Euler-Lagrange equations, and numerical integration to simulate and visualize the dynamics of several fundamental physical systems.

---

## Table of Contents

*   [Project Overview](#project-overview)
*   [Notebook Summaries](#notebook-summaries)
    *   [Gyroscope.ipynb](#gyroscopeipynb)
    *   [Charged-Particle.ipynb](#charged-particleipynb)
    *   [Spring-Pendulm.ipynb](#spring-pendulmipynb)
    *   [Double-Pendulm.ipynb](#double-pendulmipynb)
*   [Getting Started](#getting-started)
    *   [Requirements](#requirements)
    *   [Installation](#installation)
    *   [How to Run the Notebooks](#how-to-run-the-notebooks)
*   [Author](#author)
*   [License](#license)

---

## Project Overview

This project focuses on applying the principles of Lagrangian Mechanics to solve and simulate several classical physics problems. Each Jupyter notebook guides the user through:
1.  **Defining Generalized Coordinates**: Choosing appropriate coordinates to describe the system's configuration.
2.  **Formulating the Lagrangian**: Deriving the kinetic and potential energies and constructing the Lagrangian $ \mathcal{L} = T - V $.
3.  **Deriving Equations of Motion**: Applying the Euler-Lagrange equations $ \frac{d}{dt} \left( \frac{\partial \mathcal{L}}{\partial \dot{q}_i} \right) - \frac{\partial \mathcal{L}}{\partial q_i} = 0 $ to obtain coupled differential equations.
4.  **Numerical Integration**: Solving the derived equations of motion using numerical methods.
5.  **Visualization**: Plotting the system's behavior, phase space, energy conservation, and generating animations of the physical motion.

The notebooks use `sympy` for symbolic differentiation and `scipy.integrate.solve_ivp` for numerical solutions, along with `matplotlib` for plotting and animations.

---

## Notebook Summaries

### Gyroscope.ipynb

This notebook investigates the intricate motion of a **gyroscope (spinning top)**.

*   **Purpose**: To model and visualize the precession, nutation, and spin of a rigid body under gravity.
*   **Methods**:
    *   The Lagrangian is formulated using **Euler angles** ($ \theta $, $ \phi $, $ \psi $) as generalized coordinates.
    *   Symbolic differentiation with `sympy` is employed to derive the non-linear Euler-Lagrange equations.
    *   The system's differential equations are numerically integrated using `scipy.integrate.solve_ivp`.
*   **Main Logic**: The core involves expressing the kinetic and potential energies in terms of Euler angles, then solving the resulting coupled, non-linear ODEs to observe characteristic gyroscopic phenomena.
*   **Key Outputs**: Plots of Euler angles and angular velocities over time, phase space diagrams, verification of energy conservation, and a 3D animation (`gyroscope_smooth.gif`) showing the gyroscope's complex motion.

### Charged-Particle.ipynb

This notebook simulates the trajectory of a **charged particle in a specified electromagnetic field**.

*   **Purpose**: To demonstrate how the Lorentz force can be derived from a Lagrangian and simulate particle motion in electric and magnetic fields.
*   **Methods**:
    *   The notebook establishes the Lagrangian for a charged particle in an electromagnetic field using scalar potential $ \phi $ and vector potential $ \mathbf{A} $.
    *   A uniform magnetic field $ \mathbf{B} $ (via $ \mathbf{A} $) and a uniform electric field $ \mathbf{E} $ (via $ \phi $) are defined.
    *   Electric and magnetic fields are numerically computed from their respective potentials using finite differences.
    *   The equations of motion are expressed in terms of the Lorentz force, and numerically solved using `scipy.integrate.solve_ivp`.
*   **Main Logic**: The fundamental concept is representing electromagnetic forces within the Lagrangian framework using potentials. The notebook then proceeds to simulate and visualize the particle's helical trajectory and motion in phase space.
*   **Key Outputs**: 3D trajectory plots, 2D projections, velocity space plots, phase space plots ($ x $ vs $ v_x $, $ y $ vs $ v_y $), and GIF animations showing the particle's trajectory (`charged_particle_trajectory.gif`), velocity space (`charged_particle_motion_with_phasespace.gif`), and phase space evolution (`charged_particle_phase_space.gif`).

### Spring-Pendulm.ipynb

This notebook analyzes the dynamics of a **spring pendulum system**.

*   **Purpose**: To model a mass attached to a spring, oscillating in a vertical plane, combining harmonic motion with pendulum swings.
*   **Methods**:
    *   The system's configuration is described using **polar coordinates** ($ r(t) $, $ \theta(t) $).
    *   The Lagrangian is formulated from the kinetic and potential energies (gravitational and spring potential).
    *   Euler-Lagrange equations are derived symbolically using `sympy`.
    *   The resulting coupled ODEs are solved numerically with `scipy.integrate.solve_ivp`.
*   **Main Logic**: The combined effect of spring force and gravity leads to interesting radial and angular oscillations. The notebook captures these dynamics through numerical simulation and visualization.
*   **Key Outputs**: Plots of radial displacement $ r(t) $ and angular displacement $ \theta(t) $ over time, an energy conservation plot, phase space diagrams ($ r $ vs $ p_r $, $ \theta $ vs $ p_\theta $), and an animation (`spring_pendulum.gif`) of the pendulum's motion.

### Double-Pendulm.ipynb

This notebook simulates the **chaotic motion of a double pendulum**.

*   **Purpose**: To explore the complex, non-linear dynamics and sensitive dependence on initial conditions characteristic of a double pendulum.
*   **Methods**:
    *   The system is defined by two angular generalized coordinates ($ \theta_1(t) $, $ \theta_2(t) $).
    *   The Lagrangian is constructed from the kinetic and potential energies of the two masses.
    *   `sympy` is used to derive the highly coupled and non-linear Euler-Lagrange equations.
    *   These equations are numerically integrated using `scipy.integrate.solve_ivp`.
*   **Main Logic**: The double pendulum is a classic example of a chaotic system. The notebook showcases how Lagrangian mechanics can derive these complex dynamics, leading to unpredictable motion over time from seemingly simple initial conditions.
*   **Key Outputs**: Plots of angular displacements $ \theta_1(t) $ and $ \theta_2(t) $ over time, an energy conservation plot, phase space diagrams ($ \theta_1 $ vs $ p_{\theta_1} $, $ \theta_2 $ vs $ p_{\theta_2} $), and an animation (`double_pendulum.gif`) illustrating the chaotic movement.

---

## Getting Started

To run these notebooks and reproduce the simulations, follow the instructions below.

### Requirements

*   **Python 3.x**
*   **Jupyter Notebook** or **JupyterLab**
*   **Required Python Libraries**:
    *   `numpy`
    *   `scipy`
    *   `matplotlib`
    *   `sympy`
    *   `imageio` (for saving GIFs)

### Installation

1.  **Clone the Repository**:
    Open your terminal or command prompt and navigate to the directory where you want to store the project. Then, clone the repository:
    ```bash
    git clone https://github.com/Hazem-74/Lagrangian-Mechanics.git
    ```
2.  **Navigate to the Directory**:
    The Jupyter notebooks are located in a subdirectory.
    ```bash
    cd Lagrangian-Mechanics/Lagrangian Mechanics
    ```
    *(Note: You might consider renaming the `Lagrangian Mechanics` subdirectory for simpler path management, e.g., to `lagrangian-notebooks`)*
3.  **Create a Virtual Environment (Recommended)**:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows, use `venv\Scripts\activate`
    ```
4.  **Install Dependencies**:
    While in the project directory with your virtual environment activated, install the required libraries:
    ```bash
    pip install numpy scipy matplotlib sympy imageio jupyter
    ```
    If you encounter issues with `imageio`, you might need to install `pillow` as well: `pip install pillow`.

### How to Run the Notebooks

1.  **Start Jupyter**:
    From the `Lagrangian Mechanics` directory (where the `.ipynb` files are located), launch Jupyter Notebook or JupyterLab:
    ```bash
    jupyter notebook
    # OR
    jupyter lab
    ```
2.  **Open a Notebook**:
    Your web browser will open, displaying the Jupyter interface. Click on any of the `.ipynb` files (e.g., `Gyroscope.ipynb`) to open it.
3.  **Run Cells**:
    Once a notebook is open, you can execute cells individually by selecting them and pressing `Shift + Enter`, or run all cells in order by selecting `Cell` > `Run All` from the menu bar. The output, including plots and animations (which will be saved as `.gif` files in the notebook's directory), will be generated interactively.

---

## Author

*   Hazem-74 ([GitHub Profile](https://github.com/Hazem-74))

---

## License

This project is open-source and available under the [MIT License](LICENSE).