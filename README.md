# Avocado scab (*Sphaceloma perseae*) risk alert model

Data science project by Bryan Jesús Velázquez Cervantes (Universidad Autónoma Chapingo) for an avocado orchard in the Cherato area, Michoacán, Mexico.

**Open in Colab:** [Avocado_Scab_Model.ipynb](https://colab.research.google.com/github/bryanvlz/Modelo-de-alerta-de-riesgo-de-ro-a-del-aguacate/blob/main/Avocado_Scab_Model.ipynb)

## Files
- `Avocado_Scab_Model.ipynb`: Google Colab notebook with the seven-step data science workflow (problem, data, EDA, model, monitoring, dashboard, decisions).
- `clima_nasa_power.csv`: daily weather 2015–2025 from NASA POWER for the orchard location.

## Data
- **Real:** NASA POWER daily weather (rain, relative humidity, temperature, wind) and one spray prescription from the orchard (names omitted).
- **Simulated:** the tree table used to train the Random Forest is simulated from the real weather and assumptions from the literature. Its results only demonstrate the workflow and do not describe the real scab incidence in the orchard.

## How to run
Open the notebook in Colab, upload `clima_nasa_power.csv` (or let the notebook download it from NASA POWER) and run *Runtime > Run all*.
