# Day 4 – Tools, Structured Output and Google Sheets 

## Project Overview

This project demonstrates how to build a tool-enabled AI agent for **Sweet Crumbs Home Bakery** using LangChain and Groq.

Unlike a basic chatbot, this AI agent can use Python functions (tools) to check product prices, verify bakery opening hours, validate customer orders, and save confirmed orders to Google Sheets.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangChain Groq
- Groq API
- GPT-OSS
- Pydantic
- Google Sheets
- gspread

## Features

- AI agent with multiple tools
- Automatic product price calculation
- Bakery opening-hours checking
- Customer order handling
- Pydantic-based data validation
- Saving confirmed orders to Google Sheets
- Conversation history and memory
- Tool execution and error handling

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | Rs 500 |
| Chocolate Cake | Rs 650 |
| Cupcake | Rs 80 |

## Tools Created

1. **get_price()** – Calculates the total price of bakery products.
2. **is_open()** – Checks the bakery's opening hours.
3. **log_order()** – Validates and saves customer orders to Google Sheets.

## Concepts Learned

1. Why AI agents need tools
2. Function calling
3. Creating tools using the `@tool` decorator
4. Writing meaningful tool names and docstrings
5. Creating agents using `create_agent()`
6. Handling rate limits and tool errors
7. Structured output using Pydantic
8. Data validation using BaseModel and Field
9. Google Sheets integration using gspread
10. Saving customer orders automatically

## Google Sheets Integration

The project connects to Google Sheets and creates an order record containing:

- Customer name
- Product name
- Quantity
- Pickup date
- Eggless preference
- Total price

## Project Structure

```text
Day-4/
│
├── task.py
└── README.md
```

## How to Run

1. Open the notebook in Google Colab.
2. Install the required Python packages.
3. Add your GROQ_API_KEY to Colab Secrets.
4. Authenticate your Google account.
5. Run the tool and agent creation cells.
6. Test customer questions and order handling.
7. Check Google Sheets to verify saved orders.

## Learning Outcome

Through this project, I learned how to extend a basic chatbot into a tool-enabled AI agent, create Python tools, validate structured data using Pydantic, and integrate Google Sheets to store customer orders automatically.

## Author

B.Tech Data Science Student
