# LangGraph Greeting Workflow 👋

## 📌 Project Overview

This is a beginner-friendly project built using **LangGraph** to understand the basic concepts of graph-based workflows in Python.

The project takes a person's name as input, processes it through a greeting node, and generates a personalized greeting message.

It demonstrates how to create a simple workflow using `StateGraph`, nodes, edges, and state management in LangGraph.

## 🛠️ Technologies Used

- Python
- LangGraph
- TypedDict

## ⚙️ How It Works

The workflow follows these steps:

1. **START:** The workflow begins.
2. **State:** Receives the user's name.
3. **Greeting Node:** Extracts the name and generates a greeting message.
4. **END:** The workflow finishes and returns the updated state.

## 🔄 Workflow Architecture

```text
       START
         |
         v
    Greeting Node
         |
         v
        END
```

## 💻 Source Code

```python
from langgraph.graph import StateGraph, START, END
from typing import TypedDict

class State(TypedDict):
    name: str
    greeting: str

def greeting_node(state: State):
    name = state["name"]
    greeting = f"Hello {name}, how are you?"
    return {"greeting": greeting}

builder = StateGraph(State)

builder.add_node("greeting", greeting_node)

builder.add_edge(START, "greeting")
builder.add_edge("greeting", END)

graph = builder.compile()

result = graph.invoke({"name": "rahul"})

print(result)

print(graph.get_graph().draw_ascii())

print(graph.get_graph().draw_mermaid_png(
    output_file_path="graph.png"
))
```

## 📤 Output

```python
{
    'name': 'rahul',
    'greeting': 'Hello rahul, how are you?'
}
```

The workflow also generates a visual graph named `graph.png`.

## 📂 Project Structure

```text
LangGraph-Greeting/
│
├── main.py
├── graph.png
├── requirements.txt
└── README.md
```

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Create Virtual Environment

```bash
python -m venv myenv
```

### 3. Activate Environment

Windows:

```bash
myenv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install langgraph
```

For graph visualization, install:

```bash
pip install grandalf
```

### 5. Run the Project

```bash
python main.py
```

## 📚 Key Concepts Learned

- **StateGraph:** Creates a graph-based workflow.
- **TypedDict:** Defines the structure of the state.
- **Nodes:** Represent individual processing functions.
- **Edges:** Define the execution flow between nodes.
- **START:** Represents the starting point.
- **END:** Represents the ending point.
- **compile():** Builds the executable graph.
- **invoke():** Executes the workflow with input data.

## 🎯 Learning Objective

The main objective of this project is to understand how LangGraph manages shared state and executes workflows through nodes and edges.

This is the foundation for building more advanced AI agent workflows using LangGraph.

---

**Author:** Rupali Bhariya

**Topic:** Learning LangGraph – Basic Workflow Implementation