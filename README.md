# INN Hotels: predicting reservation cancellations

Code for the report *Hotel cancellation prediction* (Group 31, Data Science and AI for Business). The report explains the method and the results; this repository holds the code behind them.

| File | Contents |
| --- | --- |
| `hotel_cancellation_model_final.ipynb` | the notebook, saved with all its outputs; its headings use the report's section numbers |
| `data/Hotel Reservations.csv` | the INN Hotels reservations (36,275 bookings) |
| `saved_results/` | results of the slow steps (tuning and cross-validation), so the notebook runs in a few minutes |
| `requirements.txt` | the package versions used (Python 3.14) |

## Run it

```
python -m venv .venv
.venv\Scripts\activate            (Windows; on macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
jupyter notebook hotel_cancellation_model_final.ipynb
```

Set `RUN_ALL = True` in the first code cell to recompute every saved result (about 15 hours on a laptop).
