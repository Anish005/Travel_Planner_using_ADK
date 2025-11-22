## Overview

TravelPlannerADK is a multi-agent travel planning assistant built with Google ADK. It leverages a master agent and supporting agents to help users discover destinations, plan itineraries, and find nearby attractions, hotels, and cafes.

## Multi-Agent Flow

1. **Master Agent (`agent.py`)**
   - Acts as the main entry point for user queries.
   - Handles high-level travel planning tasks.
   - Delegates specific tasks to supporting agents.

2. **Supporting Agents (`supporting_agents.py`)**
   - Specialized agents for itinerary creation, destination inspiration, and local recommendations.
   - Each agent focuses on a particular aspect of travel planning.

3. **Tools (`tools.py`)**
   - Utility functions and integrations used by agents to fetch data and provide recommendations.

## How It Works

- The user interacts with the master agent.
- The master agent analyzes the request and routes it to the appropriate supporting agent.
- Supporting agents use tools to gather information and generate responses.
- The master agent compiles the results and presents them to the user.

## File Structure

```
travel_planner/
│
├── agent.py               # Defines the master agent
├── supporting_agents.py   # Contains supporting agent definitions
├── tools.py               # Utility functions and integrations
├── .env                   # Environment variables
└── __pycache__/           # Python cache files
```

## Getting Started

1. Clone the repository.
2. Install dependencies.
3. Set up your `.env` file with required API keys.
4. Run the main agent to start planning your trip!

## Example Usage

- Ask for destination inspiration.
- Request a detailed travel itinerary.
- Find hotels, cafes, and attractions near points of interest.
