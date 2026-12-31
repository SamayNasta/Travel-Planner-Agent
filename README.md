# Travel Planner Agent

An AI travel-planning system that builds a day-by-day vacation itinerary for the fictional city of **AgentsVille**, checks its own work, and then revises the plan until it passes every check.

I built this as a project for an agentic AI course. It uses LLM prompting techniques (role-based prompting, chain-of-thought, ReAct and feedback loops) with the OpenAI API, and Pydantic to keep the data structured and validated.

## What I built

### 1. Vacation details (Pydantic models)
I defined the trip as structured data: travelers with names, ages and interests, a destination, arrival and departure dates, and a budget. `Traveler` and `VacationInfo` Pydantic models validate it, so bad input fails early.

### 2. Weather and activity data
I used mocked weather and activity APIs (in `project_lib.py`) for AgentsVille from 2025-06-10 to 2025-06-15. I pulled the data for the trip dates into Pandas DataFrames and reviewed it by hand: which days are sunny or rainy, and which events match each traveler's interests.

### 3. The ItineraryAgent (chain-of-thought)
The first agent writes a day-by-day plan in one LLM call. Its system prompt sets a role (expert travel agent), a step-by-step task, constraints (match interests, avoid outdoor activities in bad weather, stay within budget, at least one activity per day), an output format (ANALYSIS, then a FINAL OUTPUT JSON matching the `TravelPlan` schema) and the weather and activity data as context.

### 4. Evaluating the itinerary
I wrote evaluation functions to check the plan automatically:
- Start and end dates match the vacation info.
- The stated total cost equals the sum of activity prices.
- The total cost is within budget.
- Every activity in the plan matches a real activity, so nothing is hallucinated.
- Every traveler has at least one activity matching their interests.
- Activities are compatible with the weather. An LLM judges this, since it has to compare event descriptions against the forecast.

### 5. Tools for the agent
I defined four tools: a **calculator** (so the LLM doesn't do arithmetic), a **get activities by date** lookup, a tool that **runs all the evals**, and a **final answer** tool that returns a structured plan.

### 6. The ItineraryRevisionAgent (ReAct)
The second agent revises the plan in a **Thought, Action, Observation** loop. It reasons about what to fix, calls a tool, reads the result, and repeats until it returns a final answer. It also incorporates traveler feedback ("I want to have at least two activities per day"), which I check with an extra LLM-based eval. The loop ends only when the revised plan passes every evaluation.

### 7. Just for fun
A final step narrates the trip as a short story and can read it aloud with OpenAI text-to-speech.

## Project structure

| File | What it is |
|---|---|
| `project_starter.ipynb` | The main notebook: models, prompts, agents, evals, tools and the ReAct loop |
| `project_lib.py` | Helpers: `ChatAgent` base class, chat-completion wrapper, boxed printing, the mocked weather and activity APIs, and the trip narrator |

## Running it

1. Install the dependencies (the notebook's setup cell does this):
   ```
   pip install json-repair==0.47.1 numexpr==2.11.0 openai==1.74.0 pandas==2.3.0 pydantic==2.11.7 python-dotenv==1.1.0
   ```
2. Set your API key as an environment variable. The notebook's `api_key` line is masked with asterisks in this repo, so replace it with:
   ```python
   api_key=os.getenv("OPENAI_API_KEY")
   ```
   If you use the Vocareum endpoint, keep the `base_url` line. For the standard OpenAI API, remove it.
3. Open `project_starter.ipynb` and run the cells in order.

> **Note:** Never commit a real API key. The key in my original notebook was removed before this repo was published.

## Tech used

Python, OpenAI API (GPT-4.1 family), Pydantic, Pandas, NumExpr, json-repair, Jupyter.
