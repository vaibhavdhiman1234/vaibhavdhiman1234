<img src="./observatory.svg" width="100%" alt="Vaibhav Dhiman • Agentic AI / Machine Learning • Open to internships">

<p align="center">
<a href="#projects"><b>Projects</b></a>　·　<a href="#toolkit"><b>Toolkit</b></a>　·　<a href="https://github.com/vaibhavdhiman1234?tab=repositories"><b>Repositories ↗</b></a>　·　<a href="https://www.linkedin.com/in/vaibhav-dhiman-308b56282/"><b>LinkedIn ↗</b></a>
</p>

## `whoami`

I'm **Vaibhav Dhiman**, a Computer Engineering student at **Thapar Institute of Engineering & Technology** (Class of 2028).

> What happens when an AI agent makes the right decision, but the world changes before it acts?

That question led me to build **ToolTruth**. I also work on detecting changes in the data that machine learning models rely on.

## `projects`

<img src="./branches.svg" width="100%" alt="ToolTruth checks an agent’s action. DriftWatch monitors input changes. Emergency Response checks access to reports.">

### ToolTruth

I built a gateway that checks the current state of a system before an AI agent can change it. I tested it on **75 tasks** across inventory, bookings and software deployments.

`Python` `FastAPI` `Pydantic` `SQLAlchemy`

**Try a test case.** An agent saw a free seat at 10:04. The hold ended at 10:05. At 10:06, the agent asks to confirm it. What should the gateway do?

<details>
<summary><b>A &nbsp; Run the confirmation</b></summary>

The seat was available two minutes ago. The hold has since expired, so a different customer could have booked it. The earlier check can't authorize this action.

</details>

<details>
<summary><b>B &nbsp; Block the confirmation and inspect the trace</b></summary>

ToolTruth blocks the request. The agent needs a new hold before it can confirm the booking.

<img src="./decision.svg" width="100%" alt="The agent asks ToolTruth to confirm. ToolTruth reads the hold, sees it expired at 10:05, blocks the request at 10:06 and logs the decision.">

I recorded the rule outcome, timestamp and state version for each decision. I also simulated duplicate calls and updates that arrived out of order.

</details>

### DriftWatch

I built a pipeline to track data drift and model performance on the Electricity dataset. I used ADWIN to monitor changes over time and Kolmogorov–Smirnov tests to compare feature distributions.

`Python` `pandas` `scikit-learn` `ADWIN`

<details>
<summary><b>Would I retrain a model after a drift alert?</b></summary>

First I’d compare the model's predictions with actual outcomes before and after the alert. If performance stayed steady, I’d keep monitoring. If it dropped, I’d check for data quality problems before testing a replacement on recent examples.

</details>

### Emergency Response System

I co-developed a platform for reporting and tracking emergencies. My part was validating incoming reports and checking who could access incident records.

`FastAPI` `PostgreSQL` `Redis` `JWT`

<details>
<summary><b>Why separate the right to report from the right to read?</b></summary>

Someone who files a report needs a way to submit it. Giving them access to every incident would expose other people's reports. Checking the two actions separately lets the API enforce that distinction.

</details>

## `toolkit`

<img src="./stack.svg" width="100%" alt="Languages — Python, C++, SQL, Java. Machine learning — scikit-learn, pandas, NumPy, Jupyter. APIs — FastAPI, Pydantic, SQLAlchemy. Storage — PostgreSQL, Redis, SQLite, MySQL.">

## `now`

- Exploring how retrieval-augmented generation helps AI agents use evidence from documents.
- Practising data structures and algorithms in C++.
- Looking for **2027 internships** in software engineering and applied AI.

**Working on AI agents or ML monitoring?** [Let's connect on LinkedIn ↗](https://www.linkedin.com/in/vaibhav-dhiman-308b56282/) · [Back to top ↑](#whoami)
