# SQL Agent

## Overview
SQL Agent is a smart AI-powered tool designed to interact with SQL databases using natural language queries. It translates human language inputs into optimized SQL commands, making it easier for users to retrieve, analyze, and manage data without writing SQL code manually.

## Features
- Conversational interface for querying databases
- Natural language processing to understand user intent
- Automatic translation of queries into SQL commands
- Support for multiple SQL databases (specify which if applicable)
- Efficient data retrieval and management
- Easy integration with existing projects

## Installation
1. Clone the repository:
```bash
git clone <repository-url>
cd sql_agent-main
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Set up environment variables:
```bash
# Create .env file with your API keys
OPENAI_API_KEY=your_openai_api_key_here
GEMINI_API_KEY=your_gemini_api_key_here
DB_PATH=analytics.db
```

4. Generate sample database:
```bash
python sqlite_gen.py
```

## Usage

### Modular Agent System
```bash
cd modular-agents
python main.py
```

### Monolith Agent System
```bash
cd monolith-agent
python main.py
```

### Gemini Agent
```bash
python gemini_agent.py
```

## Project Structure
```
sql_agent-main/
├── modular-agents/          # Multi-agent system implementation
│   ├── agents.py           # Agent definitions
│   ├── tools.py            # Database tools
│   ├── main.py             # Entry point
│   └── requirements.txt    # Dependencies
├── monolith-agent/         # Single agent implementation
├── gemini_agent.py         # Gemini-based agent
├── sqlite_gen.py           # Database generator
├── analytics.db            # Sample SQLite database
└── requirements.txt        # Main dependencies
```

## Database Schema
The sample database includes:
- **products**: Product catalog with categories and pricing
- **customers**: Customer information with regions and segments
- **sales**: Transaction records
- **marketing**: Campaign data

## Requirements
- Python 3.8+
- OpenAI API key (for GPT models)
- Gemini API key (for Gemini models)
- SQLite3

## License
MIT License