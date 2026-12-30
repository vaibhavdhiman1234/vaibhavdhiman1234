<img src="./signal.svg" width="100%" alt="Vaibhav Dhiman · Agentic AI and Machine Learning · Open to internships">

<p align="center">
  <a href="https://www.linkedin.com/in/vaibhav-dhiman-308b56282/"><b>LinkedIn ↗</b></a> &nbsp; · &nbsp;
  <a href="https://github.com/vaibhavdhiman1234?tab=repositories"><b>Repositories ↗</b></a> &nbsp; · &nbsp;
  <a href="#toolkit"><b>Toolkit ↓</b></a>
</p>

I'm **Vaibhav**, a Computer Engineering student at **Thapar Institute of Engineering & Technology** (2028). I build Python APIs and study how AI systems behave when the data they rely on changes.

I'm looking for **2027 software engineering and applied AI internships**. Right now, I'm exploring retrieval-augmented generation and solving data structures and algorithms problems in C++.

## Selected projects

<p align="center">
  <a href="#tooltruth"><img src="./hold-link.svg" width="32%" alt="Jump to ToolTruth"></a>
  <a href="#driftwatch"><img src="./drift-link.svg" width="32%" alt="Jump to DriftWatch"></a>
  <a href="#emergency-response-system"><img src="./report-link.svg" width="32%" alt="Jump to Emergency Response System"></a>
</p>

### ToolTruth

I built a FastAPI gateway that checks whether an AI agent's action is still valid before it runs. I tested it on **75 tasks** across bookings, inventory and software deployments.

**You’re the gateway.** A seat hold expires at 10:05. At 10:06, the agent tries to confirm the booking using an earlier availability check. Pick a response.

<details>
<summary><b>A · Confirm the booking</b></summary>

The earlier check only tells us the seat *was* available. Another customer could have reserved it since then. Confirming now risks a double booking.

</details>

<details>
<summary><b>B · Block the request and check again</b></summary>

That's the rule I implemented. The hold has expired, so the agent needs a fresh reservation before it can confirm.

<img src="./hold.svg" width="100%" alt="The hold expires at 10:05. An attempted confirmation at 10:06 is blocked.">

I logged each decision with its timestamp and state version so a developer can retrace what happened. I also simulated duplicate requests and updates arriving out of order.

</details>

### DriftWatch

I built a Python pipeline to monitor changes in the Electricity dataset. I used ADWIN to track changes over time and Kolmogorov–Smirnov tests to compare feature distributions.

<details>
<summary><b>The inputs shifted. Should I retrain the model?</b></summary>

<img src="./drift.svg" width="100%" alt="Illustration of a feature distribution shifting between two windows.">

I’d first compare predictions against actual outcomes in both windows. A shift in inputs can leave accuracy unchanged. If performance has dropped, I’d check for data quality issues and test a replacement on recent examples before switching models.

</details>

### Emergency Response System

I co-developed a platform for reporting and tracking emergencies. My work focused on validating incoming reports and controlling access to incident records.

<details>
<summary><b>Can someone submit a report without seeing every incident?</b></summary>

Yes. Submitting a report and reading incident records are separate permissions. The API can accept a valid report while restricting who can view the details.

<img src="./report.svg" width="100%" alt="Check report fields, verify the user's role and limit record visibility.">

</details>

## Toolkit

| Area | What I use |
| --- | --- |
| Languages | Python · C++ · SQL · Java |
| APIs and storage | FastAPI · Pydantic · SQLAlchemy · PostgreSQL · Redis · SQLite |
| Machine learning | scikit-learn · pandas · NumPy · Jupyter |
| Development | Git · GitHub · AWS fundamentals |

**Working on AI agents or backend systems?** [Let's connect on LinkedIn ↗](https://www.linkedin.com/in/vaibhav-dhiman-308b56282/) · [Back to projects ↑](#selected-projects)
