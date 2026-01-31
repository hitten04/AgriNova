# Requirements Document

## Introduction

AgriNova is a hyperlocal AI farming advisor specifically designed for Gujarat farmers. The system provides crop recommendations, yield predictions, profit calculations, and risk assessments using Gujarat-specific datasets and weather patterns. The platform focuses on district/taluka-level recommendations with explainable AI to help farmers make informed agricultural decisions.

## Glossary

- **AgriNova_System**: The complete AI farming advisor platform
- **Crop_Planner**: The module that generates crop recommendations
- **Yield_Predictor**: The ML model that predicts crop yields
- **Profit_Calculator**: The component that calculates revenue, costs, and profit estimates
- **Risk_Assessor**: The module that evaluates farming risks based on weather and seasonal patterns
- **RAG_Chatbot**: The evidence-based chatbot using Retrieval-Augmented Generation
- **Alert_System**: The notification system for weather warnings and farming alerts
- **Mandi_Price**: Market prices from agricultural produce markets
- **Kharif**: Monsoon season crops (June-October)
- **Rabi**: Winter season crops (November-April)
- **Summer**: Summer season crops (April-June)
- **Taluka**: Administrative subdivision within a district

## Requirements

### Requirement 1: Gujarat Crop Planning

**User Story:** As a Gujarat farmer, I want to receive hyperlocal crop recommendations based on my specific location and farming conditions, so that I can make informed decisions about what crops to plant.

#### Acceptance Criteria

1. WHEN a farmer provides district, taluka, season, irrigation type, land size, and budget level, THE Crop_Planner SHALL return the top 3 crop recommendations
2. WHEN crop recommendations are generated, THE Crop_Planner SHALL include sowing windows, expected yield, profit estimates, and risk scores for each recommendation
3. WHEN displaying recommendations, THE AgriNova_System SHALL provide explainable AI showing the key factors that influenced each recommendation
4. WHERE the farmer specifies Kharif season, THE Crop_Planner SHALL only recommend crops suitable for monsoon cultivation
5. WHERE the farmer specifies Rabi season, THE Crop_Planner SHALL only recommend crops suitable for winter cultivation
6. WHERE the farmer specifies Summer season, THE Crop_Planner SHALL only recommend crops suitable for summer cultivation

### Requirement 2: AI Model Integration

**User Story:** As a system user, I want accurate AI-powered predictions and recommendations, so that the farming advice is reliable and data-driven.

#### Acceptance Criteria

1. THE Yield_Predictor SHALL use machine learning models to predict crop yields based on historical data and current conditions
2. THE Crop_Planner SHALL use classification algorithms to rank and recommend suitable crops
3. THE AgriNova_System SHALL integrate price forecasting models to predict future mandi prices
4. THE Risk_Assessor SHALL calculate risk scores using weather patterns and seasonal data
5. WHEN making predictions, THE AgriNova_System SHALL use Gujarat-specific datasets from 2016-2023
6. THE AgriNova_System SHALL provide model explainability showing which factors most influenced each prediction

### Requirement 3: Profit and Cost Analysis

**User Story:** As a farmer, I want to understand the financial implications of different crop choices, so that I can maximize my profit while managing risks.

#### Acceptance Criteria

1. THE Profit_Calculator SHALL calculate revenue using the formula: yield × mandi_price
2. THE Profit_Calculator SHALL estimate total costs including seed, fertilizer, irrigation, and labor expenses
3. THE Profit_Calculator SHALL compute profit as revenue minus total costs
4. WHEN providing recommendations, THE AgriNova_System SHALL distinguish between "best profit" and "safest crop" options
5. THE Profit_Calculator SHALL use current and forecasted mandi prices for revenue calculations
6. THE AgriNova_System SHALL display cost breakdowns showing individual expense categories

### Requirement 4: Evidence-Based Agricultural Chatbot

**User Story:** As a farmer, I want to ask farming questions and receive evidence-based answers with proper citations, so that I can trust the agricultural guidance provided.

#### Acceptance Criteria

1. THE RAG_Chatbot SHALL answer farming questions using Retrieval-Augmented Generation from trusted agricultural PDFs
2. THE RAG_Chatbot SHALL support both Gujarati and Hinglish language inputs
3. WHEN providing answers, THE RAG_Chatbot SHALL include citations to the source PDF documents
4. THE RAG_Chatbot SHALL cover topics including pest solutions, irrigation schedules, and fertilizer dosages
5. THE RAG_Chatbot SHALL use ICAR crop guides and Gujarat Agricultural University PDFs as knowledge sources
6. WHEN unable to find relevant information, THE RAG_Chatbot SHALL clearly state the limitation rather than providing uncertain answers

### Requirement 5: Smart Alert System

**User Story:** As a farmer, I want to receive timely alerts about weather conditions and farming activities, so that I can take appropriate actions to protect my crops.

#### Acceptance Criteria

1. THE Alert_System SHALL send weather warnings for heavy rain and heatwave conditions
2. THE Alert_System SHALL provide sowing timing recommendations based on seasonal patterns
3. THE Alert_System SHALL send risk notifications when weather conditions pose threats to crops
4. WHEN weather conditions change significantly, THE Alert_System SHALL notify affected farmers within 24 hours
5. THE Alert_System SHALL use Gujarat-specific weather data for generating location-relevant alerts

### Requirement 6: Data Processing and Storage

**User Story:** As a system administrator, I want reliable data processing and storage capabilities, so that the system can handle Gujarat agricultural data effectively.

#### Acceptance Criteria

1. THE AgriNova_System SHALL process Gujarat crop and weather data from 2016-2023
2. THE AgriNova_System SHALL integrate India Mandi/Agmarknet prices filtered for Gujarat
3. THE AgriNova_System SHALL utilize rainfall data from 1901-2015 for climate risk assessment
4. THE AgriNova_System SHALL store and retrieve agricultural PDF documents for RAG functionality
5. THE AgriNova_System SHALL handle categorical data including District, Crop, Season, and Irrigation type
6. THE AgriNova_System SHALL process numerical data including Rainfall, Temperature, Humidity, Area, and Sowing month

### Requirement 7: API Interface

**User Story:** As a frontend developer, I want well-defined API endpoints, so that I can build a responsive user interface for farmers.

#### Acceptance Criteria

1. THE AgriNova_System SHALL provide a /predict-yield endpoint for yield predictions
2. THE AgriNova_System SHALL provide a /recommend-crops endpoint for crop recommendations
3. THE AgriNova_System SHALL provide a /profit-estimate endpoint for financial calculations
4. THE AgriNova_System SHALL provide a /chat endpoint for RAG-based chatbot responses
5. WHEN API requests are made, THE AgriNova_System SHALL return responses in JSON format
6. THE AgriNova_System SHALL validate input parameters and return appropriate error messages for invalid requests

### Requirement 8: User Interface and Experience

**User Story:** As a farmer, I want an intuitive and responsive interface, so that I can easily access farming recommendations and information.

#### Acceptance Criteria

1. THE AgriNova_System SHALL provide a clean, demo-ready interface suitable for hackathon presentation
2. THE AgriNova_System SHALL display crop recommendations with visual indicators for profit potential and risk levels
3. THE AgriNova_System SHALL show explainable AI results in an understandable format for farmers
4. THE AgriNova_System SHALL provide responsive design that works on both desktop and mobile devices
5. WHEN displaying financial information, THE AgriNova_System SHALL use clear formatting with currency symbols and units
6. THE AgriNova_System SHALL organize information in logical sections for easy navigation