# Engineering report | Intelligent PMSM control

**Mahsa Panjehbashi · Special Topics (Intelligent Control and Fault Diagnosis) · Spring 2025**  
Amirkabir University of Technology | Instructor: Dr. Farzaneh Abdollahi

## System and objective

The course asked us to select a nonlinear system, define its states, inputs and outputs, adapt the lab algorithms, and review tracking, input effort and learning behavior. I selected a permanent-magnet synchronous motor (PMSM). Its electrical dynamics couple the two current axes through rotor speed. The mechanical dynamics link generated torque to speed.

| Quantity | Variables |
| --- | --- |
| State | q-axis current $i_q$, d-axis current $i_d$, mechanical angular speed $\omega$ |
| Input | q- and d-axis voltages $u_q, u_d$ |
| Model | Electrical winding resistance and inductances, magnet flux linkage, pole pairs, viscous friction, and rotor inertia |
| Comparison evidence | Time-aligned reference and simulated traces, commanded voltage, training loss or episode return |

The simulations order states as `[iq, id, omega]` and commands as `[uq, ud]`. In the chosen dq convention, the q-axis voltage balances resistance, inductance, cross-coupling and magnet back-EMF. The d-axis equation includes the corresponding cross-coupling term. Electromagnetic torque contains a magnet term proportional to $i_q$ and a reluctance term proportional to $(L_d-L_q)i_di_q$. The latter is zero for these equal-inductance examples. The experiments use different motor settings and reference signals, so a single cross-method ranking would require a shared plant and scenario.

```mermaid
flowchart LR
    R["Current and speed references"] --> C["Controller or learned policy"]
    C -->|"dq voltages"| P["Nonlinear PMSM simulation"]
    P -->|"Currents and speed"| C
    P --> E["Tracking and voltage plots"]
```

## Implementation and findings

| Method | Design and verification |
| --- | --- |
| MLP | A 6–16–2 network generates the two voltages from motor state and references. The revised update keeps separate signed errors for the two current axes. A seeded 5 s run gave current RMSE of **0.126 A** (q) and **0.035 A** (d). The tracking loss uses the current axes. |
| RBF | The submitted controller normalized individual rows to zero and logged overflow. The revised experiment uses fixed input scales, fixed Gaussian centers, and normalized online weight updates. Current control uses local voltage sensitivity, and the identifier independently predicts next-step currents. The seeded 5 s run gave **0.051 A** (q) and **0.014 A** (d), with peak commands of **1.81 V** and **0.54 V**. The revision changes the learning rule and these values describe the revised run. |
| Nonlinear MPC | CasADi and IPOPT predict the analytical plant using RK4. The course settings use a 60-step prediction horizon, 30 free command steps, 1 ms integration and ±20 V bounds per axis. The public notebook aligns the flux sign convention in numerical and symbolic dynamics and checks solver success. The full 3 s rerun gave **1.176 A** q-axis RMSE, **0.00045 A** d-axis RMSE and **0.955 rad/s** speed RMSE. The q-axis command reached the 20 V bound. The current and speed targets are specified independently. The optimizer trades errors when the targets are incompatible with the motor dynamics. |
| LSTM | Multistep voltage signals excite the simulated motor. Separate LSTMs predict next state from windows of 20 samples. The outputs in this dataset are the full state, so the observer experiment measures prediction with full simulated measurements. Validation uses the last simulation trajectory. The submitted analytical MPC and the LSTM experiment are separate. |
| SAC | The original notebook trains a stochastic actor with twin critics and a value network. Its nominal episodes span 200 steps at 1 ms and the squared speed error has a small weight. The saved course run showed returns improving over training with substantial critic-loss variation. The revision initializes the target network after building the model and makes bounded-action sampling compatible with the local TensorFlow setup. |

![Three-state tracking from the revised nonlinear MPC run](../figures/mpc-tracking.png)

**Verification.** The MLP, revised RBF and full analytical MPC simulations were executed. The LSTM and SAC notebooks were checked as Python source. Their revised training runs have yet to be reproduced.

The MLP and RBF RMSE values use post-step motor currents and the corresponding reference at that timestamp. Their results are specific to the illustrated run. The plant uses averaged voltages and ideal state information. The notebooks provide simulation evidence, with no timing, inverter switching, or motor hardware measurements.

## Sources and attribution

The PMSM adaptations and reports are my Spring 2025 course work. The methods build on the course teaching materials prepared under Dr. Farzaneh Abdollahi, including Mahdi Shahrajabian’s RBF, RNN-MPC and SAC labs. The public revision is documented alongside each experiment.

- Enrico Terzi, Fabio Bonassi, Marcello Farina and Riccardo Scattolini, *Learning Model Predictive Control with Long Short-Term Memory Networks*. [Paper](https://arxiv.org/abs/1910.04024)
- Tuomas Haarnoja et al., *Soft Actor-Critic: Off-Policy Maximum Entropy Deep Reinforcement Learning with a Stochastic Actor*, ICML 2018. [Paper](https://proceedings.mlr.press/v80/haarnoja18b.html)
