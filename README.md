# Travel Planner Agent

An AI travel-planning system that builds a day-by-day vacation itinerary for the fictional city of **AgentsVille**, evaluates its own output, and revises the plan until it passes every check.

The project demonstrates several LLM techniques: role-based prompting, chain-of-thought reasoning, ReAct (Thought → Action → Observation) prompting, and feedback loops. It uses the OpenAI API for the agents and Pydantic to keep all data structured and validated.

## How it works

### 1. Vacation details
The trip is described as structured data: travelers (name, age, interests), destination, arrival and departure dates, and a budget. `Traveler` and `VacationInfo` Pydantic models validate this input so invalid data fails early.

### 2. Weather and activity data
Mocked weather and activity APIs (in `project_lib.py`) supply data for AgentsVille from 2025-06-10 to 2025-06-15. The data for the trip dates is loaded into Pandas DataFrames, showing the daily forecast and the events available each day along with their prices and related interests.

### 3. ItineraryAgent (chain-of-thought)
The first agent generates a complete day-by-day plan in a single LLM call. Its system prompt defines:
- **Role:** an expert travel agent
- **Task:** step-by-step planning under constraints: match traveler interests, avoid outdoor activities in bad weather, stay within budget, and include at least one activity per day
- **Output format:** an `ANALYSIS` section followed by a `FINAL OUTPUT` JSON object matching the `TravelPlan` schema
- **Context:** the vacation info, weather forecast, and available activities

### 4. Evaluation
The itinerary is checked automatically by a set of evaluation functions:
- Start and end dates match the vacation details
- The stated total cost equals the sum of the activity prices
- The total cost is within budget
- Every activity in the plan matches a real activity, so none are hallucinated
- Each traveler has at least one activity matching their interests
- Activities are compatible with the weather, judged by an LLM that compares each event description against the forecast

### 5. Tools
The revision agent has four tools:
- `calculator_tool`: evaluates math expressions so the LLM does not do arithmetic itself
- `get_activities_by_date_tool`: looks up activities for a given date and city
- `run_evals_tool`: runs all evaluation functions on a travel plan
- `final_answer_tool`: returns the final structured plan

### 6. ItineraryRevisionAgent (ReAct)
The second agent improves the initial plan in a **Thought → Action → Observation** loop. At each step it reasons about what to fix and calls one tool. The Python code executes the tool and returns the result as an observation, and the loop repeats until the agent submits a final answer. The agent also incorporates traveler feedback ("I want to have at least two activities per day"), which is verified by an additional LLM-based evaluation. The loop finishes only when the revised plan passes every check.

### 7. Trip narration
As a final step, the completed itinerary is turned into a short narrative summary of the trip, which can also be read aloud using OpenAI text-to-speech.

## Project structure

| File | Description |
|---|---|
| `project_starter.ipynb` | Main notebook: data models, prompts, agents, evaluations, tools, and the ReAct loop |
| `project_lib.py` | Helpers: `ChatAgent` base class, chat-completion wrapper, boxed printing, mocked weather and activity APIs, and the trip narrator |

## Running the project

1. Install the dependencies (the notebook's setup cell also does this):
   ```
   pip install json-repair==0.47.1 numexpr==2.11.0 openai==1.74.0 pandas==2.3.0 pydantic==2.11.7 python-dotenv==1.1.0
   ```
2. Provide an API key. In this repository the notebook's `api_key` value is masked with asterisks. Replace that line with:
   ```python
   api_key=os.getenv("OPENAI_API_KEY")
   ```
   The `base_url` line is for the Vocareum endpoint; remove it when using the standard OpenAI API.
3. Open `project_starter.ipynb` and run the cells in order.

> **Note:** Never commit a real API key. Keep keys in environment variables or a `.env` file (already listed in `.gitignore`).

## Tech stack

Python, OpenAI API (GPT-4.1 family), Pydantic, Pandas, NumExpr, json-repair, Jupyter
