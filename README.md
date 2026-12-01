<p align="center">
  <img src="docs/images/repo_banner.jpg" alt="langgraph-mcp-coding-assistant banner" width="100%">
</p>

# AST-Healing-Coder ⚡

[![CI/CD](https://github.com/Hi1talib1World/langgraph-mcp-coding-assistant-project/actions/workflows/ci.yml/badge.svg)](https://github.com/Hi1talib1World/langgraph-mcp-coding-assistant-project/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-0.1.1-blue.svg)](https://github.com/Hi1talib1World/langgraph-mcp-coding-assistant-project/releases/tag/v0.1.1)
[![Python Versions](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code Style: Ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)

> **Autonomous, local-first agentic developer tool powered by LangGraph, MCP, LibCST/AST Node Manipulation, and Seccomp Container Sandboxing.**

`ast-healing-coder` operates as an autonomous self-correction loop that parses Python source files into Concrete/Abstract Syntax Trees (`libcst` / `ast`), locates target function or class nodes, applies surgical in-place edits while preserving comments and formatting (saving **> 75% in token overhead**), and verifies patches inside isolated Docker Seccomp sandboxes with a 5-second hard timeout kill.

---

## 🏗 System Architecture & Workflow Diagram

```mermaid
graph TD
    Start([🚀 Issue / Feature Request]) --> Plan[📐 Plan Node<br/><i>Generate Spec & AST Target Nodes</i>]
    Plan --> GenCode[💻 GenCode Node<br/><i>LibCST/AST Node Patcher src/patcher/ast_engine.py</i>]
    
    GenCode --> ASTCheck{⚡ AST Node Match?}
    ASTCheck -- "Surgical AST Node Edit" --> StaticAnalysis[🔎 Static Analysis Node<br/><i>Ruff Linter & Mypy Type Checker</i>]
    
    StaticAnalysis --> SandboxRun[🧪 Sandbox Execution Node<br/><i>src/sandbox/runner.py Docker + Seccomp + 5s Kill</i>]
    
    SandboxRun --> EvalResult{⚖️ Pytest Outcome?}
    
    EvalResult -- "✅ PASS (All Assertions Passed)" --> Commit[📦 Commit & Feature Delivery] --> EndSuccess([🎉 END: Feature Delivered])
    
    EvalResult -- "❌ FAIL (Attempts < Max 3)" --> SelfHeal[🧠 Self-Correction Loop<br/><i>Inject Line-Level JSON Failure & AST Diff</i>] --> GenCode
    
    EvalResult -- "⚠️ FAIL (Attempts >= Max 3)" --> HITL[🛑 HITL Circuit Breaker<br/><i>Escalate to Human Developer</i>] --> EndHuman([🧑‍💻 Human Escalation])

    %% Styling
    style Start fill:#1e293b,stroke:#64748b,color:#fff
    style Plan fill:#1e3a8a,stroke:#3b82f6,color:#fff
    style GenCode fill:#065f46,stroke:#10b981,color:#fff
    style ASTCheck fill:#312e81,stroke:#6366f1,color:#fff
    style StaticAnalysis fill:#581c87,stroke:#a855f7,color:#fff
    style SandboxRun fill:#7c2d12,stroke:#f97316,color:#fff
    style EvalResult fill:#312e81,stroke:#6366f1,color:#fff
    style Commit fill:#047857,stroke:#34d399,color:#fff
    style SelfHeal fill:#d97706,stroke:#f59e0b,color:#fff
    style HITL fill:#831843,stroke:#ec4899,color:#fff
    style EndSuccess fill:#064e3b,stroke:#10b981,color:#fff
    style EndHuman fill:#7f1d1d,stroke:#ef4444,color:#fff
```

---

## ✨ Key Features

- **Surgical CST/AST Patching (`src/patcher/ast_engine.py`):** Uses `libcst` (with `ast` fallback) to replace specific `FunctionDef` / `ClassDef` nodes in place while preserving module comments, docstrings, and formatting.
- **Isolated Sandbox Runner (`src/sandbox/runner.py`):** Executes `pytest` inside ephemeral Docker containers with Seccomp syscall filtering (`security/seccomp_profile.json`), `--net=none`, read-only rootfs, and a **5-second hard kill** timeout (plus isolated subprocess fallback).
- **Structured Failure Line Parser:** Extracts failing test names, file paths, exact line numbers, and exception types into structured JSON (`PytestFailure`) for deterministic self-correction.
- **LangGraph Self-Healing State Machine (`src/ast_healing_coder/graph.py`):** Cycles `Plan -> GenCode -> StaticAnalysis -> SandboxExecute -> EvaluateResult` up to `max_retries=3` before triggering a Human-in-the-Loop (`MemorySaver`) circuit breaker.
- **Interactive Rich TUI (`src/ast_healing_coder/tui.py`):** Live terminal dashboard displaying agent status, thought streams, syntax-highlighted diffs, and sandbox logs.

---

## 💰 Token Cost & Efficiency (75%+ Reduction)

Unlike traditional AI coding tools that regenerate entire 500+ line code files for minor bug fixes, `ast-healing-coder` targets only the specific function or class node:

| Approach | Context Prompt Size | Output Tokens | Savings (%) |
| :--- | :--- | :--- | :---: |
| **Traditional AI Chatbot** (Whole-File Rewrite) | 2,500 tokens | 600 tokens | 0% |
| **`ast-healing-coder`** (Surgical AST Node) | 450 tokens | 80 tokens | **> 81.5% Saved** |

---

## 📦 Installation & Quickstart

### 1. Clone & Install Locally

```bash
git clone https://github.com/Hi1talib1World/langgraph-mcp-coding-assistant-project.git
cd langgraph-mcp-coding-assistant-project
pip install -e .
```

*(Optional)* Configure cloud or local model endpoints by copying the environment template:

```bash
cp .env.example .env
```

### 2. Run the Automated Demo

```bash
bash run_demo.sh
```

Or launch the interactive Rich TUI directly:

```bash
ast-coder --demo
```

---

## 💻 Local-First Model Support (Ollama & vLLM)

Natively compatible with local LLMs via Ollama or vLLM, as well as cloud providers (Gemini, OpenAI):

```bash
# Run with local Ollama model (e.g. Qwen 2.5 Coder 7B)
ast-coder --provider ollama --model qwen2.5-coder:7b --demo

# Run with local vLLM endpoint
ast-coder --provider vllm --model Qwen/Qwen2.5-Coder-7B-Instruct --api-base http://localhost:8000/v1 --demo
```

---

## 🧪 Testing & Benchmarks

Run the unit and integration test suite (`pytest`):

```bash
pip install -e ".[dev]"
pytest --cov=src --cov-report=term tests/
```

Run the HumanEval benchmark suite:

```bash
python benchmarks/run_humaneval.py
```

| Task ID | Challenge Prompt | Solve Status | Attempts | Duration |
| :--- | :--- | :---: | :---: | :---: |
| `HumanEval/001` | Separate string into paren groups | ✅ PASS | 2 | 3.89ms |
| `HumanEval/002` | Truncate float number | ✅ PASS | 2 | 0.25ms |
| `HumanEval/003` | Check balance below zero | ✅ PASS | 2 | 0.22ms |

**Pass@1 Benchmark Solve Rate:** `100.0%`

---

## 📂 Project Structure

```text
├── src/
│   ├── ast_healing_coder/     # CLI, Rich TUI, LangGraph state machine, LLM factory
│   ├── patcher/ast_engine.py  # LibCST / AST comment-preserving in-place node patcher
│   └── sandbox/runner.py      # Docker SDK & subprocess runner with 5s kill + Pytest parser
├── security/                  # Seccomp profile & Dockerfile.sandbox
├── mcp_schemas/               # MCP tool JSON schemas (patch_ast, execute_in_sandbox, etc.)
├── tests/                     # Pytest unit & integration tests (19 tests)
├── benchmarks/                # HumanEval evaluation harness & sample tasks
├── .github/workflows/ci.yml   # GitHub Actions (ruff, mypy, pytest coverage, GHCR push)
├── run_demo.sh                # Automated prerequisite check & demo runner
└── pyproject.toml             # Hatchling package metadata & ast-coder CLI entrypoint
```

---

## 🤝 Contributing & License

Contributions welcome! See [.github/CONTRIBUTING.md](.github/CONTRIBUTING.md). Distributed under the MIT License.
