# AI Personal Finance Advisor Agents Project

## Overview

This project is a multi-agent AI system designed to act as a personal finance advisor. It leverages a team of specialized AI agents to analyze mock financial data, identify spending patterns, track budgets, and provide actionable advice for savings and investment.

---

## System Architecture & Agent Interaction Flow

The system operates in a coordinated sequence, managed by a primary **Orchestrator Agent** that delegates tasks to specialized agents. The workflow is as follows:

### 1. Data Input
The entire process is initiated when the user supplies their financial data. This is typically a CSV file exported from a bank or financial institution, containing a list of transactions.
* **Key Responsibilities**:
    * Provide the entry point for all system analysis.
    * Define the scope of the data to be processed.

### 2. Orchestrator Agent
This is the master agent that controls the overall workflow. It doesn't perform financial analysis itself but is responsible for calling other specialized agents in the correct sequence and passing data between them.
* **Key Responsibilities**:
    * Initiate the workflow upon receiving data.
    * Call the Data Cleaning Agent.
    * Distribute cleaned data to analysis agents.
    * Collect results and initiate final reporting.

### 3. Data Cleaning & Categorization Agent
Raw financial data is often messy. This agent's crucial first step is to clean, process, and structure the data to make it usable for analysis.
* **Key Responsibilities**:
    * **Loading:** Ingest data from the CSV file.
    * **Cleaning:** Handle missing values and correct data types.
    * **Categorization:** Assign a category (e.g., 'Groceries', 'Utilities') to each transaction using predefined rules or a simple machine learning model.
* **Output**: A clean, structured DataFrame of transactions ready for analysis.

### 4. Spending Analysis Agent
This agent performs the core financial analysis on the cleaned data to understand the user's financial habits.
* **Key Responsibilities**:
    * **Pattern Recognition:** Identify recurring expenses and income sources.
    * **Metric Calculation:** Calculate total income, total expenses, and the overall savings rate.
    * **Anomaly Detection:** Flag unusually large or infrequent transactions that might require user attention.

### 5. Budget & Goals Agent
This agent focuses on performance against predefined financial goals and budgets. It works in parallel with the Spending Analysis Agent to provide a complete financial picture.
* **Key Responsibilities**:
    * **Budget Tracking:** Compare actual spending in various categories against a defined budget.
    * **Performance Reporting:** Calculate and report on budget variances (e.g., "$50 over budget in 'Dining Out'").
    * **Goal Monitoring:** Track progress towards specific savings or investment goals.

### 6. Advisory Agent
This is the final specialist agent that synthesizes all the analyses into actionable, human-like advice for the user. It acts as the final analytical voice.
* **Key Responsibilities**:
    * **Synthesize Findings:** Review outputs from the Spending Analysis and Budget & Goals agents.
    * **Generate Insights:** Create personalized financial advice, highlight areas for improvement, and provide positive reinforcement.
* **Example Recommendation**:
    > "Your spending on 'Subscriptions' has increased by 20% this quarter. Consider reviewing these services to identify potential savings."

### 7. Final Report
The Orchestrator Agent gathers all the outputs and compiles them into a single, comprehensive, and user-friendly financial health report.
* **Key Responsibilities**:
    * Aggregate all insights, charts, and data summaries.
    * Format the information into an easily digestible report.
    * Present the final analysis to the user.

---

## Data & Skills

### Data Source: Mock Transactions
Since real financial data is private, this project uses a script to generate realistic, synthetic transaction data. This demonstrates an end-to-end solution, from data creation to analysis.

**Generated Data Columns:**
1. Date
2. Description
3. Amount
4. Category
5. Transaction_Type (Debit/Credit)

### Key Skills & Technologies
This project demonstrates a wide range of skills essential for modern AI and data science applications.

* AI & Machine Learning
* Python
* Agentic Frameworks
* Pandas
* Data Visualization
* Software Architecture
* Problem Solving