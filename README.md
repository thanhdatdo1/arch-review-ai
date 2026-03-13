# Arch-Review AI 🏗️🤖

An autonomous AI Agent designed to perform deep architectural reviews of codebases. It specializes in identifying patterns that lead to technical debt, specifically focusing on the transition between Monolith and Microservices architectures.

## 🌟 Overview
Static analysis is not enough for high-level architectural decisions. Arch-Review AI uses LLMs to "read" your repository, map service dependencies, and suggest refactoring strategies based on industry best practices (The Twelve-Factor App, Domain-Driven Design).

## 🚀 Features
- **Dependency Mapping:** Visualizes how modules interact and identifies tight coupling.
- **Debt Detection:** Spots patterns like "The Distributed Monolith" or "God Services".
- **Refactoring Proposals:** Generates actionable plans to decouple services.
- **AST Integration:** Uses Tree-sitter to perform semantic analysis beyond simple text matching.

## 🛠️ Tech Stack
- **AI:** LangChain, OpenAI GPT-4o.
- **Parsing:** Tree-sitter, PyCG.
- **Graph:** NetworkX for dependency visualization.

## 🚀 Usage
```bash
pip install -r requirements.txt
python reviewer.py --path ./my-monolith
```