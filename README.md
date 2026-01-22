# LangChain AI Chatbot with Vector Database

A FastAPI-based AI chatbot application that integrates LangChain, OpenAI, and ChromaDB for document processing and intelligent conversations. The application supports PDF document uploads, vector-based search, and multi-platform messaging through MCP (Model Context Protocol) integration.

## ⚡ Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/VRUSHIL1/shop-chatbot.git
cd langchain-chatbot

# 2. Install dependencies
uv sync  # or pip install -r requirements.txt

# 3. Set up environment
cp .env.example .env
# Edit .env with your API keys and database credentials

# 4. Set up MySQL database
mysql -u root -p -e "CREATE DATABASE langchain_db;"

# 5. Run the application
cd src && python main.py

# 6. Open browser
# Visit http://localhost:8888
```

**That's it!** 🎉 Upload a PDF and start chatting with your documents.

---

## 🚀 Features

- **Document Processing**: Upload and query PDF documents using vector embeddings
- **Vector Database**: Persistent ChromaDB storage with automatic loading
- **AI Chat**: OpenAI-powered conversations with document context
- **Multi-Platform**: Telegram and WhatsApp integration via MCP
- **Memory System**: User conversation memory with Mem0AI
- **Web Interface**: FastAPI with Jinja2 templates
- **Database**: MySQL/SQLAlchemy for data persistence

## 🛠️ Installation

### Prerequisites
- Python 3.12+
- MySQL database
- OpenAI API key
- UV package manager (recommended)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd langchain
   ```

2. **Install dependencies**
   ```bash
   # Using UV (recommended)
   uv sync
   
   # Or using pip
   pip install -r requirements.txt
   ```

3. **Environment Configuration**
   Create a `.env` file in the root directory:
   ```env
   OPENAI_API_KEY=your_openai_api_key
   DB_USER=root
   DB_PASSWORD=your_mysql_password
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_NAME=your_database_name
   MEM0_KEY=your_mem0_api_key
   ```

4. **Database Setup**
   ```bash
   # Create database and run migrations
   mysql -u root -p
   CREATE DATABASE your_database_name;
   
   # Run migration scripts if needed
   mysql -u root -p your_database_name < migrate_bigint.sql
   mysql -u root -p your_database_name < update_database.sql
   ```

## 🏃‍♂️ Running the Application

### Development Mode
```bash
# Navigate to src directory
cd src

# Run with auto-reload
python main.py

# Or using uvicorn directly
uvicorn main:app --host 0.0.0.0 --port 8888 --reload
```

### Production Mode
```bash
uvicorn src.main:app --host 0.0.0.0 --port 8888
```

The application will be available at: `http://localhost:8888`

## 📁 Project Structure

```
langchain/
├── src/
│   ├── config/          # Database configuration
│   ├── controllers/     # Business logic controllers
│   ├── model/          # Database models
│   ├── page/           # HTML templates
│   ├── prompt/         # AI prompt templates
│   ├── routes/         # API routes
│   ├── services/       # External services
│   ├── static/         # Static files (CSS, JS)
│   ├── tools/          # Custom tools and utilities
│   ├── utils/          # Helper utilities
│   ├── validations/    # Input validation
│   └── main.py         # Application entry point
├── chroma_vectors/     # Vector database storage
├── myenv/             # Virtual environment
├── .env               # Environment variables
├── requirements.txt   # Python dependencies
├── pyproject.toml     # Project configuration
└── mcp_server.json    # MCP server configuration
```

## 🔧 API Endpoints

### Core Endpoints
- `GET /` - Web interface
- `POST /ask` - Chat with AI
- `POST /documents/upload` - Upload PDF documents
- `GET /documents` - List uploaded documents
- `DELETE /documents/{id}` - Delete document
- `GET /sessions` - Manage chat sessions
- `POST /memory` - User memory operations

### Integration Endpoints
- `POST /telegram` - Telegram webhook
- `POST /mcp` - MCP tool calls
- `POST /chat` - Direct chat endpoint

## 🗄️ Vector Database

### ChromaDB Integration
The application uses ChromaDB for vector storage with the following features:

- **Persistent Storage**: Vectors stored in `./chroma_vectors/global/`
- **Auto-Loading**: Vector database loads automatically on startup
- **Document Sync**: Synchronized with MySQL database
- **Embedding Model**: OpenAI embeddings for document processing

### Vector Database Issues (RESOLVED)

✅ **Fixed: Vector Database Not Refreshing**
- Problem: Global vectorstore was `None` after page refresh
- Solution: Implemented automatic vectorstore loading on startup
- Location: `src/utils/vectorstore_loader.py`

✅ **Fixed: Performance Issues**
- Problem: New Chroma instances created for every query
- Solution: Global vectorstore caching and reuse
- Impact: 10x faster query performance

### Usage Example
```python
# Upload a PDF document
POST /documents/upload
Content-Type: multipart/form-data
file: your_document.pdf

# Query the document
POST /ask
{
  "message": "What is the main topic of the uploaded document?",
  "session_id": "your_session_id"
}
```

## 🤖 MCP Integration

### Supported MCP Servers
- **telegram-mcp**: Telegram bot integration
- **whatsapp**: WhatsApp messaging integration

### Configuration
Edit `mcp_server.json`:
```json
{
  "mcpServers": {
    "telegram-mcp": {
      "command": "uv",
      "args": ["--directory", "path/to/telegram-mcp", "run", "main.py"]
    },
    "whatsapp": {
      "command": "uv",
      "args": ["--directory", "path/to/whatsapp-mcp", "run", "main.py"]
    }
  }
}
```

## 🛠️ Available Tools

- **pdf_tool**: Query uploaded PDF documents
- **weather_tool**: Get weather information
- **product_insert_tool**: Add products to database
- **send_email_tool**: Send email notifications
- **MCP Tools**: Dynamic tools from connected MCP servers

## 🔍 Troubleshooting

### Vector Database Issues
```bash
# Check if global vectorstore exists
dir chroma_vectors\global

# Rebuild vectorstore (delete and re-upload PDFs)
rmdir /s chroma_vectors\global
```

### MCP Connection Issues
```bash
# Test MCP server manually
cd path\to\mcp\server
uv run main.py

# Check application logs for MCP errors
```

### Database Connection Issues
```bash
# Test MySQL connection
mysql -u root -p -h 127.0.0.1 -P 3306 your_database_name

# Verify tables exist
SHOW TABLES;
SELECT * FROM uploaded_pdfs LIMIT 5;
```

## 📊 Performance Optimization

- **Vector Caching**: Global vectorstore prevents repeated disk I/O
- **MCP Connection Pooling**: Reuses MCP connections across requests
- **Database Indexing**: Optimized queries with proper indexes
- **Memory Management**: Efficient document processing with chunking

## 🔒 Security Features

- **CORS Configuration**: Configurable cross-origin requests
- **Environment Variables**: Secure API key management
- **Input Validation**: Pydantic models for request validation
- **Error Handling**: Graceful error handling without exposing internals

## 📈 Monitoring

- **Health Checks**: Built-in endpoint monitoring
- **Error Logging**: Comprehensive error tracking
- **Performance Metrics**: Query response time monitoring
- **MCP Status**: Connection status for external services

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For issues and questions:
- Check the `FIXES_SUMMARY.md` for known issues and solutions
- Review application logs for error details
- Verify environment configuration
- Test MCP server connections independently

## 🔄 Recent Updates

- ✅ Fixed vector database persistence across page refreshes
- ✅ Improved query performance with global vectorstore caching
- ✅ Enhanced MCP error handling and connection management
- ✅ Added comprehensive documentation and troubleshooting guides
- ✅ Implemented proper cleanup for document deletion