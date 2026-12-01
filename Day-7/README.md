# Day 7 – Agentic AI: Bakery Order Approval Workflow 

## Project Overview

This project demonstrates a human-in-the-loop approval workflow for **Sweet Crumbs Home Bakery** using LangGraph and Groq LLM.

The system receives customer cake orders, extracts order details using an LLM, calculates the total price, and sends the order to the bakery owner for approval.

The order is saved to a CSV file only after the owner approves it.

## Objectives

- Understand how multiple nodes work together in a LangGraph workflow.
- Extract structured information from customer messages using Pydantic.
- Implement human-in-the-loop approval using `interrupt()`.
- Use conditional edges for decision-making.
- Save approved orders into a CSV file.
- Understand checkpointing and workflow resumption.

## Technologies Used

- Python
- LangGraph
- LangChain
- Groq LLM
- Pydantic
- TypedDict
- Python-dotenv
- CSV

## Workflow Architecture

The application consists of four main nodes:

1. **Sales Node:** Extracts customer details and order information using the LLM and Pydantic structured output.
2. **Owner Approval Node:** Pauses the workflow and asks the bakery owner to approve or reject the order.
3. **Operations Node:** Saves the approved order and calculated total into `data/orders.csv`.
4. **Decline Node:** Handles rejected orders and returns a polite response.

### Workflow Diagram

```text
       Customer Order
              |
              v
        Sales Node
              |
              v
      Owner Approval
              |
         Human Decision
           /      \
         YES       NO
          |         |
          v         v
     Operations   Decline
        Node        Node
          |         |
          v         v
     Save to CSV  Rejection
          |       Message
          v
       END
```

## Project Structure

```text
Day-7/
│
├── app.py
├── graph.py
├── tools.py
├── requirements.txt
├── .env.example
├── .gitignore
├── README.md
│
└── data/
    └── orders.csv
```

*Note: The `data/orders.csv` file is created when an approved order is saved.*

## Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Navigate to the Day-7 folder

```bash
cd YOUR_REPOSITORY_NAME/Day-7
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API key

Create a `.env` file in the project folder:

```env
GROQ_API_KEY=your_groq_api_key
```

Never upload your actual `.env` file or API key to GitHub.

### 6. Run the application

```bash
python app.py
```

## Sample Test Cases

| Test Case | Input / Decision | Expected Result |
|---|---|---|
| 1 | 2 plum cakes, YES | Order saved |
| 2 | 1 chocolate cake, NO | Order declined |
| 3 | 3 cupcakes, YES | Order saved |
| 4 | Invalid menu item | Validation error |

### Sample Customer Input

```text
I'm Ravi, I want 2 eggless plum cakes for 24 December.
```

### Expected Approval Result

```text
Order Details:
Customer: Ravi
Item: Plum Cake
Quantity: 2
Eggless: Yes
Total: Rs. 1000

Owner Decision: YES

Order successfully saved!
```

## Key Concepts Learned

- LLM-based structured data extraction
- Pydantic validation
- LangGraph state management
- Nodes and conditional edges
- Human-in-the-loop workflows
- `interrupt()` and `Command(resume=...)`
- Checkpointing using `InMemorySaver`
- Saving approved data using CSV

## Important Learning

The approval workflow ensures that business operations happen only after human confirmation.

The order-saving operation is kept in a separate node after the approval step to prevent unintended side effects when the interrupted node resumes.

## Conclusion

This project demonstrates how Agentic AI can be used to automate business workflows while keeping humans involved in important decisions.

It provides practical experience with LangGraph, LLM integration, structured outputs, and human approval mechanisms.
