# 🤖 CrewAI Multi-Agent Apps: Course Generator & Project Planner

Two AI-powered **Streamlit** apps built with **[CrewAI](https://www.crewai.com/)** and **Google Gemini**. Each one shows a different way that multiple AI agents can work together:

| App | What it does | CrewAI Process |
|-----|--------------|----------------|
| 🎓 **AI Course Content Generator** | Turns a course name into student-friendly course content | **Sequential**: agents work one after another |
| 📋 **AI Project Planner** | Turns a project idea into a full software project plan | **Hierarchical**: a manager agent delegates to specialists |

---

## ✨ Features

- 🧠 **Multi-agent collaboration** using CrewAI
- 🔁 Examples of both **sequential** and **hierarchical** agent workflows
- ⚡ Powered by **Google Gemini** models
- 🌐 Clean **Streamlit** web interfaces
- 📥 **Download** the generated content as a `.txt` file
- 🔐 API key loaded securely from a `.env` file

---

## 🎓 App 1: AI Course Content Generator

Enter a course name (for example, *"Generative AI and Agentic AI"*), and two agents work in sequence:

```
Course Name ──► 🔍 Course Researcher ──► ✍️ Course Content Writer ──► Final Course Content
```

| Agent | Role |
|-------|------|
| 🔍 **Course Researcher** | Finds the important topics, the skills students will gain, and practical project ideas |
| ✍️ **Course Content Writer** | Uses the research to write simple, student-friendly course content |

**Output includes:** Course Introduction · Course Highlights · Important Topics · Skills Students Will Learn · Project Ideas · Final Student-Friendly Summary

---

## 📋 App 2: AI Project Planner

Describe a software project (for example, *"Online Food Delivery Application"*), and a **manager agent** delegates the work to three specialists, then combines their results:

```
                         ┌──► 💼 Business Analyst
Project Description ──► 🧑‍💼 Manager ──► 🏗️ Technical Architect ──► Final Project Plan
                         └──► 📅 Project Planner
```

| Agent | Role |
|-------|------|
| 💼 **Business Analyst** | Business requirements, users, and application features |
| 🏗️ **Technical Architect** | Architecture, technologies, database, and APIs |
| 📅 **Project Planner** | Development modules, milestones, testing, and deployment |

**Output includes:** Project Overview · Business Requirements · Users · Features · Technical Architecture · Technologies · Database Design · API Requirements · Development Modules · Milestones · Testing Plan · Deployment Plan · Final Summary

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| [Python](https://www.python.org/) | Programming language |
| [CrewAI](https://www.crewai.com/) | Multi-agent orchestration framework |
| [Google Gemini](https://ai.google.dev/) | Large language model powering the agents |
| [Streamlit](https://streamlit.io/) | Web interface |
| [python-dotenv](https://pypi.org/project/python-dotenv/) | Loads environment variables from `.env` |

---

## 📁 Project Structure

```
Crew-AI-App/
├── app.py                        # 🎓 Course Content Generator (Streamlit UI)
├── main.py                       # Course generator agents, tasks, and crew (sequential)
├── project_planning_ui.py        # 📋 Project Planner (Streamlit UI)
├── project_planning_service.py   # Project planner agents, task, and crew (hierarchical)
├── requirements.txt              # Python dependencies
├── .gitignore                    # Keeps .env out of Git
└── .env                          # Your API key (create this yourself, never commit it!)
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/Crew-AI-App.git
cd Crew-AI-App
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Get a Gemini API key

Create a free API key at [Google AI Studio](https://aistudio.google.com/app/apikey).

### 5. Add your API key

Create a `.env` file in the project root:

```env
GEMINI_API_KEY=your_api_key_here
```

### 6. Run an app

**🎓 Course Content Generator**

```bash
streamlit run app.py
```

**📋 AI Project Planner**

```bash
streamlit run project_planning_ui.py
```

Each app opens in your browser at **http://localhost:8501**.

> ⏳ Multi-agent runs make several LLM calls, so generating a result can take a minute or more. The hierarchical Project Planner usually takes the longest. You can watch the agents work in the terminal, because `verbose=True` is turned on.

---

## ⚙️ Configuration

To change the Gemini model, edit the `model` value in `main.py` and `project_planning_service.py`:

```python
llm = LLM(
    model="gemini-2.5-flash",   # change to any available Gemini model
    api_key=gemini_api_key
)
```

You can also customize each agent's `role`, `goal`, and `backstory`, or each task's `description` and `expected_output`, to change what the agents produce.

---

## 🧠 Sequential vs. Hierarchical: What's the Difference?

| | Sequential (`app.py`) | Hierarchical (`project_planning_ui.py`) |
|---|---|---|
| **Flow** | Tasks run in a fixed order | A manager LLM decides who does what |
| **Tasks** | One task per agent | One big task, delegated by the manager |
| **Best for** | Simple, predictable pipelines | Complex work that needs coordination |
| **Setup** | `process=Process.sequential` | `process=Process.hierarchical` + `manager_llm` |

---

## 🔮 Ideas for Improvement

- Download results as **Markdown** or **PDF** instead of plain text
- Add web search tools so the researcher agent can use up-to-date information
- Show each agent's progress live in the UI
- Combine both apps into one multi-page Streamlit app
- Let users choose the Gemini model from the UI

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to fork the repo and open a pull request.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

⭐ If this project helped you learn CrewAI, give it a star!
