# Code Index Database

A Docker Compose setup for running a vector database and embedding server for code indexing and semantic search.

A quick and easy setup of code indexing while being gpu agnostic. 

tested on Radeon 780m run pretty fast. so should work with any hardware.
## Services

This setup includes two main services:

### 1. Qdrant Vector Database
- **Container**: `qdrant-server`
- **Image**: `qdrant/qdrant:latest`
- **Ports**:
  - `6333` (HTTP API)
  - `6334` (gRPC API)
- **Data Storage**: `./db` directory

### 2. Llama.cpp vulkan Embedding Server
- **Container**: `llama-cpp`
- **Image**: `ghcr.io/ggml-org/llama.cpp:server-vulkan`
- **Port**: `11434` (mapped to container port 8080)
- **Model Storage**: `./models` directory
- **GPU Support**: Uses `/dev/dri` and `/dev/kfd` devices for Vulkan acceleration

## Setup

### 1. Download Required Model
Before starting the services, you need to download the embedding model:

```bash
# Create models directory if it doesn't exist
mkdir -p models

# download the embedding gemma model
https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF
```

**Note**: The docker-compose.yml expects a model named `embeddinggemma-300M-Q8_0.gguf`. You can use a any text-embedding model you like.

### 2. Start Services
```bash
# Start all services in detached mode
docker-compose up -d

# Check service status
docker-compose ps

# View logs
docker-compose logs -f
```

### 3. Verify Services
- **Qdrant Dashboard**: Visit `http://localhost:6333/dashboard` (if available)
- **Embedding Server**: Check `http://localhost:11434/v1/models`

## Usage with AI Agents

### Kilo Code / Claude Code
When configuring AI agents to use these services:

**Embedding Configuration:**
- **Provider**: OpenAI Compatible
- **Base URL**: `http://localhost:11434/v1`
- **Model**: `embeddinggemma:latest`
- **API Key**: Not required (can use `sk-no-key-required`)

**Vector Database Configuration:**
- **Provider**: Qdrant
- **URL**: `http://localhost:6333`
- **API Key**: Not required (local setup)

### Example Agent Configuration
```json
{
  "embedder": {
    "provider": "openai_compatible",
    "base_url": "http://localhost:11434/v1",
    "model": "embeddinggemma:latest",
    "api_key": "sk-no-key-required"
  },
  "vector_db": {
    "provider": "qdrant",
    "url": "http://localhost:6333"
  }
}
```

## API Endpoints

### Embedding Server (Port 11434)
- `GET /v1/models` - List available models
- `POST /v1/embeddings` - Generate embeddings

Example:
```bash
curl -X POST http://localhost:11434/v1/embeddings \
  -H "Content-Type: application/json" \
  -d '{
    "input": "Your text to embed",
    "model": "embeddinggemma:latest"
  }'
```

### Qdrant Database (Port 6333)
- `GET /` - Root endpoint
- `GET /health` - Health check
- `GET /collections` - List collections
- `POST /collections/{collection_name}/points` - Add vectors
- `GET /collections/{collection_name}/search` - Search vectors

## Directories

- `./db` - Qdrant data storage (persistent)
- `./models` - Model files directory (place your GGUF models here)

## Stopping Services
```bash
# Stop and remove containers
docker-compose down

# Stop but keep volumes
docker-compose stop
```

## Troubleshooting

1. **Model Not Found**: Ensure the model file exists in `./models/` with the correct name
2. **Port Conflicts**: Check if ports 6333 or 11434 are already in use
3. **GPU Issues**: If using GPU, ensure `/dev/dri` and `/dev/kfd` are accessible
4. **Permission Issues**: Make sure the `./db` and `./models` directories have proper permissions
5. **Llama.cpp Embedding Server Crashes (Known Bug)**:
   - **Issue**: As of November 26, 2025, there is a known bug in llama.cpp that can cause the embedding server to crash
   - **Workaround**: Adjust the `-ub` (user buffer) parameter in the docker-compose.yml file. but you may need to change this value for stability:
   - **Tuning**: Start with `-ub 2048` and increase or decrease as needed. Larger values provide more stability but use more memory, while smaller values use less memory but may be more prone to crashes

## Notes

- The embedding server is configured for Vulkan GPU acceleration
- Data is persisted in the local `./db` directory
- Models are loaded from the local `./models` directory