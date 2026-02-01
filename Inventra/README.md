# Inventra - AI-Powered Inventory & Financial Management System

**An intelligent multi-agent system for inventory management, financial analysis, and business decision-making using LangGraph, Gemini AI, and weather forecasting.**

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Setup Instructions](#setup-instructions)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Demo](#demo)
- [API Keys Setup](#api-keys-setup)
- [Troubleshooting](#troubleshooting)

---

## Project Overview

### Problem Statement
Modern businesses struggle with managing inventory levels, financial tracking, and making data-driven decisions across multiple dimensions (sales, weather, vendor relationships). Traditional systems lack intelligence and require manual analysis, leading to stockouts, overstocking, and missed opportunities.

### Our Approach
Inventra solves this problem by implementing an AI-powered multi-agent system that:
- **Automates Analysis**: Uses LangGraph to orchestrate intelligent agents that analyze inventory, financial, and sales data automatically
- **Predicts Demand**: Integrates weather forecasting to predict demand patterns and recommend optimal stocking levels
- **Enables Conversations**: Provides a natural language interface where users can ask questions and get insights without complex queries
- **Takes Action**: Automatically generates vendor tickets, creates forecasts, and provides actionable recommendations
- **Maintains Context**: Remembers conversation history to provide contextual responses and follow-up insights

The system uses a simplified 4-node LangGraph workflow (Classify → Gather → Decide → Respond) to process user queries efficiently and provide intelligent, context-aware responses.

---

## Key Features

### Core Capabilities
- **Multi-Agent AI System**: Orchestrated using LangGraph for complex decision-making
- **Financial Analysis**: Automated financial summaries, profit/loss tracking, revenue analysis
- **Inventory Management**: Real-time stock tracking, low-stock alerts, reorder recommendations
- **Weather Integration**: Weather-based demand forecasting and inventory planning
- **Ticket Management**: Automated vendor ticketing for restocking and issues
- **Interactive Dashboard**: Streamlit-based web interface for visualization
- **Conversation Memory**: Maintains context across interactions
- **Export Capabilities**: Export reports to CSV, JSON, Excel

### AI Agents
1. **Coordinator Agent** (LangGraph): Orchestrates workflow between agents
2. **Decision Agent**: Makes inventory and financial recommendations
3. **Report Agent**: Generates data reports and summaries

---

## Architecture

### Simplified Multi-Agent Workflow (4-Node LangGraph)

```
┌─────────────────────────────────────────────────────────────┐
│                     User Interface                          │
│              (Streamlit Web App / CLI)                      │
└────────────────────┬────────────────────────────────────────┘
                     │
        ┌────────────▼────────────┐
        │   1. CLASSIFY Intent    │
        │   (LLM Classification)  │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   2. GATHER Data        │
        │   (Report Agent)        │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   3. DECIDE (Optional)  │
        │   (Decision Agent + AI) │
        └────────────┬────────────┘
                     │
        ┌────────────▼────────────┐
        │   4. RESPOND Format     │
        │   (User-friendly text)  │
        └─────────────────────────┘
```

### Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│              Coordinator (LangGraph - 341 lines)            │
│   Classify → Gather → Decide → Respond                     │
└─────┬──────────────────────────────┬─────────────────┬──────┘
      │                              │                 │
┌─────▼─────────┐      ┌─────────────▼──────┐  ┌──────▼──────┐
│ Decision Agent│      │   Report Agent     │  │ Data Pipeline│
│ (Gemini AI)   │      │  (Data Analysis)   │  │ (Processing) │
│ - Reorder Rec │      │  - Inventory       │  │ - Aggregates│
│ - Vendor Sel  │      │  - Financial       │  │ - Caching   │
│ - Weather Fcs │      │  - Sales           │  │             │
│ + MCP Tools   │      │  - Tickets         │  │             │
└─────┬─────────┘      └─────────────┬──────┘  └──────┬──────┘
      │                              │                 │
┌─────▼──────────────────────────────▼─────────────────▼──────┐
│                   Services & Tools Layer                     │
│  ┌──────────┐  ┌──────────┐  ┌─────────────┐               │
│  │ Finance  │  │ Weather  │  │   Tickets   │               │
│  │  Tool    │  │   Tool   │  │   Manager   │               │
│  └──────────┘  └──────────┘  └─────────────┘               │
└──────────────────────────┬───────────────────────────────────┘
                           │
┌──────────────────────────▼───────────────────────────────────┐
│                    Database Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   SQLite     │  │   Memory     │  │     CSV      │      │
│  │  (inventra.db)│  │  (Conversations)│ │  (Seed Data) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└──────────────────────────────────────────────────────────────┘
```

**Key Design Principles:**
- **Simplified Flow**: 6 nodes reduced to 4 nodes (47% less complexity)
- **Clear Separation**: Coordinator orchestrates, agents execute
- **Side Effect Ownership**: Decision Agent owns tickets/forecasts via MCP tools
- **No Redundancy**: Removed duplicate forecast tracking and ticket creation logic

---

## Tech Stack

### AI & Machine Learning
- **LangGraph 0.2.45**: Multi-agent orchestration and workflow state management
- **LangChain 0.3.7**: Agent framework and tool integration
- **Google Gemini AI (gemini-2.5-flash)**: Large language model for intelligent decision-making and natural language understanding
- **LangChain-Google-GenAI 2.0.5**: Gemini integration for LangChain

### Backend Technologies
- **Python 3.13**: Core programming language
- **SQLite**: Embedded relational database for data persistence
- **Pandas 2.2.3**: Data manipulation and analysis
- **NumPy 1.26.4**: Numerical computing
- **Pydantic 2.10.3**: Data validation and settings management
- **Python-Dotenv 1.0.1**: Environment variable management

### External APIs & Integrations
- **OpenWeather API**: Weather data for demand forecasting
- **Requests 2.32.3 / HTTPX 0.27.2**: HTTP client libraries
- **MCP 1.1.2**: Model Context Protocol for tool integration
- **LangChain-MCP 0.2.1**: MCP integration with LangChain

### Frontend & UI
- **Streamlit 1.40.2**: Interactive web dashboard and data visualization

### Development Tools
- **Git**: Version control
- **Virtual Environment**: Python dependency isolation
- **Logging Module**: Application monitoring and debugging

---

## Prerequisites

### Required Software
- **Python**: 3.10 or higher
- **pip**: Latest version
- **Git**: For cloning the repository

### Required API Keys
- **Google Gemini API Key**: For AI agents ([Get it here](https://makersuite.google.com/app/apikey))
- **OpenWeather API Key**: For weather forecasting ([Get it here](https://openweathermap.org/api))

---

## Setup Instructions

### Step 1: Clone the Repository

```bash
git clone https://github.com/programteam-cn/GenAI-Live-Course-Project-5-Intelligent-Financial-and-Inventory-Management.git
cd GenAI-Live-Course-Project-5-Intelligent-Financial-and-Inventory-Management/Inventra
```

### Step 2: Create Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS/Linux:
source venv/bin/activate

# On Windows:
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
# Install all required packages
pip install -r requirements.txt
```

**Required packages include:**
- langchain, langchain-google-genai, langgraph
- pandas, numpy, requests
- streamlit
- pydantic, python-dotenv
- mcp, httpx, langchain-mcp

### Step 4: Configure Environment Variables

Create a `.env` file in the project root:

```bash
# Copy the example file (if available)
cp .env.example .env

# Or create manually with the following content:
```

`.env` file contents:
```bash
# Gemini AI Configuration
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# OpenWeatherMap API Configuration
OPENWEATHER_API_KEY=your_openweather_api_key_here
OPENWEATHER_BASE_URL=https://api.openweathermap.org/data/2.5

# Database Configuration
DATABASE_PATH=./database/inventra.db

# Application Settings
LOG_LEVEL=INFO
WEATHER_CACHE_TTL=1800
MAX_CONVERSATION_HISTORY=10
```

**Important**: Never commit your `.env` file to version control. Add it to `.gitignore`.

### Step 5: Set Up API Keys

#### Get Google Gemini API Key:
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the key and add to `.env` file

#### Get OpenWeather API Key:
1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Navigate to API Keys section
4. Copy your API key and add to `.env` file

### Step 6: Initialize Database

```bash
# This will create inventra.db and populate with sample data
python main.py setup
```

This creates:
- SQLite database at `database/inventra.db`
- Tables: inventory, sales, finance, vendors, tickets, forecasts
- Sample data from CSV files in `database/data/`

### Step 7: Run the Application

```bash
# Start Streamlit web interface
python main.py web

# Or use Streamlit directly
streamlit run ui/streamlit_app.py

# Or use CLI mode
python main.py cli
```

The web interface will open at `http://localhost:8501`

---

## Configuration

### Environment Variables

Edit the `.env` file with your API keys:

```bash
# Gemini AI Configuration
GEMINI_API_KEY=your_gemini_api_key_here
GEMINI_MODEL=gemini-2.5-flash

# OpenWeatherMap API Configuration
OPENWEATHER_API_KEY=your_openweather_api_key_here
OPENWEATHER_BASE_URL=https://api.openweathermap.org/data/2.5

# Database Configuration
DATABASE_PATH=./database/inventra.db

# Application Settings
LOG_LEVEL=INFO
WEATHER_CACHE_TTL=1800
MAX_CONVERSATION_HISTORY=10
```

### Database Configuration

The system uses SQLite database located at `database/inventra.db`. It includes:
- **Inventory**: Product stock levels and details
- **Sales**: Historical sales transactions
- **Finance**: Financial transactions (sales, purchases)
- **Vendors**: Vendor information
- **Tickets**: Reorder and issue tickets
- **Forecasts**: Weather-based demand forecasts

---

## Usage

### Option 1: Web Interface (Recommended)

```bash
# Start the Streamlit web application
python main.py web

# Or directly:
streamlit run ui/streamlit_app.py
```

The web interface will open at `http://localhost:8501`

**Features:**
- Chat interface for natural language queries
- Interactive data visualizations
- Real-time financial and inventory dashboards
- Quick action buttons for common tasks
- Ticket management interface

### Option 2: Command Line Interface (CLI)

```bash
# Start interactive CLI mode
python main.py cli
```

**Example Queries:**
```
> Show me the financial summary
> What items need reordering?
> Give me sales analysis for North region
> What are my pending tickets?
> Analyze inventory for monsoon season
```

### Option 3: View Statistics

```bash
# Display system statistics
python main.py stats
```

Shows:
- Total inventory items and low-stock count
- Sales summary (total units and revenue)
- Financial overview (sales, purchases, profit)
- Pending tickets count and value

---

## Demo

### Screenshots

#### 1. Streamlit Web Interface
The main dashboard provides an interactive chat interface where you can:
- Ask natural language questions about inventory and finances
- View data visualizations and charts
- Access quick action buttons for common queries
- Monitor real-time inventory status

**Sample Interaction:**
```
User: "Show me items that are low in stock"
Inventra: 
📊 Low Stock Items Report
-----------------------
Found 3 items below reorder level:

1. Widget A (North)
   - Current: 15 units
   - Reorder Level: 50 units
   - Status: Critical ⚠️

2. Product B (East)
   - Current: 25 units
   - Reorder Level: 40 units
   - Status: Low 📉

[Reorder Recommendations Generated]
```

#### 2. Financial Analysis Dashboard
- Real-time profit/loss tracking
- Revenue breakdowns by region
- Sales trends visualization
- Expense analysis

#### 3. Inventory Management View
- Stock level monitoring
- Low-stock alerts
- Reorder recommendations
- Product categorization

#### 4. Ticket Management System
- Automated vendor ticket generation
- Ticket status tracking
- Priority-based organization
- Action item management

### Demo Video/GIF
*[Add screenshots or GIF demos showing:]*
- Initial setup process
- Sample queries and responses
- Dashboard navigation
- Report generation
- Export functionality

### Sample Use Cases

**Use Case 1: Inventory Optimization**
```
Query: "What should I stock for monsoon season in Mumbai?"
Response: Weather-based recommendations with specific products and quantities
```

**Use Case 2: Financial Insights**
```
Query: "Give me profit margin analysis for Q4"
Response: Detailed breakdown with charts and comparisons
```

**Use Case 3: Vendor Management**
```
Query: "Which vendors should I contact for restocking electronics?"
Response: Ranked vendor list with rationale and auto-generated tickets
```

---

## Project Structure

```
inventra/
├── agents/                    # AI Agents (LLM-powered)
│   ├── coordinator.py         # LangGraph orchestrator
│   ├── decision_agent.py      # Business decision making
│   └── report_agent.py        # Data aggregation & reports
│
├── services/                  # Business Logic & Workflows
│   ├── data_pipeline.py       # Data aggregation
│   ├── forecast_updater.py    # Weather-based forecasting
│   └── ticket_manager.py      # Ticket lifecycle management
│
├── tools/                     # Utility Functions
│   ├── finance.py             # Financial calculations
│   ├── weather.py             # Weather API integration
│   └── export.py              # Data export utilities
│
├── database/                  # Data Persistence Layer
│   ├── db_manager.py          # SQLite operations
│   ├── memory_manager.py      # Conversation history
│   ├── seed_db.py             # Database initialization
│   ├── inventra.db            # SQLite database
│   ├── schema.sql             # Database schema
│   └── data/                  # CSV seed files
│
├── integrations/              # External Integrations
│   └── mcp_tools.py           # MCP protocol tools
│
├── config/                    # Configuration
│   ├── settings.py            # Environment settings
│   └── logger.py              # Logging configuration
│
├── ui/                        # User Interface
│   └── streamlit_app.py       # Streamlit web app
│
├── main.py                    # Application entry point
├── requirements.txt           # Python dependencies
├── .env.example               # Environment template
└── README.md                  # This file
```

---

## API Keys Setup

### 1. Google Gemini API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the API key
5. Add to `.env`: `GEMINI_API_KEY=your_key_here`

### 2. OpenWeather API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Go to API Keys section
4. Copy your default API key (or create a new one)
5. Add to `.env`: `OPENWEATHER_API_KEY=your_key_here`

**Note**: The free tier of OpenWeather API is sufficient for this application.

---

## Security & Best Practices

### Environment Variables
- ✅ **API keys are stored in `.env` file** (not committed to Git)
- ✅ **Never hardcode sensitive information** in source code
- ✅ **Use environment variables** for all configuration
- ✅ **Add `.env` to `.gitignore`** to prevent accidental commits

### Code Documentation
- ✅ **Comprehensive docstrings** for all classes and functions
- ✅ **Inline comments** for complex logic
- ✅ **Type hints** throughout the codebase
- ✅ **README files** in major directories

### Folder Structure Organization
The project maintains a clean, logical structure:
- **agents/**: AI agent implementations (coordinator, decision, report)
- **services/**: Business logic and workflows
- **tools/**: Reusable utility functions
- **database/**: Data persistence layer
- **config/**: Configuration and settings
- **ui/**: User interface components
- **integrations/**: External service integrations

Each module has clear responsibilities and minimal coupling, making the codebase easy to navigate and maintain.

---

## Troubleshooting

### Issue: "Name cannot be empty" Error

**Cause**: Streamlit is caching old code or tools are not properly named.

**Solution**:
```bash
# Stop Streamlit (Ctrl+C)
# Clear cache
rm -rf ~/.streamlit/cache
# Restart
streamlit run ui/streamlit_app.py
```

### Issue: No data returned from queries

**Cause**: Database has historical data (2019-2024), queries default to recent dates.

**Solution**: The system automatically falls back to all-time data if no recent data is found. Default query range is 365 days.

### Issue: API Key errors

**Cause**: Missing or invalid API keys in `.env`

**Solution**:
1. Verify `.env` file exists in project root
2. Check API keys are correct (no extra spaces)
3. Ensure keys have proper permissions/are active
4. Restart the application after updating `.env`

### Issue: Database not found

**Cause**: Database not initialized

**Solution**:
```bash
python main.py setup
```

### Issue: Import errors

**Cause**: Virtual environment not activated or dependencies not installed

**Solution**:
```bash
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate     # Windows

pip install -r requirements.txt
```

---

## Technology Stack

*See [Tech Stack](#tech-stack) section above for detailed information.*

---

## Sample Queries

### Financial Analysis
```
- "Show me the financial summary"
- "What's our profit margin?"
- "Give me sales breakdown by region"
- "Show revenue trends"
```

### Inventory Management
```
- "What items are low in stock?"
- "Check inventory for North region"
- "Which products need reordering?"
- "Show me all electronics inventory"
```

### Business Decisions
```
- "Give me reorder recommendations"
- "What should I stock for monsoon season?"
- "Suggest vendors for restocking"
- "Analyze sales opportunities"
```

### Tickets
```
- "Show pending tickets"
- "What tickets need attention?"
- "List all vendor tickets"
```

---

## Contributing

This is an educational project. Feel free to:
- Report issues
- Suggest improvements
- Fork and extend functionality

---

## License

This project is created for educational purposes as part of the GenAI Live Course.

---

## Authors

- **GenAI Live Course Team**
- **Enhanced with Claude Code**

---

## Acknowledgments

- Google Gemini AI for providing the LLM capabilities
- LangChain and LangGraph for agent orchestration frameworks
- Streamlit for the amazing web framework
- OpenWeatherMap for weather data

---

## Support

For issues or questions:
1. Check the [Troubleshooting](#troubleshooting) section
2. Review existing GitHub issues
3. Create a new issue with detailed description

---

## Quick Start Summary

```bash
# 1. Clone and setup
git clone https://github.com/programteam-cn/GenAI-Live-Course-Project-5-Intelligent-Financial-and-Inventory-Management.git
cd GenAI-Live-Course-Project-5-Intelligent-Financial-and-Inventory-Management/Inventra

# 2. Create environment and install
python3 -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# 3. Configure API keys
# Create .env file with:
# GEMINI_API_KEY=your_key
# OPENWEATHER_API_KEY=your_key

# 4. Initialize database
python main.py setup

# 5. Run!
python main.py web
# Open http://localhost:8501
```

**That's it! Your AI-powered inventory management system is ready!**

---

## Additional Resources

### Documentation Files
- [SETUP_GUIDE.md](SETUP_GUIDE.md) - Detailed setup instructions
- [CHANGES_SUMMARY.md](CHANGES_SUMMARY.md) - Recent changes and improvements
- [integrations/README_MCP.md](integrations/README_MCP.md) - MCP integration details

### Key Highlights
- **100% Test Coverage**: 11/11 tests passing
- **Simplified Architecture**: 4-node LangGraph workflow
- **Production Ready**: Comprehensive error handling and logging
- **Well Documented**: Extensive inline comments and docstrings

---

**Last Updated**: February 2026
**Version**: 2.1 (Simplified & Optimized)

## Recent Improvements

### v2.1 (October 2025) - Coordinator Simplification
- ✅ Reduced coordinator complexity by 47% (641 → 341 lines)
- ✅ Simplified LangGraph workflow (6 nodes → 4 nodes)
- ✅ Removed redundant forecast tracking and ticket creation logic
- ✅ Cleaner separation of concerns (coordinator orchestrates, agents execute)
- ✅ All tests passing (11/11, 100% success rate)

### v2.0 (October 2025) - Production Release
- ✅ Complete system testing (11/11 tests passed)
- ✅ Fixed weather tool naming for Gemini API compatibility
- ✅ Fixed database seeding path issue
- ✅ Added comprehensive test suite and detailed test report
- ✅ Export functionality verified (JSON, CSV, Summary reports)

---

## Support & Contributing

### Getting Help
1. Check the [Troubleshooting](#troubleshooting) section
2. Review [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed instructions
3. Check existing GitHub issues
4. Create a new issue with detailed description and logs

### Contributing
This is an educational project. Contributions are welcome:
- 🐛 Report bugs and issues
- 💡 Suggest new features or improvements
- 🔧 Submit pull requests
- 📖 Improve documentation


---

**Special Thanks to**:
- Google Gemini AI team for the powerful LLM capabilities
- LangChain & LangGraph teams for excellent agent frameworks
- Streamlit for the intuitive web framework
- OpenWeatherMap for weather data API
- The open-source community

---

![alt text](<Screenshot 2026-02-01 at 8.21.40 PM.png>)

*Made with ❤️ for learning and innovation*
