# AI-Based College Resource Booking System

A complete full-stack system that combines C++ OOP backend with Python-based Machine Learning for intelligent college resource booking recommendations.

## 🏗️ System Architecture

```
Web Frontend (HTML/CSS/JavaScript)
        ↓
Flask API (Python)
        ↓
Trained ML Model (.pkl)
        ↓
Prediction Response

C++ Backend (OOP)
        ↓
history.txt (booking data)
        ↓
Converted to CSV for ML training
```

## 📁 Folder Structure

```
CollegeBookingSystem/
│
├── cpp_backend/
│   ├── main.cpp              # Main C++ application
│   ├── User.h                # Abstract User class
│   ├── Student.h             # Student class (inherits User)
│   ├── Faculty.h             # Faculty class (inherits User)
│   ├── Booking.h             # Booking data class
│   ├── BookingManager.h      # Booking management system
│   ├── MLRecommendation.h    # ML-based recommendations
│   ├── data/
│   │   └── history.txt       # Booking history file
│   └── booking.exe           # Compiled C++ executable
│
├── ml_models/
│   ├── booking_dataset.csv   # Generated dataset (180 records)
│   ├── generate_dataset.py   # Dataset generation script
│   ├── train_model.py        # ML training script
│   ├── model.pkl            # Trained Random Forest model
│   ├── label_encoder.pkl    # Label encoder for predictions
│   └── comparison_results.csv # Model performance comparison
│
├── web_app/
│   ├── app.py               # Flask web application
│   ├── templates/
│   │   ├── index.html       # Main booking interface
│   │   └── results.html     # Model performance page
│   └── static/
│       └── style.css        # Custom CSS styles
│
└── README.md                # This file
```

## 🚀 How to Run

### Prerequisites
- C++ Compiler (g++ with C++17 support)
- Python 3.7+
- Required Python packages: flask, pandas, scikit-learn, joblib

### Step 1: Install Python Dependencies
```bash
python -m pip install flask pandas scikit-learn joblib
```

### Step 2: Compile C++ Backend
```bash
cd cpp_backend
g++ main.cpp -std=c++17 -o booking
```

### Step 3: Run C++ Application
```bash
cd cpp_backend
./booking.exe
```

### Step 4: Start Web Application
```bash2
cd web_app
python app.py
```

Access the web interface at: http://localhost:5000

## 🤖 Machine Learning Component

### Dataset Generation
- **Records**: 180 automatically generated booking records
- **Features**: UserID, RoomNo, Day, Slot
- **Rooms**: 4001-4050 (50 rooms)
- **Days**: Monday-Friday
- **Slots**: 10-12, 12-2, 2-4

### Model Training
Three ML algorithms are trained and compared:

1. **Decision Tree Classifier**
   - Accuracy: ~27.78%
   - Baseline model for comparison

2. **Random Forest Classifier**
   - Accuracy: ~22.22%
   - Ensemble method with 100 trees

3. **K-Nearest Neighbors (KNN)**
   - Accuracy: ~19.44%
   - R² Score: -2.28
   - MSE: 1.64

### Model Selection
The system automatically selects the model with the highest accuracy (currently Decision Tree).

## 🎯 Features

### C++ Backend Features
- **OOP Implementation**: Full object-oriented design with abstraction, inheritance, polymorphism, and encapsulation
- **User Management**: Separate Student and Faculty classes with different menu options
- **Booking System**: Complete room booking with availability checking
- **Smart Suggestions**: ML-based alternative slot recommendations
- **Data Persistence**: Automatic saving to history.txt
- **Sample Data**: Auto-generation of 20 sample records if history is empty

### Web Interface Features
- **Modern UI**: Responsive Bootstrap-based interface
- **AI Recommendations**: Real-time slot prediction using trained ML model
- **Input Validation**: Client and server-side validation for user inputs
- **Performance Metrics**: View detailed model comparison results
- **Error Handling**: Graceful handling of missing models or data

### Integration Features
- **Auto-training**: Automatically trains ML model if not found
- **Path Resolution**: Smart path handling for cross-platform compatibility
- **Error Recovery**: Automatic fallback and error reporting
- **Real-time Processing**: Instant AI recommendations via web interface

## 📊 Sample Outputs

### C++ Application Output
```
=== COLLEGE RESOURCE BOOKING SYSTEM ===

=== MAIN MENU ===
1. Student Login
2. Faculty Login
3. Exit

Enter your choice: 1
Enter User ID: S001
Enter Name: Alice

=== STUDENT MENU ===
1. Book Room
2. View Bookings
3. Exit

Enter your choice: 1

=== BOOK A ROOM ===
Enter Room Number (4001-4050): 4001
Enter Day (Mon-Fri): Mon
Enter Date (YYYY-MM-DD): 2024-03-01
Enter Slot (10-12, 12-2, 2-4): 10-12
Booking successful!
```

### Web Interface Output
- **Recommended Slot**: AI suggests optimal time slot based on historical patterns
- **Alternative Options**: Shows other available slots for the same room
- **Booking Details**: Complete summary of user input and AI recommendation

### ML Training Output
```
=== ML MODEL TRAINING ===
Loaded dataset with 180 records

Training Decision Tree...
Decision Tree Accuracy: 0.2778

Training Random Forest...
Random Forest Accuracy: 0.2222

Training KNN...
KNN Accuracy: 0.1944
KNN R² Score: -2.2778
KNN MSE: 1.6389

Best Model: Decision Tree with accuracy: 0.2778
Best model saved as: model.pkl
```

## 🎓 VIVA Section

### OOP Concepts Implementation

1. **Abstraction**: 
   - `User` is an abstract class that defines the interface for all user types
   - Hides implementation details, exposes only essential methods

2. **Inheritance**: 
   - `Student` and `Faculty` classes inherit from `User` base class
   - Reuse common functionality while adding specific behavior

3. **Polymorphism**: 
   - `menu()` method is virtual in `User` class
   - Different implementations for `Student` and `Faculty`
   - Runtime method binding based on object type

4. **Encapsulation**: 
   - `Booking` class has private data members
   - Public getter methods provide controlled access
   - Data hiding prevents direct manipulation

5. **Composition**: 
   - `BookingManager` uses `MLRecommendation` and file management
   - "Has-a" relationship between classes

### ML Model Analysis

**Decision Tree**: 
- Accuracy: ~27.78%
- Fast training and prediction
- Easy to interpret
- Selected as best model for this dataset

**Random Forest**: 
- Accuracy: ~22.22%
- Ensemble of multiple decision trees
- Generally more robust but underperformed here
- May require more data for better performance

**KNN**: 
- Accuracy: ~19.44%
- R² Score: -2.28 (negative indicates poor fit)
- Distance-based algorithm
- Not suitable for this categorical prediction task

### Integration Answer

The system demonstrates seamless integration between:

1. **C++ Backend**: Handles core booking operations with OOP design
2. **Python ML Pipeline**: Processes booking data and trains prediction models
3. **Flask Web Interface**: Provides user-friendly frontend with AI recommendations
4. **Data Flow**: Booking history → CSV → ML Training → Real-time Predictions

The architecture follows best practices with clear separation of concerns, making it suitable for both academic projects and real-world applications.

## 🔧 Technical Specifications

- **C++ Standard**: C++17
- **Python Version**: 3.7+
- **ML Framework**: scikit-learn
- **Web Framework**: Flask
- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 5
- **Data Format**: CSV for ML training, TXT for C++ history
- **Model Format**: Pickle (.pkl) for trained models

## 🎯 Project Suitability

This system is ideal for:
- **4th Semester OOP Project**: Demonstrates complete OOP implementation
- **Hackathon Demo**: Full-stack AI application with real-time predictions
- **Viva Presentation**: Covers OOP, ML, web development, and system integration
- **Portfolio Project**: Shows end-to-end development skills

## 📈 Future Enhancements

- Database integration for better data persistence
- User authentication and authorization
- Real-time booking status updates
- Mobile application development
- Advanced ML algorithms for better accuracy
- Integration with college calendar systems

---

**Developed by**: AI Assistant  
**Date**: 2024  
**Version**: 1.0
