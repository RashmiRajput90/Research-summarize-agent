# Research Summarizer Agent

A simple AI Agent that searches a research topic, extracts key points,
calculates reading stats, self-corrects on failure, and writes a summary.

## Features
- Planning Trace (5 steps printed before execution)
- Tools: search_tool, summarizer_tool, calculator_tool, writer_tool
- Self-Correction: Retry -> Fallback, Chunking for long papers
- No LLM, No API Key needed

## How to Run
pip install requests
python agent.py

## Output
summary.md - 1 page summary with Key Points, Methods, Findings, Limitations