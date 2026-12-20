# LLM Playground

An interactive web-based playground for experimenting with Large Language Models (LLMs) using the Groq API. Customize model parameters, test different prompting techniques, generate real-time AI responses, and monitor token usage and response performance through a unified interface.

**Live Demo:** https://llm-playground-f5si.vercel.app/

---

## Overview

LLM Playground is a web application designed to make experimenting with Large Language Models easier and more accessible.

It provides an interactive environment where users can connect using their Groq API key, select available models, modify generation parameters, experiment with prompting techniques, and observe how different configurations affect AI-generated responses.

The application also provides performance metrics and request details, helping users understand how LLM API interactions work.

## Features

### 1. Groq API Integration
- Connect to the Groq API using your personal API key.
- Load available models dynamically.
- Make real API requests and receive AI-generated responses.
- Stream responses in real time.

### 2. Model Configuration
Customize the behavior of language models using:
- Temperature
- Maximum token limit
- Stop sequences
- Reasoning configuration
- Web search settings

### 3. Prompt Engineering Analysis

Explore different prompting techniques, including:
- Few-Shot Prompting
- Chain-of-Thought Prompting
- Role Prompting
- Negative Constraints
- Format Constraints

### 4. Performance Monitoring

Monitor the performance of every request through:
- Time to First Token (TTFT)
- Total Response Time
- Tokens Per Second
- Input Token Usage
- Reasoning Token Usage
- Output Token Usage
- Total Token Usage
- Remaining Rate-Limit Tokens

### 5. Request Inspection
- View the exact JSON request body sent to the API.
- Inspect generated API request examples.
- View cURL examples.
- View Python examples using the OpenAI-compatible client with the Groq API base URL.

### 6. Interactive Interface
- Reset conversations.
- Stop ongoing response generation.
- Submit prompts using the interface.
- Use keyboard shortcuts:
  - `Ctrl + Enter` / `Cmd + Enter` — Submit prompt.
  - `Escape` — Stop generation.

---

## Tech Stack & Integrations

| Technology | Purpose |
|---|---|
| Groq API | Large Language Model inference |
| Vercel | Application deployment and hosting |
| Browser Search | Web search functionality through Groq |
| OpenAI-compatible Python client | API integration example |

---

## Getting Started

### 1. Open the Application

Visit the live application:

https://llm-playground-f5si.vercel.app/

### 2. Configure Your API Key

- Obtain your own Groq API key.
- Enter the API key in the Groq API Key field.
- Enable the option to remember the key in the current tab if required.

**Important:** Never share your API key or upload it to a public GitHub repository.

### 3. Configure Model Parameters

Adjust the available settings:
- Temperature
- Maximum tokens
- Stop sequences
- Reasoning
- Web search

### 4. Enter Your Prompt

Write your prompt in the input area and submit it to receive a response from the selected language model.

### 5. Analyze the Results

Explore the generated response, request details, token consumption, and performance metrics.

---

## Project Objectives

- Understand how Large Language Models interact with applications through APIs.
- Explore prompt engineering techniques.
- Experiment with model generation parameters.
- Understand token consumption and inference performance.
- Learn how to integrate external AI services into web applications.
- Develop practical knowledge of LLM-based application development.

---

## Security Note

This application requires a personal Groq API key to make live API requests.

- Keep your API key private.
- Never commit API keys or credentials to GitHub.
- Use the application's API key input rather than hardcoding credentials into source files.

---

## Live Application

**Try it here:** https://llm-playground-f5si.vercel.app/

---

## Author

**Charan Teja**

Computer Science Engineering | Artificial Intelligence & Machine Learning

GitHub: https://github.com/sirasapallicharanteja

---

*Built as a hands-on project to explore Large Language Models, API integration, prompt engineering, and AI application development.*
