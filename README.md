# MediTrack AI - Healthcare Assistant Application

A comprehensive full-stack healthcare assistant application built with Flask and modern web technologies.

## Features

### 🏥 Core Healthcare Features
- **Medication Management**: Add, track, and manage medications with dosage and frequency
- **Smart Reminders**: Automated medication reminders and adherence tracking
- **Adherence Analytics**: Visual progress tracking and medication compliance reports

### 🤖 AI-Powered Features
- **Symptom Triage**: AI-based analysis suggesting possible conditions based on symptoms
- **Conversational AI**: Natural language processing for health-related queries
- **Context Awareness**: Remembers previous conversations for better responses
- **Smart Response Logic**: Avoids repetition and provides contextual answers

### 📚 Health Information System
- **Real-time Health Info**: Updated guidance on conditions like PCOD, diabetes, hypertension
- **Comprehensive Health Library**: Detailed information on symptoms, management, and diet tips
- **Interactive Health Cards**: Easy-to-navigate health condition information

### 💻 Modern User Interface
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Intuitive Navigation**: Tab-based interface for easy feature access
- **Real-time Updates**: Live medication logging and adherence tracking
- **Modern Styling**: Gradient backgrounds, smooth animations, and professional design

## Technology Stack

### Backend
- **Flask**: Lightweight Python web framework
- **SQLAlchemy**: Database ORM for data management
- **SQLite**: Embedded database for simplicity
- **Flask-CORS**: Cross-origin resource sharing support

### Frontend
- **HTML5/CSS3**: Modern web standards
- **JavaScript (ES6+)**: Interactive functionality
- **Font Awesome**: Professional icons
- **Responsive CSS Grid/Flexbox**: Modern layout techniques

### AI & Data Processing
- **Custom AI Engine**: Built-in symptom analysis and conversational AI
- **Context Management**: Conversation history and user preference tracking
- **Health Knowledge Base**: Curated medical information database

## Installation & Setup

### Prerequisites
- Python 3.7 or higher
- pip (Python package installer)

### Quick Start

1. **Clone or Download the Project**
   ```bash
   cd MediTrack
   ```

2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**
   ```bash
   python app.py
   ```

4. **Access the Application**
   Open your web browser and navigate to: `http://localhost:5000`

## Application Structure

```
MediTrack/
├── app.py                 # Main Flask application
├── requirements.txt       # Python dependencies
├── templates/
│   └── index.html        # Main HTML template
├── static/
│   ├── css/
│   │   └── style.css     # Application styles
│   └── js/
│       └── app.js        # Frontend JavaScript
└── README.md             # This file
```

## Usage Guide

### 1. Dashboard
- View today's medications and upcoming reminders
- Monitor medication adherence rates with visual progress bars
- Quick access to medication logging (Taken/Missed)

### 2. Medication Management
- **Add Medications**: Click "Add Medication" to register new prescriptions
- **Track Dosage**: Specify dosage amounts and frequency
- **Set Duration**: Define start and end dates for medication courses
- **Log Intake**: Mark medications as taken or missed with one click

### 3. AI Assistant
- **Natural Conversations**: Ask health-related questions in plain language
- **Symptom Analysis**: Describe symptoms to get possible condition suggestions
- **Quick Questions**: Use pre-defined buttons for common queries
- **Context Awareness**: AI remembers previous conversations for better responses

### 4. Health Information
- **Condition Guides**: Comprehensive information on PCOD, diabetes, hypertension
- **Management Tips**: Practical advice for condition management
- **Dietary Guidelines**: Nutrition recommendations for specific conditions
- **Interactive Cards**: Click on condition cards for detailed information

## API Endpoints

### User Management
- `POST /api/users` - Create new user
- `GET /api/users/<id>` - Get user information

### Medication Management
- `POST /api/medications` - Add new medication
- `GET /api/medications/<user_id>` - Get user's medications
- `POST /api/medication-log` - Log medication intake
- `GET /api/adherence/<user_id>` - Get adherence statistics

### AI Chat
- `POST /api/chat` - Send message to AI assistant

## Key Features Explained

### Medication Adherence Tracking
The application calculates adherence rates based on:
- Expected doses vs. actual doses taken
- 30-day rolling window for calculations
- Visual progress bars for easy understanding
- Individual medication and overall adherence rates

### AI Symptom Triage
The AI system:
- Analyzes user-described symptoms
- Matches symptoms to potential conditions
- Provides educational information (not medical diagnosis)
- Includes important disclaimers about consulting healthcare professionals

### Conversational AI
Features include:
- Context-aware responses based on conversation history
- Natural language processing for health queries
- Medication-related question handling
- Health condition information retrieval

### Real-time Health Information
The system provides:
- Up-to-date information on common conditions
- Management strategies and lifestyle tips
- Dietary recommendations
- Symptom recognition guides

## Customization Options

### Adding New Health Conditions
Edit the `HEALTH_INFO` dictionary in `app.py` to add new conditions:

```python
HEALTH_INFO['new_condition'] = {
    'name': 'Condition Name',
    'description': 'Detailed description',
    'symptoms': ['symptom1', 'symptom2'],
    'management': ['tip1', 'tip2'],
    'diet_tips': ['diet_tip1', 'diet_tip2']
}
```

### Extending AI Responses
Modify the `ConversationAI` class methods to add new response patterns:
- `handle_symptom_query()` - For symptom-related responses
- `handle_medication_query()` - For medication questions
- `handle_general_query()` - For general health queries

### UI Customization
- Modify `static/css/style.css` for styling changes
- Update `templates/index.html` for layout modifications
- Extend `static/js/app.js` for new functionality

## Security Considerations

### Current Implementation
- Basic user session management
- Input validation on forms
- CORS protection enabled
- SQL injection protection via SQLAlchemy ORM

### Production Recommendations
- Implement proper user authentication
- Add HTTPS/SSL encryption
- Use environment variables for sensitive configuration
- Implement rate limiting for API endpoints
- Add comprehensive input sanitization
- Use a production database (PostgreSQL/MySQL)

## Database Schema

### Users Table
- `id`: Primary key
- `name`: User's full name
- `email`: User's email address
- `created_at`: Account creation timestamp

### Medications Table
- `id`: Primary key
- `user_id`: Foreign key to users
- `name`: Medication name
- `dosage`: Dosage information
- `frequency`: How often to take
- `start_date`: When to start taking
- `end_date`: When to stop (optional)
- `notes`: Additional notes

### Medication Logs Table
- `id`: Primary key
- `medication_id`: Foreign key to medications
- `taken_at`: When the medication was taken
- `status`: taken/missed/skipped
- `notes`: Additional notes

### Conversations Table
- `id`: Primary key
- `user_id`: Foreign key to users
- `message`: User's message
- `response`: AI's response
- `context`: Conversation context (JSON)
- `created_at`: Message timestamp

## Troubleshooting

### Common Issues

1. **Database Errors**
   - Ensure SQLite permissions are correct
   - Delete `meditrack.db` and restart to reset database

2. **Port Already in Use**
   - Change the port in `app.py`: `app.run(debug=True, port=5001)`

3. **Module Import Errors**
   - Verify all dependencies are installed: `pip install -r requirements.txt`

4. **Static Files Not Loading**
   - Check file paths in `templates/index.html`
   - Ensure static folder structure is correct

## Future Enhancements

### Planned Features
- **Mobile App**: React Native or Flutter mobile application
- **Advanced Analytics**: Detailed health metrics and trends
- **Doctor Integration**: Share reports with healthcare providers
- **Medication Interactions**: Check for drug interactions
- **Appointment Scheduling**: Integration with calendar systems
- **Wearable Integration**: Sync with fitness trackers and smartwatches

### Technical Improvements
- **Real-time Notifications**: Push notifications for reminders
- **Offline Support**: Progressive Web App (PWA) capabilities
- **Advanced AI**: Integration with medical APIs and ML models
- **Multi-language Support**: Internationalization and localization
- **Voice Interface**: Speech recognition for hands-free interaction

## Contributing

This is a beginner-friendly project designed for learning and extension. Feel free to:
- Add new features
- Improve the UI/UX
- Enhance the AI capabilities
- Add more health conditions
- Improve security measures

## License

This project is created for educational purposes. Feel free to use, modify, and distribute as needed.

## Support

For questions or issues:
1. Check the troubleshooting section above
2. Review the code comments for implementation details
3. Test individual components to isolate issues

## Disclaimer

**Important Medical Disclaimer**: This application is for educational and informational purposes only. It is not intended to be a substitute for professional medical advice, diagnosis, or treatment. Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition. Never disregard professional medical advice or delay in seeking it because of something you have read in this application.

The AI-powered symptom analysis and health information provided are for general educational purposes and should not be considered as medical diagnosis or treatment recommendations.
