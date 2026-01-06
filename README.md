# 🧠 Context.Guru

> **The Definitive Guide to Context Engineering for AI Agents**

Context Engineering is the art and science of providing the right information to LLMs at the right time. This guide teaches you the techniques that separate working AI agents from broken ones.

## 🎯 What is Context Engineering?

Most AI agents fail not because of LLM capability, but because they lack the right context. Context Engineering is the discipline of dynamically building, managing, and optimizing the information provided to language models to maximize their effectiveness.

## 📚 What's Inside

### Core Concepts
- **What is Context Engineering?** - Understanding the fundamentals
- **Technique Catalog** - A comprehensive collection of proven techniques
- **Anti-Patterns** - Common mistakes to avoid

### Context Categories
- **Model Context** - Information about the model's capabilities and constraints
- **Tool Context** - How to provide tools and their usage patterns
- **Lifecycle Context** - Managing context throughout agent execution

### Techniques

The catalog includes 20+ techniques organized by category:

| Technique | Description |
|-----------|-------------|
| RAG Retrieval | Retrieve relevant documents dynamically |
| Token Budgeting | Manage context window limits effectively |
| Message Trimming | Intelligently reduce conversation history |
| Summarization | Compress information while preserving meaning |
| Priority Filtering | Focus on the most relevant context |
| Few-Shot Injection | Provide examples to guide behavior |
| Dynamic Prompts | Adapt prompts based on runtime conditions |
| Tool Selection | Choose the right tools for the task |
| Tool Chaining | Orchestrate multi-step tool usage |
| Tool Result Processing | Handle and format tool outputs |
| Pre-Model Hooks | Process input before model invocation |
| Post-Model Hooks | Process output after model response |
| Error Recovery | Handle failures gracefully |
| State Machines | Manage complex agent states |
| Reflection | Enable self-evaluation and improvement |
| Scratch Pad | Provide working memory for reasoning |
| Semantic Memory | Long-term knowledge storage |
| Episodic Memory | Experience-based learning |
| Persona Switching | Adapt behavior for different contexts |
| Interrupts | Handle priority signals |

## 🚀 Getting Started

This is a static website. To run locally:

1. Clone the repository:
   ```bash
   git clone https://github.com/guediagael/contenxt.guru.git
   cd contenxt.guru
   ```

2. Open `index.html` in your browser, or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve
   ```

3. Navigate to `http://localhost:8000`

## 📁 Project Structure

```
├── index.html              # Homepage
├── css/
│   └── styles.css          # Main stylesheet
├── images/
│   └── favicon.svg         # Site favicon
├── js/
│   └── main.js             # JavaScript functionality
└── pages/
    ├── what-is-context-engineering.html
    ├── catalog.html
    ├── anti-patterns.html
    ├── model-context.html
    ├── tool-context.html
    ├── lifecycle-context.html
    ├── frameworks/         # Framework-specific guides
    └── techniques/         # Individual technique pages
```

## 🤝 Contributing

Contributions are welcome! If you have a technique to add or an improvement to suggest:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/new-technique`)
3. Commit your changes (`git commit -m 'Add new technique'`)
4. Push to the branch (`git push origin feature/new-technique`)
5. Open a Pull Request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

Built with love for the AI engineering community. Special thanks to all contributors who help make AI agents work better through better context engineering.

---

<p align="center">
  <strong>Made with 🧠 by the Context Engineering community</strong>
</p>
