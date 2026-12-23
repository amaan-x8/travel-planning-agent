# Travel Planning Agent

**Turns a one-line trip request into a flight, hotel and day-by-day plan that fits the budget.**

A Python prototype of a multi-step agent workflow. If the first plan costs too much, it tightens the limits and searches again.

> Prototype. Hotel and flight data is sample data, and request parsing is rule-based.

---

## What it does

Type a request like this:

> Plan a 10-day trip to Japan in April under $3,000 for 2 people, focused on food and culture.

It returns:

| | |
|---|---|
| Flight | Korean Air, JFK to NRT, 1 stop: **$1,060** |
| Hotel | APA Hotel Asakusa, 3 stars, rated 4.1: **$1,500** |
| Total | **$2,560 of $3,000** |
| Itinerary | 10 days, built around food and culture |

---

## How it works

```
Trip request
     │
     ▼
Trip Planner        destination, days, budget, travelers, interests
     │
     ▼
Hotel Search  ┐
Flight Search ┘     options under the current price limits
     │
     ▼
Budget Optimizer    scores each hotel and flight pair
     │
     ├── within budget ──► final plan
     │
     └── over budget ────► tighten limits and search again (up to 3 passes)
```

| Step | What it does | File |
|---|---|---|
| Trip Planner | Pulls the trip details out of plain text | `agents/trip_planner.py` |
| Hotel Search | Finds hotels under the nightly limit | `agents/hotel_search.py` |
| Flight Search | Finds flights under the per-person limit | `agents/flight_search.py` |
| Budget Optimizer | Scores pairs on cost and hotel rating, and runs the retry loop | `agents/budget_optimizer.py` |
| Orchestrator | Runs the steps in order and builds the final plan | `orchestrator.py` |

---

## The retry loop

Each pass sets a lower limit for hotels and flights. The last pass also allows budget airlines.

| Pass | Hotel limit | Flight limit | Budget airlines |
|---|---|---|---|
| 1 | 40% of budget | 50% of budget | No |
| 2 | 30% of budget | 40% of budget | No |
| 3 | 22% of budget | 33% of budget | Yes |

If an earlier pass found a plan that was over budget, the app shows it and says so. If nothing fits, it asks for a higher budget or different dates.

---

## Product decisions

- **The budget is a hard limit.** The app checks it in code, so a plan can't be marked as within budget when it isn't.
- **The search explains itself.** The app shows the limits used in each pass and how many options it found.
- **Each step is separate.** Any one of them can be replaced, such as sample data with a live API, without rewriting the rest.

---

## Run it

```bash
git clone https://github.com/amaan-x8/travel-planning-agent
cd travel-planning-agent
python -m venv venv && source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

No API keys needed.

---

## Next

- Use an LLM to understand less structured requests
- Connect live flight and hotel data
- Let people revise a plan ("make it cheaper", "direct flights only")
- Add tests that score plan quality

---

Built with Python and Streamlit.
