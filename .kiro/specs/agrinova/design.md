# Design Document

## Overview

AgriNova is a hyperlocal AI farming advisor designed specifically for Gujarat farmers. The system leverages machine learning models, weather data, and agricultural knowledge to provide crop recommendations, yield predictions, profit calculations, and risk assessments. The architecture follows a microservices approach with a FastAPI backend, React frontend, and multiple specialized AI components.

The system's core differentiator is its hyperlocal focus on Gujarat's agricultural patterns, combining multiple data sources (crop data 2016-2023, weather patterns, mandi prices, agricultural PDFs) to provide explainable AI recommendations that help farmers make informed decisions about crop selection, timing, and resource allocation.

## Architecture

The system follows a layered architecture with clear separation of concerns:

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React UI]
        Mobile[Mobile Interface]
    end
    
    subgraph "API Gateway"
        FastAPI[FastAPI Server]
    end
    
    subgraph "Core Services"
        CropPlanner[Crop Planning Service]
        YieldPredictor[Yield Prediction Service]
        ProfitCalculator[Profit Calculator Service]
        RiskAssessor[Risk Assessment Service]
        ChatBot[RAG Chatbot Service]
        AlertSystem[Alert System Service]
    end
    
    subgraph "ML Models"
        YieldModel[XGBoost/RF Yield Model]
        CropModel[Crop Recommendation Model]
        PriceModel[Prophet/ARIMA Price Model]
        RiskModel[Weather Risk Model]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL)]
        VectorDB[(ChromaDB/FAISS)]
        FileStorage[PDF Storage]
    end
    
    subgraph "External APIs"
        WeatherAPI[Weather API]
        MandiAPI[Mandi Price API]
    end
    
    UI --> FastAPI
    Mobile --> FastAPI
    FastAPI --> CropPlanner
    FastAPI --> YieldPredictor
    FastAPI --> ProfitCalculator
    FastAPI --> RiskAssessor
    FastAPI --> ChatBot
    FastAPI --> AlertSystem
    
    CropPlanner --> YieldModel
    CropPlanner --> CropModel
    YieldPredictor --> YieldModel
    ProfitCalculator --> PriceModel
    RiskAssessor --> RiskModel
    ChatBot --> VectorDB
    
    CropPlanner --> PostgreSQL
    YieldPredictor --> PostgreSQL
    ProfitCalculator --> PostgreSQL
    RiskAssessor --> PostgreSQL
    ChatBot --> FileStorage
    AlertSystem --> WeatherAPI
    ProfitCalculator --> MandiAPI
```

## Components and Interfaces

### 1. Crop Planning Service

**Purpose**: Generates top 3 crop recommendations based on farmer inputs

**Key Methods**:
- `recommend_crops(district, taluka, season, irrigation_type, land_size, budget_level) -> CropRecommendation[]`
- `explain_recommendation(crop_id, factors) -> ExplanationResult`
- `get_sowing_windows(crop, district, season) -> SowingWindow`

**Dependencies**: Yield Prediction Service, Risk Assessment Service, Profit Calculator Service

### 2. Yield Prediction Service

**Purpose**: Predicts crop yields using machine learning models

**Key Methods**:
- `predict_yield(crop, district, weather_data, soil_data, farming_practices) -> YieldPrediction`
- `get_model_explanation(prediction_id) -> ModelExplanation`
- `batch_predict_yields(crop_list, conditions) -> YieldPrediction[]`

**ML Models**: 
- Primary: XGBoost Regressor (based on research showing 95.7% accuracy)
- Fallback: Random Forest Regressor (95.9% accuracy)
- Features: District, Crop, Season, Rainfall, Temperature, Humidity, Area, Sowing month

### 3. Profit Calculator Service

**Purpose**: Calculates revenue, costs, and profit estimates

**Key Methods**:
- `calculate_profit(crop, yield_prediction, current_prices, cost_factors) -> ProfitAnalysis`
- `estimate_costs(crop, land_size, farming_practices) -> CostBreakdown`
- `forecast_revenue(crop, yield, price_forecast) -> RevenueProjection`

**Cost Components**:
- Seed costs
- Fertilizer expenses
- Irrigation costs
- Labor charges
- Equipment rental

### 4. Risk Assessment Service

**Purpose**: Evaluates farming risks based on weather and seasonal patterns

**Key Methods**:
- `assess_crop_risk(crop, district, season, weather_forecast) -> RiskScore`
- `get_risk_factors(risk_assessment_id) -> RiskFactor[]`
- `compare_risk_profiles(crop_list, conditions) -> RiskComparison`

**Risk Factors**:
- Weather volatility
- Seasonal patterns
- Historical crop performance
- Market price volatility

### 5. RAG Chatbot Service

**Purpose**: Provides evidence-based agricultural guidance using retrieval-augmented generation

**Key Methods**:
- `chat(query, language, context) -> ChatResponse`
- `search_knowledge_base(query, filters) -> Document[]`
- `get_citations(response_id) -> Citation[]`

**Knowledge Sources**:
- ICAR crop guides
- Gujarat Agricultural University PDFs
- Best practices documents
- Pest management guides

**Vector Database**: ChromaDB for document embeddings and similarity search

### 6. Alert System Service

**Purpose**: Sends timely notifications about weather and farming activities

**Key Methods**:
- `send_weather_alert(farmer_id, alert_type, severity) -> AlertResult`
- `schedule_sowing_reminder(farmer_id, crop, optimal_date) -> ScheduleResult`
- `check_risk_conditions(district, crops) -> Alert[]`

## Data Models

### Core Entities

```python
class Farmer:
    farmer_id: str
    name: str
    district: str
    taluka: str
    phone: str
    preferred_language: str
    land_holdings: List[LandHolding]

class LandHolding:
    land_id: str
    farmer_id: str
    area_hectares: float
    soil_type: str
    irrigation_type: str
    current_crop: Optional[str]

class CropRecommendation:
    recommendation_id: str
    farmer_id: str
    crop_name: str
    confidence_score: float
    expected_yield: float
    profit_estimate: float
    risk_score: float
    sowing_window: DateRange
    explanation: str

class YieldPrediction:
    prediction_id: str
    crop: str
    district: str
    season: str
    predicted_yield: float
    confidence_interval: Tuple[float, float]
    model_used: str
    feature_importance: Dict[str, float]

class ProfitAnalysis:
    analysis_id: str
    crop: str
    revenue: float
    total_costs: float
    net_profit: float
    profit_margin: float
    cost_breakdown: CostBreakdown
    price_assumptions: PriceAssumptions

class RiskAssessment:
    assessment_id: str
    crop: str
    district: str
    overall_risk_score: float
    weather_risk: float
    market_risk: float
    seasonal_risk: float
    risk_factors: List[str]
    mitigation_suggestions: List[str]
```

### ML Model Features

```python
class ModelFeatures:
    # Categorical Features
    district: str
    crop: str
    season: str  # Kharif, Rabi, Summer
    irrigation_type: str  # Rainfed, Irrigated, Drip
    
    # Numerical Features
    rainfall_mm: float
    temperature_avg: float
    humidity_percent: float
    area_hectares: float
    sowing_month: int
    
    # Engineered Features
    rainfall_anomaly: float  # Deviation from historical average
    heat_stress_days: int    # Days above critical temperature
    risk_index: float        # Composite risk score
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis of acceptance criteria, the following properties ensure system correctness:

### Property 1: Crop Recommendation Completeness
*For any* valid farmer input (district, taluka, season, irrigation type, land size, budget level), the Crop_Planner should return exactly 3 crop recommendations, each containing sowing windows, expected yield, profit estimates, and risk scores.
**Validates: Requirements 1.1, 1.2**

### Property 2: Explainable AI Consistency
*For any* crop recommendation or yield prediction, the system should provide explainability data showing the key factors that influenced the result.
**Validates: Requirements 1.3, 2.6**

### Property 3: Seasonal Crop Constraints
*For any* crop recommendation request, all returned crops should be appropriate for the specified season (Kharif crops for monsoon, Rabi crops for winter, Summer crops for summer season).
**Validates: Requirements 1.4, 1.5, 1.6**

### Property 4: Profit Calculation Accuracy
*For any* profit calculation, the system should compute revenue as yield × mandi_price, include all cost components (seed, fertilizer, irrigation, labor), and calculate profit as revenue minus total costs.
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 5: Recommendation Categorization
*For any* set of crop recommendations, the system should distinguish between "best profit" and "safest crop" options with appropriate categorization.
**Validates: Requirements 3.4**

### Property 6: Cost Breakdown Completeness
*For any* cost estimate, the breakdown should include all required expense categories (seed, fertilizer, irrigation, labor) with individual amounts.
**Validates: Requirements 3.6**

### Property 7: Multilingual Chatbot Support
*For any* chatbot query in Gujarati or Hinglish, the RAG_Chatbot should process the input and provide appropriate responses.
**Validates: Requirements 4.2**

### Property 8: Citation Inclusion
*For any* chatbot response, the system should include citations to the source PDF documents used to generate the answer.
**Validates: Requirements 4.3**

### Property 9: Weather Alert Generation
*For any* weather conditions that meet alert thresholds (heavy rain, heatwave, crop risk), the Alert_System should generate appropriate notifications.
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 10: API Response Format Consistency
*For any* API request to the system endpoints (/predict-yield, /recommend-crops, /profit-estimate, /chat), the response should be in valid JSON format.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 11: Input Validation
*For any* invalid API request parameters, the system should return appropriate error messages and reject the request.
**Validates: Requirements 7.6**

### Property 12: UI Display Formatting
*For any* displayed information (crop recommendations, financial data, explanations), the system should include proper visual indicators, currency formatting, and structured presentation.
**Validates: Requirements 8.2, 8.3, 8.5**

<function_calls>
<invoke name="prework">
<parameter name="featureName">agrinova

## Error Handling

### API Error Responses

The system implements comprehensive error handling with standardized error response format:

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error message",
    "details": "Additional context or debugging information",
    "timestamp": "2024-01-15T10:30:00Z"
  }
}
```

### Error Categories

1. **Input Validation Errors (400)**
   - Invalid district/taluka combinations
   - Unsupported crop-season combinations
   - Missing required parameters
   - Invalid data types or ranges

2. **Model Prediction Errors (422)**
   - Insufficient data for prediction
   - Model confidence below threshold
   - Feature engineering failures

3. **External Service Errors (503)**
   - Weather API unavailable
   - Mandi price service timeout
   - Database connection failures

4. **Resource Not Found (404)**
   - Unknown crop varieties
   - Missing district data
   - Unavailable PDF documents

5. **Rate Limiting (429)**
   - API request limits exceeded
   - Model inference quota reached

### Fallback Strategies

- **Model Fallbacks**: If XGBoost fails, fallback to Random Forest
- **Data Fallbacks**: Use historical averages when real-time data unavailable
- **Service Fallbacks**: Cache recent responses for critical services
- **Graceful Degradation**: Provide basic recommendations when ML models fail

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit tests for specific scenarios with property-based tests for comprehensive coverage:

**Unit Tests Focus**:
- Specific examples of crop recommendations for known inputs
- Edge cases like extreme weather conditions
- Error conditions and invalid inputs
- Integration points between services
- API endpoint functionality

**Property-Based Tests Focus**:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Mathematical relationships (profit calculations, risk scores)
- Data consistency across services
- System behavior under various conditions

### Property-Based Testing Configuration

**Framework**: Hypothesis (Python) for property-based testing
**Configuration**: Minimum 100 iterations per property test
**Test Tagging**: Each property test references its design document property

Example test structure:
```python
@given(farmer_profile=farmer_profiles(), season=seasons())
def test_seasonal_crop_constraints(farmer_profile, season):
    """
    Feature: agrinova, Property 3: Seasonal Crop Constraints
    For any crop recommendation request, all returned crops should be 
    appropriate for the specified season.
    """
    recommendations = crop_planner.recommend_crops(farmer_profile, season)
    for rec in recommendations:
        assert is_appropriate_for_season(rec.crop, season)
```

### Test Data Strategy

**Synthetic Data Generation**:
- Generate realistic farmer profiles with valid district/taluka combinations
- Create weather scenarios covering normal and extreme conditions
- Simulate price variations within historical ranges

**Historical Data Validation**:
- Use 2016-2023 Gujarat crop data for model validation
- Cross-validate predictions against known outcomes
- Test edge cases from historical extreme weather events

### Integration Testing

**API Integration Tests**:
- End-to-end workflow testing
- External service integration (weather, mandi prices)
- Database transaction consistency

**ML Model Testing**:
- Model performance validation
- Feature importance consistency
- Prediction confidence thresholds

**RAG System Testing**:
- Document retrieval accuracy
- Citation correctness
- Multi-language query handling

### Performance Testing

**Load Testing**:
- API endpoint response times under load
- Concurrent user scenarios
- Database query optimization

**ML Model Performance**:
- Prediction latency requirements
- Memory usage optimization
- Batch processing efficiency

The comprehensive testing approach ensures both functional correctness through property-based testing and practical reliability through targeted unit tests, providing confidence in the system's behavior across all usage scenarios.