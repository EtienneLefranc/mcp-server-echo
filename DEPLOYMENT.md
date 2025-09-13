# Alpic Deployment Guide

## 🚀 Deploying to Alpic

### Prerequisites
- Alpic account
- Docker installed locally (for testing)
- Alpic CLI installed

### 1. Local Testing

First, test the server locally:

```bash
# Start the server
uv run main.py

# Test health endpoint
curl http://localhost:3000/health

# Test MCP endpoint
curl -X POST http://localhost:3000/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc": "2.0", "id": 1, "method": "tools/list", "params": {}}'
```

### 2. Deploy to Alpic

```bash
# Login to Alpic
alpic login

# Deploy the service
alpic deploy

# Check deployment status
alpic status
```

### 3. Get Deployment URL

After deployment, Alpic will provide you with a URL like:
```
https://your-service-name.alpic.ai
```

### 4. Configure Mistral AI

Use the Alpic URL in Mistral AI's MCP connector:
- **Connector Server**: `https://your-service-name.alpic.ai`
- **Description**: MCP server with echo tool, greeting resource, and user prompt functionality
- **Authentication**: No Authentication (or configure as needed)

## 🔧 Configuration Files

### Dockerfile
- Uses Python 3.13 slim image
- Installs uv for dependency management
- Exposes port 3000
- Runs the MCP server

### alpic.yaml
- Service configuration for Alpic
- HTTP service on port 3000
- Health check endpoint
- Resource limits and scaling

## 🧪 Testing the Deployment

1. **Health Check**: `GET https://your-service-name.alpic.ai/health`
2. **MCP Tools**: Use Mistral AI to call the echo tool
3. **MCP Resources**: Access greeting resources via Mistral AI
4. **MCP Prompts**: Use greeting prompts through Mistral AI

## 📝 Available MCP Features

- **Echo Tool**: Echoes back any text input
- **Greeting Resource**: `greeting://{name}` - returns personalized greetings
- **Greet User Prompt**: Generates greeting prompts with different styles (friendly, formal, casual)
