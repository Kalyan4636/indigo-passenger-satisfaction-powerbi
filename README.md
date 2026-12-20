# IndiGo passenger satisfaction: Power BI dashboard

An executive Power BI report built from 103,904 airline passenger survey responses. It covers satisfaction, loyalty, cabin class, service touchpoints, age, flight distance and delays, on a light aviation theme.

## Dashboard preview. 



## Dashboard graphs and insights

Analysis of 103,904 passenger survey responses. The dashboard has 4 KPI cards and 8 charts. Each section below gives the chart type, the question it answers, what the data shows, and what to do about it.

### KPI cards

| Card | Value | What it means |
|---|---|---|
| Satisfaction rate | 43.3% | 45,025 of 103,904 passengers are satisfied. Fewer than half. |
| Loyal passengers | 81.7% | Most of the survey is loyal customers, but only 47.7% of them are satisfied. |
| Avg service rating | 3.24 / 5 | The mean of 14 service ratings. Mid-tier, with room to improve. |
| Avg arrival delay | 15.2 min | Departure delay averages 14.8 min, so flights lose almost no extra time in the air. |

### 1. Satisfaction by cabin class (bar chart)

**Question:** Which cabin is happiest?

| Class | Passengers | Satisfied |
|---|---|---|
| Business | 49,665 | 69.4% |
| Eco Plus | 7,494 | 24.6% |
| Eco | 46,745 | 18.6% |

> **Insight:** Business is the only class above 50%. Eco and Eco Plus carry about half the passengers and are mostly dissatisfied.
>
> **Action:** Focus on Eco comfort and service, because it is the largest unhappy group.

### 2. Loyalty and trip purpose (bar chart)

**Question:** Do loyal and business passengers behave differently?

| Segment | Satisfied |
|---|---|
| Loyal | 47.7% |
| Disloyal | 23.7% |
| Business trip | 58.3% |
| Personal trip | 10.2% |

> **Insight:** Trip purpose is the strongest single split in the data. A personal traveller is about six times less likely to be satisfied than a business traveller.
>
> **Action:** Loyal customers are 81.7% of respondents, so a small lift in their score moves the overall rate more than anything else.

### 3. Class and trip purpose (matrix)

**Question:** Is class or trip purpose the bigger driver?

| Class | Business travel | Personal travel |
|---|---|---|
| Business | 72.0% | 12.2% |
| Eco Plus | 39.3% | 8.7% |
| Eco | 29.6% | 10.2% |

> **Insight:** Trip purpose matters more than class. Business class on a personal trip is only 12.2% satisfied, close to Eco's 10.2%.
>
> **Caution:** Personal travel is low in every cabin. This suggests it is about expectations and the type of service offered, not just seat quality.

### 4. Service touchpoints: satisfied vs dissatisfied (dumbbell chart)

**Question:** Which services separate happy passengers from unhappy ones? Each row compares the average rating from satisfied and dissatisfied passengers. The wider the gap, the more that service matters.

| Service | Satisfied | Dissatisfied | Gap |
|---|---|---|---|
| Online boarding | 4.03 | 2.66 | 1.37 |
| Entertainment | 3.96 | 2.89 | 1.07 |
| Seat comfort | 3.97 | 3.04 | 0.93 |
| On-board service | 3.86 | 3.02 | 0.84 |
| Leg room | 3.82 | 2.99 | 0.83 |
| Cleanliness | 3.74 | 2.94 | 0.80 |
| Inflight wifi | 3.16 | 2.40 | 0.76 |
| Gate location | 2.98 | 2.98 | 0.00 |
| Dep/Arr time convenient | 2.97 | 3.13 | -0.16 |

> **Insight:** Online boarding has the widest gap, followed by entertainment and seat comfort. Gate location has no gap, so it does not affect satisfaction. Departure/arrival time convenience is the only service where unhappy passengers rate slightly higher.
>
> **Action:** Fix online boarding first. Wifi is rated low by both groups, so it is a weak spot for everyone.
>
> **Caution:** These are associations, not proven causes.

### 5. Satisfaction by age (column chart)

**Question:** Which age groups are happiest?

| Age group | Satisfied |
|---|---|
| Under 18 | 16.4% |
| 18-25 | 34.4% |
| 26-35 | 37.5% |
| 36-45 | 52.0% |
| 46-55 | 57.7% |
| 56-65 | 46.4% |
| 65+ | 18.4% |

> **Insight:** An inverted-U shape. Satisfaction peaks at 46 to 55 and falls sharply for passengers under 18 and over 65.
>
> **Action:** Check whether the youngest and oldest groups travel in cabins or for reasons that explain this. Older passengers may need better accessibility and assistance.

### 6. Delay impact (column chart)

**Question:** Do departure delays reduce satisfaction?

| Departure delay | Satisfied |
|---|---|
| On time | 45.8% |
| 1-15 min | 43.7% |
| 16-60 min | 37.4% |
| 61-120 min | 35.6% |
| 120+ min | 36.1% |

> **Insight:** Delays cost about 8 to 10 points of satisfaction, with most of the drop by 16 to 60 minutes. Longer delays do not get much worse. About 22% of passengers face a delay over 15 minutes.
>
> **Takeaway:** Even on-time flights are only 45.8% satisfied. Delays hurt, but service and cabin matter more.

### 7. Flight distance (column chart)

**Question:** Does satisfaction change with trip length?

| Distance (miles) | Satisfied |
|---|---|
| Under 500 | 33.3% |
| 500-1,000 | 32.5% |
| 1,000-2,000 | 46.1% |
| 2,000-3,000 | 64.7% |
| 3,000+ | 77.4% |

> **Insight:** Satisfaction more than doubles from short to long flights. Long-haul flights likely have more business-class passengers and better service levels, so this is partly the class effect.
>
> **Action:** Short-haul flights are where improvement is most needed.

### 8. What the data says (insight panel)

A text summary of the three main stories: cabin and purpose drive the score, digital and comfort services are the first fix, and delays hurt but less than expected.

### Overall answer

Passenger satisfaction depends mostly on who is flying and why (business class, business trips, loyal customers, long flights, ages 36 to 55), and secondarily on a few service touchpoints (online boarding, entertainment, seat comfort). Delays are a smaller factor.

Priority actions:

1. Improve online boarding and the digital journey.
2. Raise Eco comfort and entertainment.
3. Design a better experience for personal and short-haul travellers.

## Repo layout
| Path | Contents |
|---|---|
| `dashboard/index.html` | Design mock-up of the dashboard (open in a browser) |
| `dashboard/dashboard.png` | Dashboard preview image |
| `docs/IndiGo_Satisfaction_Report_and_PowerBI_Guide.pptx` | 25-slide report and step-by-step build guide |
| `dax/calculated_columns.dax` | Calculated columns for the Airline table |
| `dax/measures.dax` | All measures |
| `powerquery/service_long.m` | Unpivoted service-ratings table |
| `theme/aviation.json` | Power BI theme (View > Themes > Browse for themes) |
| `data/` | Put `airline_satisfaction.csv` here |

## Build it
1. Load the CSV in Power Query, name the query **Airline**, drop `Unnamed: 0`.
2. Create **Service Long** from `powerquery/service_long.m`.
3. Relate `Airline[id]` to `Service Long[id]` (one-to-many, single direction).
4. Add the calculated columns, then set Sort by column for the three band columns.
5. Create a `_Measures` table and add the measures.
6. Load the theme, set the canvas to 1280 x 720 with background `#F4F6F9`.
7. Build the visuals as listed in the deck (slides 22 to 23).

## Checkpoints
Rows 103,904 / Satisfaction 43.3% / Business class 69.4% / Loyal satisfaction 47.7%.

## Palette
Canvas `#F4F6F9`, card `#FFFFFF`, navy `#0F294A`, cobalt `#1D63DC`, teal `#0D9488`, coral `#E11D48`, amber `#D97706`, ink `#0F172A`, slate `#64748B`.

## Notes
The aeroplane in the mock-up is an original illustration, not an official airline logo or livery. The survey data is not committed.
