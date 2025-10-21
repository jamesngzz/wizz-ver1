# Teacher Assistant

An AI-powered teaching assistant application for grading student exams and providing detailed feedback.

## Features

- 📝 OCR and analysis of exam questions from images
- 🧠 Automatic solution generation for math problems
- ✏️ Student submission processing and segmentation
- 📊 Automated grading with detailed feedback
- 🔍 Performance analysis and knowledge gap identification
- 📄 Comprehensive grading reports

## Local Setup

### Prerequisites

- Python 3.9+
- OpenAI API key

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd teacher-assistant
   ```

2. **Create virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   
   Create a `.env` file in the project root:
   ```bash
   OPENAI_API_KEY=your_openai_api_key_here
   DATABASE_URL=sqlite:///./data/teacher_assistant_v2.db
   ```

5. **Run the application**
   ```bash
   streamlit run app.py
   ```

   The app will be available at `http://localhost:8501`

## Database

The application uses SQLite by default for local development. The database file will be automatically created in the `data/` directory on first run.

For production deployment with PostgreSQL, update the `DATABASE_URL` in your `.env` file:
```
DATABASE_URL=postgresql://user:password@host:port/database_name
```

## Docker Deployment (Optional)

If you prefer to use Docker:

```bash
# Set your OpenAI API key in docker-compose.yml or as environment variable
export OPENAI_API_KEY=your_key_here

# Start the services
docker-compose up -d

# The app will be available at http://localhost:8501
```

## Usage

1. **Step 1: Upload Exam** - Upload images of exam questions
2. **Step 2: Generate Solutions** - Create reference solutions for each question
3. **Step 3: Upload Submissions** - Upload student answer sheets
4. **Step 4: Grade & Analyze** - Automatically grade and generate detailed reports

## Tech Stack

- **Frontend**: Streamlit
- **Database**: SQLite (local) / PostgreSQL (production)
- **LLM**: OpenAI GPT models
- **ORM**: SQLAlchemy
- **Image Processing**: Pillow

## Project Structure

```
teacher-assistant/
├── app.py                 # Main Streamlit application
├── database/             
│   ├── db_manager.py      # Database operations
│   └── models.py          # SQLAlchemy models
├── services/             
│   ├── exam_analyzer.py   # Exam OCR and parsing
│   ├── grading_service.py # Grading logic
│   ├── solution_service.py # Solution generation
│   └── submission_processor.py # Submission handling
├── utils/                
│   ├── config.py          # Configuration
│   ├── prompts.py         # LLM prompts
│   └── schemas.py         # Data schemas
└── requirements.txt       # Python dependencies
```

## License

MIT License

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
