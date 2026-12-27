# Personal Chef AI Agent

An AI agent that suggests recipes from the leftover ingredients you have at home. It searches the web for matching recipes and can walk you through the instructions.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jaiaakash5607/personal_chef_ai_agent/blob/main/chef_ai_agent.ipynb)

## Features

- **Recipe suggestions** based on the ingredients you list
- **Live web search** using Tavily
- **Conversation memory** within a session, so you can ask follow-up questions
- **Input experiments:** cells for uploading a PNG image and recording 5 seconds of audio (not yet connected to the agent)

## How it works

```
Your ingredients -> LangChain agent (gpt-5-nano) -> web_search tool (Tavily) -> recipe suggestions
                          |
                   InMemorySaver (chat history)
```

## Tech stack

- Python, Jupyter Notebook
- LangChain and LangGraph
- OpenAI `gpt-5-nano`
- Tavily Search API

## Setup

1. Clone the repository

   ```bash
   git clone https://github.com/jaiaakash5607/personal_chef_ai_agent.git
   cd personal_chef_ai_agent
   ```

2. Install dependencies

   ```bash
   pip install langchain langchain-openai langgraph tavily-python python-dotenv ipywidgets sounddevice scipy tqdm jupyter
   ```

3. Create a `.env` file in the project folder

   ```
   OPENAI_API_KEY=your_openai_key
   TAVILY_API_KEY=your_tavily_key
   ```

4. Start the notebook

   ```bash
   jupyter notebook chef_ai_agent.ipynb
   ```

## Usage

Run the cells in order, then edit the message to match your ingredients:

```python
config = {"configurable": {"thread_id": "1"}}

response = agent.invoke(
    {"messages": [HumanMessage(content="I have some leftover chicken and rice. What can I make?")]},
    config
)

print(response['messages'][-1].content)
```

Reuse the same `thread_id` to continue the conversation.

**Note:** audio recording needs a local microphone, so that cell will not work in Google Colab.

## Roadmap

- Send the uploaded image to the agent to detect ingredients
- Send recorded audio to the agent for voice input
- Add a simple web interface
