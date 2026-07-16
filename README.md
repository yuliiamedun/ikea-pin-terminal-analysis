# IKEA PIN Terminal Deployment — Trend Analysis Dashboard

A Power BI dashboard built during a 2-week data analytics challenge, investigating deployment patterns in IKEA's in-store PIN terminals (point-of-sale card machines) to surface anomalies that could indicate skimming activity or process gaps.

> **Note on data:** The underlying dataset is confidential IKEA business data and is not included in this repository. The `.pbix` file is also not shared, since Power BI files embed the full dataset internally. If you'd like to see the live dashboard, feel free to [contact me](#contact).

## Business Context

IKEA deploys PIN terminals (POS card machines) across multiple locations in-store — self-checkout counters, staffed counters, etc. Each deployment is logged with a serial number, event date, location, and the employee who performed it.

The business problem: if a PIN terminal is compromised (e.g. via skimming, where card data is illegally copied from the magnetic stripe), IKEA's EFT Tracker (Electronic Funds Transfer Tracker) is automatically notified and the terminal is re-deployed. **This "corrupted/re-deployed" flag itself is not captured in the dataset** — only the deployment events are visible (serial number, date, location, employee).

The challenge, set by the client (Marielle's team), was:

> Given only Serial Number, Event Date, Location, and Employee Number — can we detect a pattern in *repeated deployments* that might indicate a compromised terminal, even without direct visibility into which deployments were triggered by corruption?

The brief also specified a concrete compliance requirement: **every PIN terminal is required to be checked twice per week.** Deviations from this schedule were a key signal to investigate — this turned out to be the most important thread in the analysis (see [Key Finding](#key-finding) below).

## Dashboard Overview

The dashboard contains six interactive pages, navigable via a sidebar: Insights (summary), Employees, Locations, Checking Frequency, Event Date Delay, and Time Difference.

![Main Insights page](images/01-insights.png)
*The Insights page summarizes all key findings at a glance.*

## Approach

Using Power BI, I explored the deployment log across three angles the client asked about:

1. **Employee patterns** — is there an employee whose deployments consistently need to be redone?
2. **Terminal patterns** — is a single terminal (by serial number) being deployed repeatedly across different locations or dates?
3. **Compliance with the twice-a-week check requirement** — are terminals actually being checked on the schedule IKEA's own policy requires?

## Findings

### Data coverage and location gaps

![Locations page](images/03-locations.png)

All 59 store locations were never fully checked on a single day — on average, only ~55 of 59 locations were checked per day. Locations were not checked an equal number of times: most were checked 24–26 times over the period, while a few (e.g. *Ret 7*, *HFB 4*) were checked only 2–3 times.

The side-by-side comparison on the right reveals an important discrepancy: the **fact sheet** listed only 2 terminals deployed to multiple locations, but the **actual data** showed significantly more terminals appearing at 2 locations — meaning the compliance documentation undercounts terminal duplication.

![Employees page](images/02-employees.png)

On two separate days, two different employees were both logging terminal checks — but the combo chart shows this had no measurable effect on the total number of terminals checked that day (no correlation between employee count per day and locations covered). Employee 22222 deployed the most terminals overall (255).

### Timestamp anomalies

![Event date delay page](images/05-event-date-delay.png)

The average gap between record date and event date was 2–4 minutes, but some cases were far larger — employee 66666 had a maximum delay of **5,736 minutes (~4 days)** on one deployment. Employee 33333 accounted for the largest number of delays exceeding 4 minutes (9 instances), suggesting a recurring logging issue rather than a one-off.

![Time difference page](images/06-time-difference.png)

In some records, the event date occurred *before* the record date, which shouldn't normally be possible. The location breakdown on the right shows HFB 1 had the most of these errors (4), followed by COW 2 (3) and HFB 3 (3). Employee 33333 had the highest count on the employee side. Most Eco locations (10–19) had zero such errors, suggesting the issue is concentrated in specific non-Eco areas.

### Key Finding

**The client's fact sheet stated only 2 PIN terminals were deployed across multiple locations. The actual data showed significantly more duplication.**

![Checking frequency page](images/04-checking-frequency.png)

The client's policy requires every terminal to be checked **twice per week**. Over the 13-week window (weeks 23–35), that means each location should show 26 checks. The bar chart on the right confirms: **only 4 locations (Eco 1, Eco 5, Eco 9, HFB 3) actually hit 26 checks** — every other location fell short at 25.

The weekly checks matrix tells the deeper story. Terminals that appear in all 13 weeks with consistent "2"s are compliant. But many terminals only appear for 3 weeks — these are secondary terminals being rotated into Eco locations. The gaps and "1"s correspond to weeks where a location received a different terminal than usual. **Locations Eco 2 through Eco 12 consistently show two different terminals in rotation at the same location, sometimes swapping within the same week.** This is the one clear, reproducible trend in the data — a structural pattern of terminal-sharing at a specific cluster of locations, rather than random noise or a single bad actor.

No strong employee-level trend emerged — the anomalies in employee behavior (delays, date-order errors) point more to data logging quality than deployment fraud.

## Action Points for the Client

1. **Investigate the Eco 2–Eco 12 terminal rotation** — this is where terminal-sharing is systematic, not incidental. Confirm whether this is an intentional operational setup (e.g. terminals moved between adjacent kiosks) or an unmonitored gap.
2. **Reconcile the fact sheet against the actual data** — the fact sheet undercounts terminal duplication (2 known vs. more observed). Compliance monitoring should pull from the live deployment log, not a static assumption.
3. **Address the twice-weekly check shortfall** — only 4 of 59 locations met the policy requirement. This is a compliance gap worth flagging to operations regardless of the skimming investigation.
4. **Clean up event-logging errors** — negative timestamps and multi-day delays (especially employee 66666's ~4-day gap) point to a system or process issue that should be fixed before this data can reliably support fraud detection.

## Tools Used

- **Power BI** — data modeling, DAX measures, and interactive dashboard visualizations
- **Python** — used within Power BI for supporting data transformations

## Contact

The dataset and `.pbix` file used in this project are confidential and not included here. If you'd like to see the dashboard or discuss the methodology in more depth, feel free to reach out:
- [LinkedIn](https://www.linkedin.com/in/yuliia-medun-a2408233a/)
