# mis-helpdesk
MIS Help Desk Dashboard
# MIS Helpdesk Dashboard

## Overview

This project is a dashboard for tracking computer help requests. Users can send a ticket when something is broken, and the helpdesk team can see and fix it. The system shows how many tickets there are, how fast they are solved, and who is working on them. It makes everything organized and easy to understand.

## Features

* **Sidebar Filters:** Filter tickets by date, priority, agent, and status
* **KPI Cards:** See total tickets, median resolution time, and SLA breaches
* **Charts:** Weekly ticket volume (line chart) and tickets by agent/priority (bar charts)
* **Data Table:** View filtered tickets with a **Download CSV** button
* **About Section:** Explains project assumptions and data refresh
* Works fast and has no errors

## Files Included

* `streamlit_app.py` – The main app
* `tickets.db` – The database
* `data_generator.py` – Creates sample tickets
* Process Map (PNG + .drawio)
* ER Diagram (PNG + .drawio)
* Governance Memo (PDF)
* `requirements.txt` – Libraries needed

## How to Run

1. Go to [Streamlit](https://share.streamlit.io)
2. Sign in with GitHub
3. Click **New app**, select this repository, branch `main`, and main file `streamlit_app.py`
4. Click **Deploy**

## Notes

* No personal data is used.
* Filters, KPIs, charts, and CSV export all work.
* The app is easy to use for non-technical users.

---

You can copy all of that, then:

1. In your GitHub repo, click **Add file → Create new file**
2. Name it `README.md`
3. Paste this text
4. Scroll down, type `Add README.md` in the commit message
5. Click **Commit new file**

After that, your repo is fully ready for **Streamlit deployment**.

If you want, I can **walk you step by step through deploying this to Streamlit next**. Do you want me to do that?
