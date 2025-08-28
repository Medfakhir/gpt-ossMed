# GPT-OSS GalaxyCloud Deployment Guide

This guide explains how to deploy the GPT-OSS model to GalaxyCloud using Docker.

## Prerequisites

1. **Model Weights**: Download the model weights from Hugging Face:
   ```bash
   # For gpt-oss-120b
   hf download openai/gpt-oss-120b --include "original/*" --local-dir models/gpt-oss-120b/
   
   # For gpt-oss-20b  
   hf download openai/gpt-oss-20b --include "original/*" --local-dir models/gpt-oss-20b/
   ```

2. **Docker**: Ensure Docker is installed and running on your system.

## Building the Docker Image

```bash
# Build the Docker image
docker build -t gpt-oss:latest .

# Optional: Tag for specific version
docker tag gpt-oss:latest gpt-oss:v0.0.5
```

## Running Locally (Testing)

```bash
# Run with mounted model directory
docker run -d \
  --name gpt-oss-server \
  -p 8000:8000 \
  -v $(pwd)/models:/app/models \
  --gpus all \
  gpt-oss:latest

# Check logs
docker logs gpt-oss-server

# Test the API
curl http://localhost:8000/health
```

## GalaxyCloud Deployment

### Option 1: Using Docker Registry

1. **Push to Registry**:
   ```bash
   # Tag for your registry
   docker tag gpt-oss:latest your-registry.com/gpt-oss:latest
   
   # Push to registry
   docker push your-registry.com/gpt-oss:latest
   ```

2. **Deploy on GalaxyCloud**: Use the pushed image URL in your GalaxyCloud deployment configuration.

### Option 2: Direct Upload

1. **Save Docker Image**:
   ```bash
   docker save gpt-oss:latest | gzip > gpt-oss-docker.tar.gz
   ```

2. **Upload to GalaxyCloud**: Follow GalaxyCloud's documentation for uploading Docker images.

## Configuration Options

### Environment Variables

- `PYTORCH_CUDA_ALLOC_CONF`: Set to `expandable_segments:True` for memory optimization
- `PYTHONUNBUFFERED`: Set to `1` for real-time logging
- `EXA_API_KEY`: Required if using browser tool functionality

### Runtime Arguments

The container accepts these command-line arguments:

```bash
# Change inference backend
CMD ["python", "-m", "gpt_oss.responses_api.serve", "--inference-backend", "torch"]

# Change port
CMD ["python", "-m", "gpt_oss.responses_api.serve", "--port", "9000"]

# Specify model checkpoint
CMD ["python", "-m", "gpt_oss.responses_api.serve", "--checkpoint", "/app/models/gpt-oss-20b/original/"]
```

## Resource Requirements

### Minimum Requirements
- **gpt-oss-20b**: 16GB RAM, 1 GPU (optional)
- **gpt-oss-120b**: 80GB GPU memory (H100/MI300X recommended)

### Recommended GalaxyCloud Instance Types
- For gpt-oss-20b: GPU instances with 16GB+ memory
- For gpt-oss-120b: High-memory GPU instances (80GB+)

## API Endpoints

Once deployed, the following endpoints are available:

- `GET /health` - Health check
- `POST /v1/responses` - Main inference endpoint (Responses API compatible)
- `GET /docs` - API documentation (if enabled)

## Troubleshooting

### Common Issues

1. **Out of Memory**: Ensure `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True` is set
2. **Model Loading**: Verify model weights are properly mounted/copied
3. **Port Conflicts**: Check if port 8000 is available or change the port

### Logs

```bash
# View container logs
docker logs -f gpt-oss-server

# Enter container for debugging
docker exec -it gpt-oss-server bash
```

## Security Considerations

- The Python tool runs in a Docker container but has broad permissions
- Consider implementing additional security restrictions for production
- Ensure proper network security and access controls on GalaxyCloud

## Performance Optimization

- Use GPU-enabled instances for better performance
- Consider using the Triton backend for optimized inference
- Monitor memory usage and adjust instance size accordingly
