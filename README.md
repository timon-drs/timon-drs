## Hi, I'm Timon

Energy engineering student (M.Sc., RWTH Aachen), currently on exchange at EPFL. I work across the energy system, from heat pumps and battery storage to control and mathematical optimization. I look for the solution that runs stably in the real system, not the most complex one.

### Research and engineering work

- **Beyond PID** (EPFL Automatic Control Lab, ongoing): neural-network controllers that improve a PI loop on an industrial coffee roaster while preserving stability.
  - Process model in Python, validated in Simulink.
  - PI controller tuned with SIMC and tested for robustness with Monte Carlo runs.
  - Interim result: the neural controllers track the reference better in every test scenario.
- **Rule-based predictive control** (E.ON Energy Research Center, RWTH): a controller for a heat pump with buffer and battery storage. It reaches about 90 % of the MPC result without solving an optimization at runtime (Modelica, Python).
- **Bachelor thesis, grade 1.0:** thermal comfort when the grid operator curtails heat pumps (§ 14a EnWG). Model predictive control (MPC) keeps the rooms comfortable with up to 75 % less battery capacity than fuzzy control.

### Projects

Built with Claude Code and Git.

- **[Espresso Tracker](https://github.com/timon-drs/espresso-tracker)**: espresso dial-in tool with a rule-based coach that brackets the optimal grind and adapts the brew ratio per bean. [Live demo](https://timon-drs.github.io/espresso-tracker/?demo)
- **[French Verb Trainer](https://github.com/timon-drs/french-a1-trainer)**: generates sentences across four tenses and checks the answers, with tolerance for missing accents. Still used in class at RWTH Aachen. [Live demo](https://timon-drs.github.io/french-a1-trainer/)
- **Fitness Coach**: personal AI training coach on Telegram (Cloudflare Workers, Claude API, weather and Polar data, web dashboard). Private.
### Tools

Python (NumPy, PyTorch) · Modelica/Dymola · MATLAB/Simulink · EnergyPlus/OpenStudio

### Background

- **M.Sc. Energy Engineering**, RWTH Aachen (2026–2028), with an exchange semester at EPFL Lausanne.
- **B.Sc. Business Administration and Mechanical Engineering**, with an exchange semester at NUS Singapore.
