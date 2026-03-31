# AuditVengers Hackathon

An AI-powered audit automation system that processes audit requests through SQS messaging and generates comprehensive audit reports using AWS Bedrock and the Strands AI framework.

## Overview

This project implements an intelligent audit system that:
- Monitors SQS queues for audit requests
- Processes uploaded files from S3 buckets
- Uses AI agents to perform audits based on Standard Operating Procedures (SOPs)
- Generates detailed audit reports and uploads them back to S3
- Integrates with corrective action systems (PQ and PRM)

## Architecture

The system consists of several key components:

### Core Components
- **SQS Poller**: Monitors SQS queues for incoming audit requests
- **Audit Agent Runner**: Orchestrates the AI-powered audit process
- **Strands Framework**: Provides AI agent capabilities with multiple model integrations

### AI Models Support
- AWS Bedrock (Claude, Titan, etc.)
- OpenAI GPT models
- Anthropic Claude
- Mistral AI
- Local models via Ollama
- SageMaker endpoints

### Tools & Integrations
- S3 file operations (upload/download)
- SOP (Standard Operating Procedure) management
- Report generation and management
- Corrective action integration (PQ/PRM systems)

## Project Structure

```
src/AuditVengersHackathon/
├── src/
│   ├── audit_vengers_hackathon/     # Main application code
│   │   ├── sqs_poller.py           # SQS message polling
│   │   ├── audit_agent_runner.py   # AI agent orchestration
│   │   └── strand_app_runner.py    # Application runner
│   └── strands/                     # AI framework
│       ├── agent/                   # Agent implementations
│       ├── models/                  # Model integrations
│       ├── tools/                   # Tool implementations
│       ├── session/                 # Session management
│       └── telemetry/              # Monitoring & metrics
├── test/                           # Test files
├── doc/                           # Documentation
├── Config                         # Brazil build configuration
├── setup.py                       # Package setup
├── setup.cfg                      # Package configuration
└── pyproject.toml                 # Modern Python packaging
```

## Features

### AI-Powered Auditing
- Intelligent audit processing using large language models
- Context-aware analysis based on SOPs
- Multi-model support for different audit scenarios
- Structured output generation

### AWS Integration
- SQS-based event-driven architecture
- S3 integration for file processing
- AWS Bedrock for AI model access
- CloudWatch integration for monitoring

### Extensible Framework
- Plugin-based tool system
- Multiple session management options
- Configurable guardrails and content filtering
- Comprehensive telemetry and tracing

## Getting Started

### Prerequisites
- Python 3.7+
- AWS credentials configured
- Access to AWS Bedrock (if using Bedrock models)
- Brazil build system (for Amazon internal development)

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd hackit
```

2. Build the package:
```bash
brazil-build
```

3. Run tests:
```bash
brazil-build test
```

### Configuration

Before running the application, you need to configure:

1. **AWS Credentials**: Ensure your AWS credentials are properly configured
2. **Model Configuration**: Update the model ID in `audit_agent_runner.py`
3. **SQS Queue URL**: Update the queue URL in `sqs_poller.py`
4. **S3 Bucket Configuration**: Configure your S3 buckets for file processing

### Running the Application

Start the SQS poller to begin processing audit requests:

```python
from audit_vengers_hackathon.sqs_poller import poll_sqs_messages
poll_sqs_messages()
```

## Usage

### Processing Audit Requests

The system automatically processes files uploaded to configured S3 buckets:

1. **SOP Files**: Files containing "sop" in the key are loaded as Standard Operating Procedures
2. **Input Files**: Files containing "input" in the key are processed as audit data
3. **Reports**: Generated audit reports are uploaded back to S3

### Audit Workflow

1. File uploaded to S3 triggers SQS message
2. SQS poller receives and processes the message
3. Audit agent analyzes the input against relevant SOPs
4. AI model generates audit findings and recommendations
5. Report is generated and uploaded to S3
6. Corrective actions are logged to PQ/PRM systems

## Development

### Building and Testing

```bash
# Build the package
brazil-build

# Run tests with coverage
brazil-build test

# Run type checking
brazil-build mypy

# Format code
brazil-build format

# Generate documentation
brazil-build doc
```

### Adding New Tools

To add new tools to the AI agent:

1. Create a new tool in `src/strands/tools/`
2. Register the tool in the agent configuration
3. Update the agent's tool list in `audit_agent_runner.py`

### Model Configuration

The system supports multiple AI models. Configure your preferred model in `audit_agent_runner.py`:

```python
# AWS Bedrock
model = BedrockModel(
    model_id="anthropic.claude-3-sonnet-20240229-v1:0",
    region_name="us-east-1"
)

# OpenAI
model = OpenAIModel(
    model_id="gpt-4",
    api_key="your-api-key"
)
```


## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## Support

For questions or issues:
- Contact the AuditVengers team

## Acknowledgments

Built using the Strands AI framework and AWS services for scalable, intelligent audit automation.
