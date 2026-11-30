# Day 6 – Building a Multi-Agent Bakery Assistant 🍰

## Project Overview

This project demonstrates a multi-agent AI system for **Sweet Crumbs Home Bakery** using LangChain, LangGraph, and Groq.

Instead of handling every customer request with a single chatbot, the system uses an intent classifier to identify the customer's message and route it to the appropriate agent.

The system includes:
- An FAQ Agent to answer bakery-related questions using a knowledge base.
- An Order Agent to handle cake orders and pricing.
- An Intent Classifier to identify the purpose of customer messages.
- A LangGraph workflow to manage the overall conversation flow.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- LangChain Groq
- Groq LLM – GPT-OSS 120B
- ChromaDB (FAQ vector database)
- Pydantic

## Key Concepts Learned

1. **Multi-Agent Systems:** Using multiple specialized AI agents to handle different tasks.
2. **Intent Classification:** Identifying whether a customer wants to place an order, ask a question, or make another request.
3. **Agent Routing:** Directing customer messages to the appropriate agent.
4. **RAG (Retrieval-Augmented Generation):** Retrieving relevant information from a knowledge base to answer customer questions.
5. **LangGraph:** Building workflows using nodes, edges, and shared state.
6. **State Management:** Passing customer messages, classified intent, and agent responses through the workflow.
7. **Tool Integration:** Allowing agents to use tools such as FAQ search, price lookup, and opening-hours lookup.

## System Workflow

Customer Message → Intent Classifier → Intent-Based Routing

- **FAQ:** FAQ Agent → Searches the knowledge base → Generates an answer.
- **Order:** Order Agent → Uses available tools → Handles the order request.
- **Other:** Handles greetings or unrelated messages appropriately.

## Main Features

- Classifies customer messages into different intents.
- Routes questions to specialized agents.
- Retrieves bakery policies and FAQ information.
- Provides cake prices and opening-hour information.
- Supports customer order-related conversations.
- Uses a graph-based workflow to coordinate agents.

## Example Customer Queries

- "Do you deliver to my area?"
- "Do you make eggless cakes?"
- "What is the price of a chocolate cake?"
- "I want to order two cupcakes."
- "What are your opening hours?"

## Learning Outcome

Through this task, I learned how to build a multi-agent architecture, classify customer intent, connect specialized agents, use RAG for FAQ retrieval, and coordinate different AI components using LangGraph.

## Project Structure

```text
Day-6/
├── task.py
└── README.md
```

## Conclusion

Day 6 demonstrates how multiple specialized AI agents can work together to build a more organized and intelligent customer-support system. The project combines intent classification, RAG, tools, and LangGraph to automate bakery customer interactions.
