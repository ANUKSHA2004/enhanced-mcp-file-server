<div align="center">

# Enhanced MCP File Server

### Extending AI Capabilities Through Tools, Resources and Prompts

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-121212?style=for-the-badge)
![Generative AI](https://img.shields.io/badge/Generative_AI-7C3AED?style=for-the-badge)

</div>

## Overview

The Enhanced MCP File Server enables AI assistants to interact with external files through the Model Context Protocol (MCP).

The project demonstrates how large language models can extend their capabilities beyond conversational responses by accessing file content, performing file operations and using reusable prompt templates.

## Objectives

- Develop a custom MCP server.
- Enable AI-assisted file interaction.
- Implement MCP tools, resources and prompts.
- Support structured communication between AI applications and external systems.
- Explore context-aware AI applications.

## Core Components

| Component | Functionality |
|-----------|---------------|
| MCP Server | Manages client requests and exposes capabilities |
| Tools | Executes file-related operations |
| Resources | Provides access to file content |
| Prompts | Supplies reusable prompt templates |
| File System | Stores and retrieves documents |
| MCP Client | Connects AI applications to the server |

## System Architecture

```mermaid
flowchart TD
    A["User"] <--> B["AI Assistant / LLM"]
    B <--> C["MCP Client"]
    C <-->|MCP Requests and Responses| D["Enhanced MCP Server"]

    subgraph Capabilities["MCP Capabilities"]
        E["Tools"]
        F["Resources"]
        G["Prompts"]
    end

    D <--> E
    D <--> F
    D <--> G

    E --> H["Read and Write Operations"]
    F --> I["File Content Retrieval"]
    G --> J["Prompt Templates"]

    H <--> K[("File System")]
    I <--> K

    style A fill:#0f172a,color:#fff
    style B fill:#7c3aed,color:#fff
    style C fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#059669,color:#fff
    style F fill:#059669,color:#fff
    style G fill:#059669,color:#fff
    style K fill:#ea580c,color:#fff
```

## MCP Capabilities

### 1. Tools

Tools allow AI applications to execute predefined operations.

Example use cases include:

- Reading files
- Writing file content
- Updating documents
- Processing text

### 2. Resources

Resources provide contextual information to MCP clients.

Example use cases include:

- Retrieving documents
- Accessing structured information
- Providing file-based context

### 3. Prompts

Prompts provide reusable instructions for AI-assisted tasks.

Example use cases include:

- Document summarization
- Content analysis
- Information extraction
- Text transformation

## Application Workflow

```mermaid
flowchart TD
    A([Start]) --> B[Initialize MCP Server]
    B --> C[Register Tools, Resources and Prompts]
    C --> D[Establish Client Connection]
    D --> E[Receive Request]
    E --> F{Request Type}
    F -->|Tool| G[Execute Operation]
    F -->|Resource| H[Retrieve Content]
    F -->|Prompt| I[Return Prompt Template]
    G --> J[Prepare Response]
    H --> J
    I --> J
    J --> K[Return Result to Client]
    K --> E

    style A fill:#059669,color:#fff
    style F fill:#7c3aed,color:#fff
    style J fill:#2563eb,color:#fff
```

## Technology Stack

| Technology | Purpose |
|-----------|---------|
| Python | Server development |
| Model Context Protocol | Client-server communication |
| MCP SDK | Server capability implementation |
| JSON-RPC | Structured message exchange |
| File System | Document storage and retrieval |
| LLM | Natural language understanding |

## Example User Requests

- Read the contents of a document.
- Create a text file containing meeting notes.
- Summarize the contents of a report.
- Extract important information from a document.
- Update an existing file with new information.

## Security Considerations

- Restrict file access to authorized directories.
- Validate file paths and input parameters.
- Protect sensitive information.
- Require confirmation for destructive operations.
- Prevent unauthorized file modifications.

## Future Enhancements

- [ ] PDF and Word document support
- [ ] Semantic document search
- [ ] Role-based access control
- [ ] Retrieval-Augmented Generation integration
- [ ] Cloud storage integration
- [ ] Web-based user interface
- [ ] Docker deployment
- [ ] File version management

## Learning Outcomes

- MCP server development
- AI-powered file interaction
- Tool and resource implementation
- Prompt engineering
- LLM integration
- Client-server architecture

## References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [FastMCP](https://gofastmcp.com/)

---

## Author

**Anuksha K**

M.Tech – Data Science

---
