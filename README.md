# Intelligent control of a PMSM

I used a simulated permanent-magnet synchronous motor to explore how neural networks and predictive controllers generate motor voltage commands. The notebooks cover adaptive current tracking, nonlinear model predictive control, LSTM identification, and a Soft Actor-Critic experiment.

**Mahsa Panjehbashi · Amirkabir University of Technology · Spring 2025**  
BSc Electrical Engineering coursework for *Special Topics (Intelligent Control and Fault Diagnosis)*.

![Revised RBF controller tracking sinusoidal q- and d-axis current references](figures/rbf-current-tracking.png)

## Experiments

| Notebook | What it shows |
| --- | --- |
| [MLP current control](notebooks/01_mlp_current_control.ipynb) | A from-scratch neural controller updates its weights online from current errors. |
| [RBF current control](notebooks/02_rbf_current_control.ipynb) | A radial basis function controller and a separate online current predictor. |
| [Nonlinear MPC](notebooks/03_nonlinear_mpc.ipynb) | Receding-horizon control with an analytical motor model and bounded voltage commands. |
| [LSTM identification](notebooks/04_lstm_identification.ipynb) | One-step state prediction from sequences collected in open-loop simulation. |
| [Soft Actor-Critic](notebooks/05_sac_control.ipynb) | A continuous-action agent learns two voltage commands from a tracking reward. |

## Run locally

Use Python 3.11 or 3.12. Start with the RBF notebook, which runs on CPU and generates its own signals.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

For the LSTM and SAC notebooks, install `requirements-learning.txt` in the same environment. Run each notebook from a clean kernel. The full MPC example solves an optimization problem at each simulation step and takes longer than the MLP and RBF examples.

The [engineering report](docs/engineering-report.md) explains the motor model, course results, and verification of the revised experiments. For the diagnosis assignments from the same course, see [PMSM Fault Diagnosis](https://github.com/pawnsa-netizen/pmsm-fault-diagnosis).
