# 🏙️ Smart City Concern - AI Recommendation Engine

## 📋 Project Overview

**Smart City Concern** is an advanced AI-driven civic grievance management system for Hyderabad that enables citizens to report issues, automatically processes complaints using NLP and machine learning, and provides intelligent resolution suggestions to municipal officers.

### 🎯 Mission
Transform civic complaint management from reactive to proactive using AI, ensuring faster response times, better resource allocation, and improved citizen satisfaction.

---

## 🚀 Key Features

### 🤖 AI-Powered Features
- **Intelligent Complaint Classification** - Automatic department assignment using NLP
- **Priority Scoring** - ML-based urgency assessment
- **AI Resolution Suggestions** - Contextual recommendations using Flan-T5
- **Multilingual Support** - Telugu/English processing with translation
- **Duplicate Detection** - Semantic similarity analysis
- **Entity Recognition** - Location, person, and organization extraction

### 📱 User Interfaces
- **Citizen Portal** - Modern HTML interface for complaint submission
- **Admin Dashboard** - Real-time monitoring and analytics
- **Officer Dashboard** - Complaint management and resolution
- **Twitter Integration** - Social media monitoring for complaints

### 🔧 Technical Features
- **Real-time Processing** - Instant AI suggestion generation
- **Geospatial Analysis** - Location-based insights and heatmaps
- **Multi-channel Support** - Web, mobile, and social media
- **Notification System** - SMS, email, and WhatsApp alerts

---

## 🏗️ System Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend API   │    │   Database      │
│                 │    │                 │    │                 │
│ • Citizen Portal│◄──►│ • Flask Server  │◄──►│ • MongoDB       │
│ • Admin Dashboard│    │ • AI Pipeline   │    │ • Complaints    │
│ • Officer Portal│    │ • NLP Processing│    │ • Users         │
│ • Twitter Monitor│   │ • Notification  │    │ • Analytics     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │   AI Services   │
                       │                 │
                       │ • Flan-T5 Model │
                       │ • Transformers  │
                       │ • Rule Engine   │
                       │ • Geocoder      │
                       └─────────────────┘
```

---

## 👥 User Roles & Responsibilities

### 🏛️ **Citizen**
**Role**: Issue Reporter & Feedback Provider

**Responsibilities**:
- Submit civic complaints through multiple channels
- Provide detailed descriptions and evidence
- Track complaint status and resolution
- Rate service quality

**Access**:
- Citizen Portal (Web)
- Twitter (Social Media)
- Mobile-responsive interface

**Features Available**:
- ✅ Complaint submission in multiple languages
- ✅ Image evidence upload
- ✅ Real-time status tracking
- ✅ AI resolution suggestions
- ✅ Location-based reporting

---

### 👨‍💼 **Municipal Officer**
**Role**: Field Operations & Resolution

**Responsibilities**:
- Review assigned complaints
- Implement AI-suggested resolutions
- Update complaint status
- Coordinate field teams
- Provide resolution feedback

**Access**:
- Officer Dashboard (Web)
- Mobile field access
- Real-time notifications

**Features Available**:
- ✅ Complaint queue management
- ✅ AI suggestion generator
- ✅ Status updates
- ✅ Location mapping
- ✅ Team coordination tools

---

### 📊 **Admin/Municipal Manager**
**Role**: System Administration & Analytics

**Responsibilities**:
- Monitor system performance
- Analyze complaint trends
- Manage department resources
- Generate reports
- Configure AI parameters

**Access**:
- Admin Dashboard (Web)
- Advanced analytics
- System configuration

**Features Available**:
- ✅ Real-time analytics dashboard
- ✅ Department performance metrics
- ✅ Geospatial heatmaps
- ✅ AI suggestion management
- ✅ System health monitoring
- ✅ Twitter stream management

---

### 🤖 **AI System**
**Role**: Intelligent Processing Assistant

**Responsibilities**:
- Automatic complaint classification
- Priority assessment
- Resolution suggestion generation
- Duplicate detection
- Language processing

**Capabilities**:
- ✅ NLP-based text analysis
- ✅ Multi-language support (English/Telugu)
- ✅ Contextual suggestions
- ✅ Rule-based fallbacks
- ✅ Real-time processing

---

## 🔄 Complete Data Flow

### 1️⃣ **Complaint Submission Flow**

```
Citizen Portal
    ↓ [Submit Complaint]
Backend API (/api/complaints/submit)
    ↓ [NLP Processing]
┌─────────────────────────────────────────┐
│ 1. Language Detection & Translation     │
│ 2. Entity Recognition                    │
│ 3. Department Classification            │
│ 4. Priority Scoring                     │
│ 5. Duplicate Detection                  │
│ 6. AI Suggestion Generation              │
└─────────────────────────────────────────┘
    ↓ [Store in MongoDB]
Database
    ↓ [Real-time Sync]
Admin Dashboard + Officer Dashboard
```

### 2️⃣ **AI Suggestion Generation Flow**

```
Complaint Text + Department + Priority
    ↓ [Input Processing]
AI Engine (Flan-T5 + Rule-based)
    ↓ [Context Analysis]
┌─────────────────────────────────────────┐
│ Rule-based Suggestions (Fallback)       │
│ • Department-specific actions            │
│ • Priority-based timing                 │
│ • Standard procedures                   │
└─────────────────────────────────────────┘
    ↓ [AI Processing]
Flan-T5 Model (Google)
    ↓ [Text Generation]
┌─────────────────────────────────────────┐
│ Contextual AI Suggestions               │
│ • Customized resolution steps          │
│ • Resource allocation recommendations   │
│ • Timeline estimates                    │
└─────────────────────────────────────────┘
    ↓ [Output]
Formatted Suggestion with Urgency Notes
```

### 3️⃣ **Officer Resolution Flow**

```
Officer Dashboard
    ↓ [View Complaint]
Complaint Details + AI Suggestion
    ↓ [Review & Act]
Field Operations
    ↓ [Update Status]
Backend API (/api/complaints/update-status)
    ↓ [Database Update]
MongoDB
    ↓ [Real-time Sync]
Citizen Portal (Status Update)
```

---

## 📁 Project Structure

```
Smart-City-Concern/
├── 📂 backend/                    # Core API and AI processing
│   ├── app.py                     # Main Flask application
│   ├── recommender.py             # AI suggestion engine
│   ├── nlp_pipeline.py            # NLP processing pipeline
│   ├── multilingual.py            # Language translation
│   ├── geocoder.py               # Location services
│   ├── db.py                     # Database operations
│   └── notifier.py               # Notification system
├── 📂 portal/                    # Citizen-facing interfaces
│   ├── citizen_portal.html       # Main citizen interface
│   └── citizen_portal.py         # Legacy Streamlit version
├── 📂 dashboard/                 # Admin and officer interfaces
│   ├── admin_dashboard_enhanced.html  # Admin analytics
│   ├── officer_dashboard.html    # Officer management
│   ├── web_server.py            # Dashboard API server
│   └── static/                   # CSS, JS, images
├── 📂 twitter/                   # Social media integration
│   ├── demo_twitter_monitor.py   # Twitter monitoring
│   └── requirements.txt          # Twitter dependencies
├── 📂 tests/                     # Testing and validation
│   ├── test_api.py               # API testing
│   ├── system_check.py           # System health checks
│   └── generate_report.py        # Report generation
├── 📂 PROMPTS/                   # AI prompts and configurations
│   ├── PART_1/                   # Core system prompts
│   └── PART_2/                   # Feature enhancement prompts
├── .env                         # Environment variables
├── requirements.txt             # Python dependencies
└── README_AI_RECOMMENDATION_ENGINE.md  # This file
```

---

## 🛠️ Technology Stack

### **Backend Technologies**
- **Flask** - Web framework and API server
- **MongoDB** - NoSQL database for complaint storage
- **Transformers** - HuggingFace for NLP and AI models
- **Flan-T5** - Google's text generation model
- **scikit-learn** - Machine learning and similarity analysis
- **pymongo** - MongoDB Python driver

### **Frontend Technologies**
- **HTML5/CSS3/JavaScript** - Modern web standards
- **Bootstrap** - Responsive UI framework
- **Chart.js** - Data visualization
- **Font Awesome** - Icon library
- **Poppins Font** - Modern typography

### **AI/ML Technologies**
- **NLP Pipeline** - Custom text processing
- **Sentence-BERT** - Semantic similarity analysis
- **NER (Named Entity Recognition)** - Location/entity extraction
- **Rule Engine** - Fallback suggestion system
- **Multilingual Processing** - English/Telugu support

### **Integration Technologies**
- **Twitter API v2** - Social media monitoring
- **Twilio API** - SMS notifications
- **Email SMTP** - Email notifications
- **WhatsApp API** - WhatsApp notifications
- **Google Maps API** - Geospatial services

---

## 🚀 Getting Started

### **Prerequisites**
- Python 3.8+
- MongoDB database
- Node.js (for frontend tools)
- API keys for Twitter, Twilio, Email services

### **Installation**

1. **Clone the Repository**
```bash
git clone <repository-url>
cd Smart-City-Concern
```

2. **Install Python Dependencies**
```bash
pip install -r requirements.txt
```

3. **Setup Environment Variables**
```bash
cp .env.example .env
# Edit .env with your API keys and configurations
```

4. **Start MongoDB**
```bash
# Start MongoDB service
mongod
```

5. **Start Backend Server**
```bash
cd backend
python app.py
# Backend runs on http://localhost:5000
```

6. **Start Dashboard Server**
```bash
cd dashboard
python web_server.py
# Dashboard runs on http://localhost:8503
```

7. **Access Applications**
- **Citizen Portal**: http://localhost:8503/portal/citizen_portal.html
- **Admin Dashboard**: http://localhost:8503/
- **Officer Dashboard**: http://localhost:8503/officer

---

## 🔧 Configuration

### **Environment Variables (.env)**

```bash
# Flask Configuration
SECRET_KEY=your_secret_key
FLASK_DEBUG=True

# MongoDB Configuration
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/
MONGO_DB_NAME=smart_city_concern

# Twitter API Configuration
TWITTER_BEARER_TOKEN=your_bearer_token
TWITTER_API_KEY=your_api_key
TWITTER_API_SECRET=your_api_secret
TWITTER_ACCESS_TOKEN=your_access_token
TWITTER_ACCESS_SECRET=your_access_secret

# Email Configuration
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password

# SMS Configuration (Twilio)
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
TWILIO_FROM_NUMBER=+1234567890

# OpenAI API Configuration (Optional)
OPENAI_API_KEY=your_openai_api_key

# Project Configuration
CITY_NAME=Hyderabad
PROJECT_TWITTER_HANDLE=@smartcityhyd
```

### **AI Model Configuration**

The system uses **Google Flan-T5-Base** model for AI suggestions:
- **Model Size**: ~250MB (lightweight, CPU-friendly)
- **Response Time**: 2-5 seconds per suggestion
- **Fallback**: Rule-based suggestions always available
- **Languages**: English (with translation support for Telugu)

---

## 📊 API Endpoints

### **Complaint Management**
- `POST /api/complaints/submit` - Submit new complaint
- `GET /api/complaints/track/{ticket_id}` - Track complaint status
- `PUT /api/complaints/update-status/{ticket_id}` - Update complaint status

### **AI Suggestion Engine**
- `GET /api/complaints/suggest/{ticket_id}` - Get AI suggestion for ticket
- `POST /api/complaints/suggest/temp` - Generate suggestion for custom input

### **Dashboard APIs**
- `GET /api/tickets` - Get all complaints with filtering
- `GET /api/tickets/{ticket_id}` - Get specific complaint details
- `POST /api/tickets/search` - Search complaints
- `GET /api/dashboard/stats` - Get dashboard statistics
- `GET /api/stream/activity` - Get live activity stream

### **Admin APIs**
- `GET /api/admin/stats` - Administrative statistics
- `GET /api/admin/by-department` - Department-wise statistics
- `GET /api/admin/by-priority` - Priority-wise statistics

---

## 🎯 AI Recommendation Engine Details

### **How It Works**

1. **Input Processing**
   - Complaint text analysis
   - Department classification
   - Priority assessment
   - Language detection

2. **Context Analysis**
   - Entity extraction (locations, people, organizations)
   - Sentiment analysis
   - Urgency detection
   - Historical pattern matching

3. **Suggestion Generation**
   - **Primary**: Flan-T5 model for contextual suggestions
   - **Fallback**: Rule-based department-specific actions
   - **Enhancement**: Priority-based urgency notes

4. **Output Formatting**
   - Actionable resolution steps
   - Timeline recommendations
   - Resource allocation suggestions
   - Priority-specific urgency indicators

### **Department-Specific Suggestions**

**Sanitation Department**:
- Garbage collection scheduling
- Street cleaning deployment
- Waste management notices
- Public health interventions

**Roads & Infrastructure**:
- Pothole repair dispatch
- Street maintenance scheduling
- Traffic management measures
- Infrastructure inspections

**Water Supply**:
- Leakage repair teams
- Pipeline maintenance
- Water tanker deployment
- Quality testing procedures

**Electricity**:
- Power outage response
- Streetlight maintenance
- Transformer inspections
- Emergency repair protocols

**Public Safety**:
- Police coordination
- Safety officer dispatch
- CCTV installation
- Emergency response measures

### **Priority-Based Urgency**

- **High Priority**: ⚠️ HIGH PRIORITY — Respond within 2 hours
- **Medium Priority**: Action required within 24 hours
- **Low Priority**: Standard response time

---

## 📱 User Interface Features

### **Citizen Portal Features**
- **Multi-language Support**: English, Telugu, Tenglish
- **Image Upload**: Drag-and-drop evidence submission
- **Real-time Tracking**: Live status updates
- **AI Suggestions**: Immediate resolution recommendations
- **Mobile Responsive**: Works on all devices
- **Location Services**: GPS and manual location input

### **Admin Dashboard Features**
- **Real-time Analytics**: Live complaint statistics
- **Department Performance**: Individual department metrics
- **Geospatial Heatmaps**: Location-based complaint patterns
- **AI Suggestion Generator**: Create custom suggestions
- **Twitter Integration**: Social media monitoring
- **System Health**: Service status monitoring

### **Officer Dashboard Features**
- **Complaint Queue**: Assigned and unassigned complaints
- **AI Integration**: Built-in suggestion tools
- **Status Management**: Real-time status updates
- **Location Mapping**: Visual complaint locations
- **Mobile Access**: Field-friendly interface
- **Team Coordination**: Assignment and tracking tools

---

## 🔔 Notification System

### **Multi-Channel Notifications**
- **SMS Alerts**: Twilio integration for urgent notifications
- **Email Notifications**: SMTP-based detailed updates
- **WhatsApp Messages**: Business API for rich notifications
- **Twitter Updates**: Public status announcements

### **Notification Triggers**
- New complaint submission
- Status changes
- Resolution updates
- High-priority escalations
- System alerts

---

## 📈 Analytics & Reporting

### **Real-time Metrics**
- Total complaints by department
- Resolution time analysis
- Priority distribution
- Geographic hotspots
- Citizen satisfaction scores

### **Advanced Analytics**
- Trend analysis over time
- Department performance comparison
- Resource utilization metrics
- AI suggestion accuracy
- System performance indicators

### **Export Capabilities**
- CSV data export
- PDF report generation
- Custom date ranges
- Filtered data sets

---

## 🧪 Testing & Quality Assurance

### **Test Scripts**
- `test_data_flow.py` - End-to-end data flow testing
- `test_api.py` - API endpoint testing
- `system_check.py` - System health validation

### **Quality Metrics**
- AI suggestion accuracy
- Response time measurement
- System uptime monitoring
- User satisfaction tracking

---

## 🔒 Security & Privacy

### **Data Protection**
- Encrypted API communications
- Secure database connections
- User data anonymization
- GDPR compliance considerations

### **Access Control**
- Role-based access permissions
- Authentication mechanisms
- Session management
- Audit logging

---

## 🚀 Performance Optimization

### **Caching Strategies**
- API response caching
- Database query optimization
- Static asset caching
- AI model caching

### **Scalability Features**
- Horizontal scaling support
- Load balancing ready
- Database indexing
- CDN integration ready

---

## 🔄 Continuous Integration

### **Deployment Pipeline**
- Automated testing
- Code quality checks
- Security scanning
- Performance monitoring

### **Monitoring & Logging**
- Application logging
- Performance metrics
- Error tracking
- User analytics

---

## 🤝 Contributing Guidelines

### **Development Workflow**
1. Fork the repository
2. Create feature branch
3. Implement changes
4. Add tests
5. Submit pull request

### **Code Standards**
- Python PEP 8 compliance
- JavaScript ES6+ standards
- HTML5 semantic markup
- CSS3 best practices

---

## 📞 Support & Contact

### **Technical Support**
- **Documentation**: This README file
- **Issue Tracking**: GitHub Issues
- **Community Forum**: [Link to forum]
- **Email Support**: support@smartcityhyd.gov

### **Emergency Contacts**
- **System Administrator**: admin@smartcityhyd.gov
- **Technical Lead**: techlead@smartcityhyd.gov
- **Municipal Coordinator**: municipal@smartcityhyd.gov

---

## 📜 License & Terms

### **License**
MIT License - See LICENSE file for details

### **Terms of Use**
- Government use only
- Data privacy compliance required
- Attribution requirements
- Commercial use restrictions

---

## 🗺️ Roadmap & Future Enhancements

### **Phase 2 Features**
- **Mobile Applications**: Native iOS and Android apps
- **Advanced AI**: GPT-4 integration for complex suggestions
- **IoT Integration**: Sensor data for automatic issue detection
- **Blockchain**: Immutable complaint tracking

### **Phase 3 Features**
- **Predictive Analytics**: Anticipatory issue detection
- **Citizen Engagement**: Community voting and feedback
- **Resource Optimization**: AI-driven resource allocation
- **Multi-city Expansion**: Support for other municipalities

---

## 🎉 Success Metrics

### **Key Performance Indicators**
- **Response Time**: < 2 hours for high priority
- **Resolution Rate**: > 90% within SLA
- **Citizen Satisfaction**: > 4.5/5 rating
- **AI Accuracy**: > 85% suggestion relevance
- **System Uptime**: > 99.5% availability

### **Impact Goals**
- **Faster Resolutions**: 50% reduction in resolution time
- **Better Resource Allocation**: 30% improvement in efficiency
- **Higher Citizen Satisfaction**: 40% increase in positive feedback
- **Cost Reduction**: 25% savings in operational costs

---

## 📚 Additional Resources

### **Documentation**
- [API Documentation](./docs/api.md)
- [AI Model Details](./docs/ai-models.md)
- [Deployment Guide](./docs/deployment.md)
- [User Manual](./docs/user-manual.md)

### **Training Materials**
- [Admin Dashboard Tutorial](./training/admin-dashboard.md)
- [Officer Portal Guide](./training/officer-guide.md)
- [Citizen Portal Instructions](./training/citizen-guide.md)

### **Technical References**
- [Flan-T5 Model Paper](https://arxiv.org/abs/2210.11416)
- [HuggingFace Transformers](https://huggingface.co/transformers/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Flask Framework](https://flask.palletsprojects.com/)

---

## 🏆 Project Achievements

### **Technical Innovations**
- ✅ First AI-powered civic complaint system in Hyderabad
- ✅ Multilingual support with real-time translation
- ✅ Hybrid AI approach (ML + rule-based)
- ✅ Real-time social media integration
- ✅ Geospatial analytics and heatmaps

### **User Experience Excellence**
- ✅ Intuitive citizen portal design
- ✅ Mobile-responsive interfaces
- ✅ Real-time status tracking
- ✅ Multi-channel notifications
- ✅ Accessibility compliance

### **Operational Efficiency**
- ✅ Automated complaint classification
- ✅ Intelligent resource allocation
- ✅ Predictive priority scoring
- ✅ Standardized resolution procedures
- ✅ Performance analytics

---

*This document represents the complete technical and functional specification for the Smart City Concern AI Recommendation Engine. For specific implementation details or technical support, please refer to the contact information above.*

**Last Updated**: March 2026
**Version**: 2.0
**Maintainer**: Smart City Concern Development Team
# Smart-City
