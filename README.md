# AWS Generative AI FAQ Chatbot

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Bedrock](https://img.shields.io/badge/Amazon%20Bedrock-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

A serverless generative AI-powered FAQ chatbot built with AWS Bedrock and Lambda. Features intelligent question answering, natural language processing, and scalable architecture for enterprise applications.

## 🚀 Features

- **Generative AI Responses**: Leverages AWS Bedrock foundation models for intelligent, contextual answers
- **Serverless Architecture**: Built on AWS Lambda for automatic scaling and cost efficiency
- **Natural Language Processing**: Advanced NLP capabilities for understanding user queries
- **Enterprise Ready**: Scalable, secure, and production-ready solution
- **Cost Effective**: Pay-per-use pricing model with AWS serverless services
- **Easy Integration**: RESTful API for seamless integration with existing applications

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   API Gateway   │───▶│  Lambda Function │───▶│  Amazon Bedrock │
│   (REST API)    │    │   (Processing)   │    │ (Foundation LLM)│
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                        │                        │
         ▼                        ▼                        ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   CloudWatch    │    │   DynamoDB      │    │   S3 Bucket     │
│   (Monitoring)  │    │   (Context)     │    │  (Documents)    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 📋 Prerequisites

- AWS CLI configured with appropriate permissions
- Python 3.9 or later
- AWS CDK or SAM CLI (for deployment)
- Access to AWS Bedrock foundation models

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone https://github.com/sandeepkatakam21/aws-generative-ai-faq-chatbot.git
cd aws-generative-ai-faq-chatbot
```

### 2. Set Up Virtual Environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables
```bash
cp .env.example .env
# Edit .env with your AWS configuration
```

## 🚀 Deployment

### Using AWS SAM
```bash
# Build the application
sam build

# Deploy to AWS
sam deploy --guided
```

### Using AWS CDK
```bash
# Install dependencies
npm install

# Deploy the stack
cdk deploy
```

## 📚 Usage

### API Endpoints

#### POST /chat
Send a question to the chatbot

**Request:**
```json
{
  "question": "What are your business hours?",
  "context": "customer_service"
}
```

**Response:**
```json
{
  "answer": "Our business hours are Monday to Friday, 9 AM to 6 PM EST.",
  "confidence": 0.95,
  "sources": ["faq_document_1"]
}
```

### Python SDK Example
```python
import requests

api_endpoint = "https://your-api-id.execute-api.region.amazonaws.com/prod"

response = requests.post(
    f"{api_endpoint}/chat",
    json={"question": "How do I reset my password?"}
)

print(response.json())
```

## 🔧 Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|----------|
| `BEDROCK_MODEL_ID` | Foundation model identifier | `anthropic.claude-3-sonnet-20240229-v1:0` |
| `BEDROCK_REGION` | AWS region for Bedrock | `us-east-1` |
| `MAX_TOKENS` | Maximum tokens in response | `1000` |
| `TEMPERATURE` | Model creativity (0-1) | `0.7` |
| `DDB_TABLE_NAME` | DynamoDB table for context | `faq-context` |

### Foundation Models

Supported AWS Bedrock models:
- Anthropic Claude 3 (Recommended)
- Amazon Titan Text
- AI21 Labs Jurassic-2
- Cohere Command

## 🧪 Testing

### Unit Tests
```bash
python -m pytest tests/unit/
```

### Integration Tests
```bash
python -m pytest tests/integration/
```

### Load Testing
```bash
# Install artillery
npm install -g artillery

# Run load tests
artillery run tests/load/load-test.yml
```

## 📊 Monitoring

### CloudWatch Metrics
- Lambda function duration and errors
- API Gateway request count and latency
- Bedrock model invocation metrics

### Custom Dashboards
Import the CloudWatch dashboard from `monitoring/dashboard.json`

## 🔒 Security

- IAM roles with least privilege access
- API Gateway with API keys or Cognito authentication
- VPC endpoints for private communication
- Encryption at rest and in transit

## 💰 Cost Optimization

- Lambda provisioned concurrency for consistent performance
- DynamoDB on-demand billing
- S3 Intelligent Tiering for document storage
- CloudWatch log retention policies

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Sandeep Katakam** - *Initial work* - [sandeepkatakam21](https://github.com/sandeepkatakam21)

## 🙏 Acknowledgments

- AWS Bedrock team for foundation model access
- AWS Lambda team for serverless computing
- Contributors and the open-source community

## 📞 Support

For questions and support, please open an issue in the GitHub repository.

---

**Built with ❤️ using AWS Serverless Technologies**
