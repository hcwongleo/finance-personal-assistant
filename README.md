# Deploy Financial Analysis Agent on Amazon Bedrock AgentCore

This project demonstrates how to build and deploy a sophisticated financial analysis agent using [Amazon Bedrock](https://aws.amazon.com/bedrock), [Strands Agents](https://strandsagents.com/latest/), and [Amazon Bedrock AgentCore Runtime](https://aws.amazon.com/bedrock/agentcore/) for production-ready deployment.

![architecture](./images/All_Solution-financial_analysis_agent.drawio.png)

## Overview

We're building a **Financial Analysis Agent** that provides comprehensive stock market analysis, company information, and investment insights. The agent is designed to handle financial queries in multiple languages (with Chinese language support demonstrated) and provides professional-grade financial analysis while maintaining appropriate disclaimers and risk warnings.

## Agent Capabilities

The Financial Analysis Agent includes four specialized tools for comprehensive market analysis:

| Tool | Description | Example Use Case |
|------|-------------|------------------|
| **Get Company Info** | Fetches comprehensive company information and financial metrics using Yahoo Finance | "Get detailed information about AAPL financials and business metrics" |
| **Get Stock Prices** | Retrieves current and historical stock price data with technical indicators | "What's NVDA current stock price and recent performance?" |
| **Get Stock News** | Aggregates stock news from multiple sources (Yahoo Finance, MarketWatch, CNBC, Seeking Alpha) | "Show me the latest news about TSLA stock" |

## Key Features

- **Multi-language Support**: Responds in Chinese with professional financial terminology
- **Real-time Data**: Fetches live stock prices, company metrics, and market news
- **Compliance-focused**: Includes appropriate risk disclaimers and investment warnings
- **Production-ready**: Deployed on Amazon Bedrock AgentCore Runtime with authentication
- **Streaming Responses**: Real-time response streaming for better user experience

## Architecture

The solution consists of:

1. **Financial Analysis Agent**: Built with Strands framework, powered by Amazon Nova Pro model
2. **Custom Tools**: Four specialized tools for stock analysis and market data
3. **AgentCore Runtime**: Production deployment on AWS with auto-scaling and monitoring
4. **Authentication**: Amazon Cognito integration for secure API access
5. **Container Deployment**: Automated Docker containerization and ECR deployment

## Getting Started

### Prerequisites

- AWS account with appropriate permissions
- Python 3.8+ installed
- AWS CLI configured
- Enable [Model access](https://docs.aws.amazon.com/bedrock/latest/userguide/model-access-modify.html) for Amazon Nova Pro on Amazon Bedrock
- Jupyter Notebook or compatible IDE

### Quick Start

1. **Clone and Setup**
   ```bash
   git clone <repository-url>
   cd finance-personal-assistant
   pip install -r requirements.txt
   ```

2. **Run the Notebook**
   Open `deploy_agents_on_amazon_bedrock_agentcore.ipynb` and execute all cells to:
   - Install dependencies
   - Create financial analysis tools
   - Configure AgentCore Runtime
   - Deploy to AWS
   - Test the deployed agent

3. **Local Testing** (Optional)
   ```bash
   python main.py
   # In another terminal:
   curl -X POST http://localhost:8080/invocations \
      -H "Content-Type: application/json" \
      -d '{"prompt": "What is Amazon stock price?"}'
   ```

## Sample Queries

### Supported Financial Queries
The agent responds to financial analysis questions:

- **Company Information**: "獲取AAPL的詳細財務資訊和業務指標"
- **Stock Prices**: "NVDA目前的股價和近期表現如何？"
- **Market News**: "顯示TSLA股票的最新消息"

### Questions the Agent Will Refuse
Based on the system prompt, the agent will politely decline these types of queries:

- **Account Operations**: "如何開通ABC Finance帳戶?" → *"抱歉，我無法處理開戶操作問題，請聯繫官方客服。"*
- **Price Predictions**: "明天蘋果股價會漲嗎?" → *"市場走勢受多重因素影響，建議關注財報及宏觀經濟動態。"*
- **Non-financial Topics**: "今天天氣如何?" → *Agent will politely redirect to financial topics*

## Deployment Process

The notebook automates the entire deployment process:

1. **Tool Creation**: Generates Python files for each financial analysis tool
2. **Agent Configuration**: Sets up the Strands agent with Chinese language prompts
3. **Cognito Setup**: Creates user pool and authentication tokens
4. **Container Build**: Uses AWS CodeBuild to create ARM64 containers
5. **AgentCore Deployment**: Deploys to production runtime with monitoring
6. **Testing**: Validates deployment with sample queries

## Clean-up

The notebook includes optional cleanup steps (commented out by default):

```python
# Uncomment these lines in the notebook to clean up resources:
# - Delete AgentCore Runtime
# - Remove ECR repository  
# - Delete Cognito user pool
# - Remove configuration files
```
