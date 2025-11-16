# Building an Interactive Financial News Agent

Builds upon the concepts from previous lessons to create a more interactive and sophisticated AI agent. The agent will be able to fetch financial data and engage in a conversation with the user about AI news related to US-listed companies.

## Key Concepts

- **Custom Tools**: You will define a custom tool, `get_financial_context`, that fetches stock prices and daily changes for a given list of tickers using the `yfinance` library.
- **Interactive Conversation Flow**: The agent is designed to have a multi-turn conversation with the user. It will first ask for the number of news items to find, then present the headlines with financial data, and finally ask the user which headline they are interested in for a more detailed summary.
- **Strict Instructions and Workflow**: The agent is given a very specific set of instructions and a strict workflow to follow. This ensures that the agent stays on topic and provides information in a consistent and structured manner.

## Code Breakdown

### `get_financial_context` function

This function takes a list of stock tickers as input and returns a dictionary containing the formatted financial data for each ticker. It uses the `yfinance` library to fetch the data and handles errors gracefully for invalid tickers.

### `root_agent`

The main agent is an `Agent` instance with the following key configurations:

- **`name`**: `ai_news_chat_assistant`
- **`model`**: `gemini-2.0-flash-live-001`
- **`instruction`**: A detailed set of instructions that define the agent's persona, workflow, and rules.
- **`tools`**: A list of tools that the agent can use, including the built-in `google_search` tool and the custom `get_financial_context` tool.

### Running the Agent

The lesson provides instructions on how to run the agent using the ADK Web UI. You will start a local server and interact with the agent in your browser.
