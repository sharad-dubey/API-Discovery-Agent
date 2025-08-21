# API Discovery Agent

A comprehensive API Discovery Agent that acts as a Security Researcher to discover, catalog, and analyze API endpoints of the VAmPI (Vulnerable API) application.

## 🎯 Project Overview

This project implements an AI-powered API Discovery Agent that:
- **Discovers** all API endpoints of a target application
- **Catalogs** endpoint metadata (methods, parameters, authentication)
- **Analyzes** security risks using Google's Gemini LLM
- **Generates** comprehensive reports and JSON catalogs

## 🏗️ Architecture

### Core Components
- **APIDiscoveryAgent**: Main discovery engine with multiple scanning techniques
- **CrewAI Integration**: Multi-agent framework for collaborative discovery
- **Gemini LLM**: AI-powered risk assessment and pattern recognition
- **Risk Analyzer**: Security vulnerability assessment module

### Discovery Techniques
1. **Path-based Discovery**: Scans common API paths
2. **Endpoint Enumeration**: Tests VAmPI-specific endpoints
3. **Method Discovery**: Enumerates HTTP methods for each endpoint
4. **Parameter Extraction**: Identifies path, query, and body parameters
5. **Authentication Analysis**: Detects JWT and other auth mechanisms
6. **AI Risk Assessment**: Uses Gemini to classify security risks

## 📋 Requirements

### Target Application
- **VAmPI** (Vulnerable API for security testing)
- Run locally: `docker run -p 5000:5000 erev0s/vampi`

## 🚀 Setup Instructions

### 1. Clone and Setup Environment
```bash
cd c:\Work\API-Agent
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### 2. Configure Environment
```bash
copy .env.example .env
# Edit .env and add your Gemini API key:
# GEMINI_API_KEY=your_api_key_here
```

### 3. Start VAmPI Target Application
```bash
docker run -p 5000:5000 erev0s/vampi
# Verify: curl http://localhost:5000
```

### 4. Run Discovery Agent
```bash
# Direct mode (recommended)
python main.py --mode direct --target http://localhost:5000

# CrewAI mode (multi-agent) // Not yet implemented
python main.py --mode crew --target http://localhost:5000 --verbose
```

## 📊 Output Files

### API Catalog (`output/api_catalog_YYYYMMDD_HHMMSS.json`)
Complete JSON catalog following the specified schema with:
- Discovery summary and metadata
- Detailed endpoint information
- Authentication mechanisms
- API structure analysis

### Discovery Report (`output/discovery_report_YYYYMMDD_HHMMSS.md`)
Human-readable report containing:
- Risk assessment summary
- Endpoint descriptions
- Security implications
- Recommendations

## 🔍 Usage Examples

### Basic Discovery
```bash
python main.py
```

### Custom Target
```bash
python main.py --target http://api.example.com:8080
```

### Verbose Mode with CrewAI
```bash
python main.py --mode crew --verbose --output-dir ./custom_output
```

## 🛡️ Security Risk Assessment

The agent classifies endpoints into three risk levels:

### High Risk
- User deletion, password changes
- Authentication endpoints
- Sensitive data exposure
- **Risk Factors**: account_takeover, brute_force_login, data_exposure

### Medium Risk  
- User registration, profile updates
- Data modification operations
- **Risk Factors**: weak_password_policy, data_tampering

### Low Risk
- Public data access (books listing)
- Read-only operations
- **Risk Factors**: None or minimal

## 🤖 AI-Powered Features

### Gemini LLM Integration
- **Risk Classification**: Intelligent risk level assessment
- **Pattern Recognition**: API structure and versioning analysis
- **Security Analysis**: Vulnerability identification
- **Description Generation**: Human-readable endpoint descriptions

### Fallback Mechanism
If Gemini API is unavailable, the agent uses rule-based assessment to ensure reliable operation.

## 📁 Project Structure

```
API-Agent/
├── main.py                 # Main entry point
├── requirements.txt        # Python dependencies
├── .env.example           # Environment template
├── config/
│   └── settings.py        # Configuration management
├── src/
│   ├── api_discovery_agent.py  # Core discovery engine
│   └── crew_agent.py          # CrewAI integration
├── output/                # Generated reports and catalogs
└── docs/                 # Documentation
```

## 🎯 Evaluation Criteria

- **40% Endpoint Discovery**: Must find ≥90% (9/10) endpoints
- **30% Metadata Extraction**: Methods, parameters, authentication
- **20% Risk Assessment**: Accurate security risk classification
- **10% Documentation**: Clear setup and usage instructions

## 🔧 Configuration Options

### Environment Variables
- `GEMINI_API_KEY`: Google Gemini API key
- `GEMINI_MODEL`: Gemini model to use (default: gemini-1.5-flash)
- `TARGET_BASE_URL`: Target application URL
- `DISCOVERY_TIMEOUT`: Request timeout (default: 30s)
- `MAX_RETRIES`: Maximum retry attempts (default: 3)
- `OUTPUT_DIR`: Output directory (default: ./output)

### Command Line Options
- `--mode`: Discovery mode (direct/crew)
- `--target`: Target application URL
- `--output-dir`: Custom output directory
- `--verbose`: Enable debug logging

## 🚨 Troubleshooting

### VAmPI Not Accessible
```bash
# Check if VAmPI is running
curl http://localhost:5000
# Restart VAmPI container
docker restart <container_id>
```

### No Endpoints Discovered
- Verify VAmPI is running and accessible
- Check firewall and network connectivity
- Review logs for error messages

### Gemini API Issues
- Verify API key is correctly set in .env
- Check API quotas and billing
- Agent will fallback to rule-based assessment

## 📈 Performance Metrics

The agent tracks and reports:
- **Discovery Accuracy**: Percentage of expected endpoints found
- **Response Times**: Average endpoint response times
- **Success Rates**: HTTP response success ratios
- **Coverage Analysis**: Endpoint method and parameter coverage

## 🤝 Contributing

This project follows security research best practices and ethical guidelines. Only use against applications you own or have explicit permission to test.

## 📄 License

Educational and research use only. Not for production security testing without proper authorization.

---

**Built for Assignment 2A: API Discovery Agent**
*Security Research & Vulnerability Assessment*
