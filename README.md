# # MCP Server and Client Integration with LangChain

This project demonstrates how to build an MCP (Model Context Protocol) server using **FastMCP** and connect multiple MCP servers to a **LangChain AI Agent**.

The project integrates mathematical tools and a weather MCP server with a Groq-powered LLM, allowing the AI agent to interact with external tools through the Model Context Protocol.

## 🚀 Project Overview

The project demonstrates:

- Building an MCP server using FastMCP.
- Creating mathematical tools using the `@mcp.tool()` decorator.
- Connecting multiple MCP servers using LangChain's `MultiServerMCPClient`.
- Integrating MCP tools with LangChain agents.
- Using Groq LLM through `ChatGroq`.
- Communicating with MCP servers using STDIO and Streamable HTTP transports.

## 🏗️ Project Architecture

The project connects two MCP servers to a LangChain agent.

### 1. Math MCP Server
- Developed using FastMCP.
- Uses STDIO transport.
- Provides mathematical operations:
  - Addition
  - Multiplication

### 2. Weather MCP Server
- Connects through Streamable HTTP transport.
- Uses the MCP endpoint: `http://127.0.0.1:8000/mcp`.
- Provides weather-related functionality through an external MCP server.

### 3. MCP Client
- Uses `MultiServerMCPClient` to connect to multiple MCP servers.
- Retrieves available tools from connected servers.
- Passes the tools to a LangChain agent.

### 4. LangChain AI Agent
- Uses `create_agent` to create an AI agent.
- Uses Groq's Qwen model through `ChatGroq`.
- Invokes MCP tools based on user queries.

## 📁 Project Structure

```text
MCP-Server-Client/
│
├── client.py          # MCP client and LangChain agent
├── mathserver.py      # FastMCP mathematical server
├── pyproject.toml     # Project configuration and dependencies
├── README.md          # Project documentation
└── .env               # Environment variables (not committed)
```

## 🛠️ Technologies Used

- Python 3.12+
- Model Context Protocol (MCP)
- FastMCP
- LangChain
- LangChain MCP Adapters
- LangChain Groq
- LangGraph
- Qwen LLM
- UV Package Manager

## 📦 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate into the project directory:

```bash
cd MCP-Server-Client
```

### Step 2: Install Dependencies

This project uses `pyproject.toml` for dependency management.

Install dependencies using UV:

```bash
uv sync
```

Alternatively, install the dependencies using pip:

```bash
pip install "langchain>=1.4.2" "langchain-groq>=1.1.3" "langchain-mcp-adapters>=0.3.2" "langgraph>=1.2.11" "mcp[cli]>=1.30.0" python-dotenv
```

### Step 3: Configure Environment Variables

Create a `.env` file in the project root directory.

Add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key
```

Replace `your_groq_api_key` with your actual Groq API key.

### Step 4: Run the Weather MCP Server

The client expects a weather MCP server to be available at:

```text
http://127.0.0.1:8000/mcp
```

Start your weather MCP server separately and ensure that it exposes a compatible Streamable HTTP MCP endpoint at this address.

### Step 5: Run the Math MCP Client

Execute:

```bash
python client.py
```

The client automatically starts the Math MCP server as a subprocess using STDIO transport and connects to the configured Weather MCP server.

## 💻 Mathematical MCP Server

The Math MCP server is developed using FastMCP.

It exposes the following tools:

| Tool | Description |
|---|---|
| `add(a, b)` | Adds two numbers |
| `multiply(a, b)` | Multiplies two numbers |

Example implementation:

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("MathServer")

@mcp.tool()
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.tool()
def multiply(a: int, b: int) -> int:
    """Multiply two numbers."""
    return a * b

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

## 🔌 MCP Client Integration

The client uses `MultiServerMCPClient` to connect to multiple MCP servers.

Two transport mechanisms are configured:

**STDIO Transport**

Used to communicate with the local Math MCP server.

**Streamable HTTP Transport**

Used to communicate with the Weather MCP server through its HTTP endpoint.

The MCP tools are retrieved using:

```python
tools = await client.get_tools()
```

These tools are then provided to the LangChain agent.

## 🤖 LangChain Agent Integration

The project uses LangChain's `create_agent` to create an AI agent with access to the MCP tools.

The Groq model is configured using:

```python
model = ChatGroq(model="qwen/qwen3.8-27b")

agent = create_agent(
    model,
    tools
)
```

The agent can select the appropriate tools based on the user's query.

## 📊 Example Execution

### 1. Mathematical Query

**Input:**

```text
What is 5 + 5?
```

**Expected result:**

```text
10
```

The agent can use the `add` tool exposed by the Math MCP server.

### 2. Weather Query

**Input:**

```text
What is the weather in Delhi?
```

The agent can use the weather tools exposed by the Weather MCP server.

The actual weather response depends on the implementation and availability of the external Weather MCP server.

## 🔐 Security

- Store API keys in environment variables.
- Never commit your `.env` file.
- Add `.env` to `.gitignore`.
- Do not expose API keys in source code or public repositories.

## 🎯 Learning Objectives

This project helps demonstrate:

- Understanding the Model Context Protocol.
- Developing MCP servers with FastMCP.
- Connecting multiple MCP servers to a single client.
- Using STDIO and Streamable HTTP transports.
- Integrating MCP tools with LangChain agents.
- Building tool-enabled AI applications using Groq LLMs.

## 👨‍💻 Author

**Ranvijay**

GitHub: <YOUR_GITHUB_PROFILE_URL>

---

If you find this project useful, consider giving the repository a ⭐ on GitHub!
Building multiple MCP servers, clients, AI agents, and tools for seamless AI integration and automation
