# 🕵️ Nepali Corruption Tracker

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-green.svg)](https://fastapi.tiangolo.com/)

A comprehensive, production-ready **FastAPI application** for tracking corruption-related news in Nepal through automated web scraping, machine learning classification, and named entity recognition.

## 🌟 Key Features

### 🤖 **Intelligent Content Analysis**
- **ML-Powered Classification**: Advanced XLM-RoBERTa model for corruption detection
- **Named Entity Recognition**: Extract PERSON_ACCUSED, ORGANIZATION_INVOLVED, and SCANDAL entities
- **High Accuracy**: Trained on Nepali news datasets with BIO tagging

### 📰 **Automated News Processing**
- **Multi-Source Scraping**: Async scraping from OnlineKhabar, Setopati, and Ekantipur
- **Real-time Updates**: Background scheduler runs every 60 minutes
- **Smart Filtering**: Automatic corruption detection and entity extraction

### 📊 **Analytics & Insights**
- **Interactive Dashboard**: Modern web interface with real-time charts
- **Trend Analysis**: Corruption patterns over time
- **Entity Networks**: Relationships between persons, organizations, and scandals
- **Source Distribution**: Analytics across different news sources

### 🚀 **Production Ready**
- **RESTful API**: Complete FastAPI backend with automatic documentation
- **Database Integration**: SQLite with SQLAlchemy ORM
- **Background Jobs**: APScheduler for automated tasks
- **Error Handling**: Comprehensive logging and exception management

---

## 📋 Table of Contents

- [🚀 Quick Start](#-quick-start)
- [📦 Installation](#-installation)
- [🎯 Usage](#-usage)
- [🌐 API Documentation](#-api-documentation)
- [🎨 Frontend Dashboard](#-frontend-dashboard)
- [🏗️ Architecture](#️-architecture)
- [🔧 Configuration](#-configuration)
- [🔍 Troubleshooting](#-troubleshooting)
- [📈 Performance](#-performance)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)

---

## 🚀 Quick Start

### Prerequisites
- **Python 3.8+**
- **Conda** (recommended for dependency management)
- **Git**

### One-Command Setup
```bash
# Clone and setup in one go
git clone <repository-url>
cd nepali-corruption-tracker
conda run pip install -r requirements.txt
conda run python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Access Your App
- **🏠 Home**: http://localhost:8000
- **📊 Dashboard**: http://localhost:8000/dashboard
- **📚 API Docs**: http://localhost:8000/docs
- **🧪 API Test**: http://localhost:8000/api-test

---

## 📦 Installation

### 1. Clone Repository
```bash
git clone https://github.com/yourusername/nepali-corruption-tracker.git
cd nepali-corruption-tracker
```

### 2. Environment Setup

#### Option A: Conda (Recommended)
```bash
# Install dependencies
conda run pip install -r requirements.txt

# Verify installation
conda run python -c "import fastapi, uvicorn; print('✅ Setup complete')"
```

#### Option B: Virtual Environment
```bash
# Create virtual environment
python -m venv venv

# Activate environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Database Setup
The application uses **SQLite** and creates the database automatically on first run.

### 4. ML Models (Optional)
Pre-trained models are included, but you can train custom ones:
```bash
# Train corruption classifier
python app/ml/train_classifier.py

# Train NER model
python app/ml/train_ner.py
```

---

## 🎯 Usage

### Starting the Application

#### Development Mode
```bash
# With auto-reload
conda run python -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

#### Production Mode
```bash
# Using run script
conda run python run.py

# Or directly
conda run python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 --workers 4
```

### Basic Operations

#### 1. Check System Health
```bash
curl http://localhost:8000/health
# Response: {"status":"healthy","service":"Nepali Corruption Tracker API","version":"1.0.0"}
```

#### 2. Get Latest News
```bash
curl "http://localhost:8000/news/latest?limit=5&corruption_only=true"
```

#### 3. Manual Scraping
```bash
curl -X POST http://localhost:8000/news/scrape
```

#### 4. Text Classification
```bash
curl -X POST "http://localhost:8000/ml/classify" \
  -H "Content-Type: application/json" \
  -d '{"text": "प्रधानमन्त्रीले भ्रष्टाचार गरेको आरोप लागेको छ।"}'
```

#### 5. Entity Extraction
```bash
curl -X POST "http://localhost:8000/ml/ner" \
  -H "Content-Type: application/json" \
  -d '{"text": "केपी शर्मा ओलीले नबिल बैंकमा घोटाला गरेको छ।"}'
```

---

## 🌐 API Documentation

### Base URL
```
http://localhost:8000
```

### Authentication
Currently, no authentication is required. All endpoints are public.

### Response Format
All responses are in JSON format with consistent error handling.

### Core Endpoints

#### 🏥 Health & Status
- `GET /health` - Application health check
- `GET /status` - System status and statistics

#### 📰 News Management
- `GET /news/latest` - Get latest news articles
  - Query params: `limit`, `corruption_only`
- `GET /news/stats` - Get news analytics and statistics
- `POST /news/scrape` - Trigger manual news scraping
- `POST /news/process` - Trigger manual article processing

#### 🤖 Machine Learning
- `POST /ml/classify` - Classify text for corruption
  - Body: `{"text": "nepali text here"}`
- `POST /ml/ner` - Extract named entities
  - Body: `{"text": "nepali text here"}`
- `GET /ml/health` - ML models health check

#### 📊 Dashboard & Analytics
- `GET /dashboard/data` - Get dashboard data for frontend
- `GET /` - Home page with navigation
- `GET /dashboard` - Main dashboard interface
- `GET /api-test` - API testing interface
- `GET /docs` - Interactive API documentation

### Error Responses
```json
{
  "detail": "Error description",
  "status_code": 400
}
```

### Rate Limiting
Currently no rate limiting implemented (can be added with middleware).

---

## 🎨 Frontend Dashboard

### Dashboard Features

#### 📈 Real-time Analytics
- **Statistics Cards**: Total articles, corruption cases, trends
- **Interactive Charts**: Chart.js powered visualizations
- **Live Updates**: Auto-refresh every 30 seconds

#### 📰 Article Management
- **Article Browser**: Filter by corruption status, date, source
- **Entity Tags**: Visual indicators for persons, organizations, scandals
- **Pagination**: Efficient browsing of large datasets

#### 📊 Data Visualization
- **Corruption Trends**: Timeline charts showing patterns over time
- **Source Distribution**: Pie charts of news sources
- **Entity Rankings**: Top mentioned persons, organizations, scandals

#### 🔍 Text Analysis Tools
- **Live Classification**: Test corruption detection on custom text
- **Entity Extraction**: Real-time NER with visual feedback
- **Analysis History**: Track previous analyses

### Dashboard Sections

1. **Overview Tab**
   - Key performance indicators
   - Recent corruption articles
   - Quick statistics

2. **Articles Tab**
   - Full article browser
   - Advanced filtering options
   - Export capabilities

3. **Analytics Tab**
   - Interactive charts and graphs
   - Entity relationship networks
   - Trend analysis

4. **Entities Tab**
   - Text analysis playground
   - Entity extraction tools
   - Manual testing interface

### Responsive Design
- **Mobile-First**: Optimized for mobile devices
- **Tablet Support**: Adaptive layouts for tablets
- **Desktop Enhanced**: Full feature set on desktop

---

## 🏗️ Architecture

### System Overview
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   News Sources  │───▶│  Web Scraping   │───▶│   Raw Storage   │
│                 │    │   (Async)       │    │   (SQLite)      │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                                        │
┌─────────────────┐    ┌─────────────────┐             │
│   Background    │───▶│   Processing    │◀────────────┘
│   Scheduler     │    │   Pipeline      │
└─────────────────┘    └─────────────────┘
         │                       │
         ▼                       ▼
┌─────────────────┐    ┌─────────────────┐
│   ML Models     │    │  API Endpoints  │
│ (Classification │───▶│   (FastAPI)     │
│  + NER)         │    │                 │
└─────────────────┘    └─────────────────┘
```

### Component Architecture

#### Backend (FastAPI)
- **Routers**: Modular endpoint organization
- **Services**: Business logic separation
- **Models**: Pydantic schemas for validation
- **Database**: SQLAlchemy ORM with async support

#### Frontend (Vanilla JS)
- **HTML**: Semantic markup with accessibility
- **CSS**: Modern styling with CSS Grid/Flexbox
- **JavaScript**: ES6+ with async/await
- **Chart.js**: Data visualization library

#### Database (SQLite)
- **Raw News Table**: Scraped article storage
- **Processed News Table**: Analyzed article data
- **Automatic Migrations**: SQLAlchemy handles schema updates

#### ML Pipeline
- **Classification**: XLM-RoBERTa for corruption detection
- **NER**: Custom BIO tagging for entity extraction
- **Batch Processing**: Efficient handling of multiple articles

---

## 🔧 Configuration

### Environment Variables
```bash
# Database Configuration
DATABASE_URL=sqlite+aiosqlite:///./corruption_tracker.db

# Server Configuration
HOST=0.0.0.0
PORT=8000

# ML Model Paths
CLASSIFIER_MODEL_PATH=models/classifier
NER_MODEL_PATH=models/ner
```

### Scheduler Configuration
```python
# In app/services/scheduler.py
SCRAPING_INTERVAL = 60  # minutes
PROCESSING_INTERVAL = 30  # minutes
```

### ML Model Configuration
```python
# Classification thresholds
CORRUPTION_THRESHOLD = 0.5

# NER confidence thresholds
ENTITY_CONFIDENCE_THRESHOLD = 0.7
```

---

## 🔍 Troubleshooting

### Common Issues

#### 1. Server Won't Start
```bash
# Check Python version
python --version

# Check dependencies
conda run python -c "import fastapi; print('OK')"

# Check port availability
netstat -ano | findstr :8000
```

#### 2. Import Errors
```bash
# Reinstall dependencies
conda run pip install -r requirements.txt --force-reinstall

# Check conda environment
conda info --envs
```

#### 3. Database Errors
```bash
# Remove database file and restart
rm corruption_tracker.db
python -m uvicorn app.main:app --reload
```

#### 4. ML Model Errors
```bash
# Check if transformers is available
conda run python -c "import transformers; print('OK')"

# Retrain models
python app/ml/train_classifier.py
```

### Performance Issues

#### Slow Dashboard Loading
- **Cause**: Complex database queries
- **Solution**: Add database indexes, optimize queries

#### High Memory Usage
- **Cause**: Large ML models loaded in memory
- **Solution**: Use model quantization or unload unused models

#### Scraping Failures
- **Cause**: Website changes or network issues
- **Solution**: Update scraping selectors, add retry logic

### Logs and Debugging

#### Enable Debug Logging
```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

#### Check Application Logs
```bash
# Server logs appear in terminal when running
# Check background process logs
tail -f /path/to/logs/app.log
```

---

## 📈 Performance

### Benchmarks (Approximate)

| Operation | Time | Notes |
|-----------|------|--------|
| Health Check | < 100ms | Cached response |
| News Scraping | 5-30s | Depends on sources |
| Article Processing | 2-10s | Per article batch |
| ML Classification | 200-500ms | Per article |
| NER Extraction | 300-800ms | Per article |
| Dashboard Load | < 200ms | Static files |
| API Response | < 150ms | Simple queries |

### Optimization Strategies

#### Database Optimization
```sql
-- Add indexes for better performance
CREATE INDEX idx_corruption ON processed_news(is_corruption);
CREATE INDEX idx_published_date ON processed_news(published_date);
CREATE INDEX idx_source ON processed_news(source_name);
```

#### ML Model Optimization
```python
# Use model quantization for faster inference
model = AutoModelForSequenceClassification.from_pretrained(
    model_path,
    torch_dtype=torch.float16,  # Use half precision
    device_map="auto"  # Automatic device placement
)
```

#### Caching Strategy
```python
# Implement Redis caching for frequently accessed data
from cachetools import TTLCache
cache = TTLCache(maxsize=1000, ttl=300)  # 5-minute cache
```

---

## 🤝 Contributing

### Development Setup
```bash
# Fork the repository
git clone https://github.com/yourusername/nepali-corruption-tracker.git
cd nepali-corruption-tracker

# Create feature branch
git checkout -b feature/new-feature

# Install development dependencies
pip install -r requirements-dev.txt
```

### Code Style
```bash
# Run linting
flake8 app/ --max-line-length=88

# Run tests
pytest

# Format code
black app/
isort app/
```

### Adding New Features

#### 1. New News Source
```python
# In app/services/scraper.py
async def scrape_new_source(self) -> List[NewsArticle]:
    # Implement scraping logic
    pass
```

#### 2. New ML Model
```python
# In app/services/
class NewModelService:
    def __init__(self, model_path: str):
        # Initialize model
        pass
```

#### 3. New API Endpoint
```python
# In app/routers/
@router.post("/new-endpoint")
async def new_endpoint(data: RequestModel) -> ResponseModel:
    # Implement endpoint logic
    pass
```

### Testing
```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest --cov=app --cov-report=html

# Run specific test
pytest tests/test_scraper.py::test_onlinekhabar_scraping
```

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

### Third-party Licenses
- **FastAPI**: MIT License
- **SQLAlchemy**: MIT License
- **Transformers**: Apache 2.0
- **Chart.js**: MIT License

---

## 🙏 Acknowledgments

- **Hugging Face** for transformers library
- **FastAPI** community for excellent documentation
- **Chart.js** for visualization capabilities
- **Nepali NLP Community** for language processing resources

---

## 📞 Support

### Issues
- **Bug Reports**: [GitHub Issues](https://github.com/yourusername/nepali-corruption-tracker/issues)
- **Feature Requests**: [GitHub Discussions](https://github.com/yourusername/nepali-corruption-tracker/discussions)

### Documentation
- **API Docs**: http://localhost:8000/docs (when running)
- **Dashboard**: http://localhost:8000/dashboard (when running)

---

**Happy Tracking! 🕵️‍♂️**
*Built with ❤️ for transparency and accountability in Nepal*

## API Endpoints

### News Endpoints
- `GET /news/latest` - Get latest corruption news
- `GET /news/stats` - Show analytics statistics

### ML Endpoints
- `POST /classify` - Run corruption classifier on text
- `POST /ner` - Run entity extraction on text

### Dashboard
- `GET /dashboard/data` - Provide JSON for dashboard visualization

## 🎨 Frontend Dashboard

The application includes a modern web dashboard built with HTML, CSS, and JavaScript:

### Dashboard Features
- **Real-time Analytics**: Live charts showing corruption trends and statistics
- **Interactive Charts**: Source distribution and timeline visualizations using Chart.js
- **Article Browser**: Filter and view corruption-related news articles
- **Entity Analysis**: Test text analysis for corruption detection and named entity extraction
- **Manual Controls**: Trigger scraping and processing operations
- **Responsive Design**: Works on desktop and mobile devices

### Accessing the Dashboard
- **Main Dashboard**: Visit `http://localhost:8000/dashboard`
- **API Testing**: Visit `http://localhost:8000/api-test` for interactive API testing
- **API Docs**: Visit `http://localhost:8000/docs` for Swagger documentation

### Dashboard Sections
1. **Overview**: Key statistics and recent corruption articles
2. **Articles**: Browse and filter news articles
3. **Analytics**: Charts and entity rankings
4. **Entities**: Text analysis and entity extraction tools

## Project Structure

```
nepali-corruption-tracker/
├── app/
│   ├── main.py                 # FastAPI application
│   ├── routers/               # API route handlers
│   │   ├── news.py
│   │   ├── ml.py
│   │   └── dashboard.py
│   ├── models/                # Pydantic schemas
│   │   ├── news.py
│   │   └── ml.py
│   ├── services/              # Business logic
│   │   ├── scraper.py
│   │   ├── classifier.py
│   │   └── ner_service.py
│   ├── pipelines/             # Processing pipelines
│   │   └── processing.py
│   ├── database/              # Database models and connection
│   │   ├── models.py
│   │   └── connection.py
│   └── ml/                    # ML training scripts
│       ├── train_classifier.py
│       └── train_ner.py
├── static/                    # Frontend assets
│   ├── html/                  # HTML pages
│   │   ├── dashboard.html     # Main dashboard
│   │   ├── api-test.html      # API testing interface
│   │   └── index.html         # Welcome page
│   ├── css/                   # Stylesheets
│   │   └── dashboard.css      # Dashboard styling
│   └── js/                    # JavaScript
│       └── dashboard.js       # Dashboard functionality
├── models/                    # Saved ML models
│   ├── classifier/
│   └── ner/
├── requirements.txt
└── README.md
```

## ML Models

### Corruption Classifier
- **Model**: XLM-RoBERTa base
- **Task**: Binary classification (corruption vs non-corruption)
- **Training**: Fine-tuned on Nepali news dataset

### NER Model
- **Model**: XLM-RoBERTa base for token classification
- **Labels**: PERSON_ACCUSED, ORGANIZATION_INVOLVED, SCANDAL_NAME
- **Format**: BIO tagging scheme

## Database

Uses SQLite with SQLAlchemy ORM:
- `raw_news` table: Raw scraped articles
- `processed_news` table: Classified and NER-processed articles

## Background Tasks

- **News Scraping**: Runs every 60 minutes
- **Processing Pipeline**: Triggers after scraping completes
- Classification → NER → Database storage

## Development

### Training Custom Models

1. Prepare your dataset in the required format
2. Update training scripts with your data paths
3. Run training scripts
4. Models will be saved to `models/` directory

### Adding New News Sources

1. Create new scraper function in `app/services/scraper.py`
2. Add to the main scraping pipeline
3. Update database models if needed

## API Documentation

Once running, visit `http://localhost:8000/docs` for interactive API documentation.

## License

MIT License
