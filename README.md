# 💻 Code Complexity Analyzer

An **AI-powered Code Complexity Analyzer** that evaluates source code using static analysis and machine learning to classify its complexity as **Easy**, **Medium**, or **Hard**. The project supports multiple programming languages and provides detailed metrics, visualizations, and actionable suggestions to improve code quality.

---

## 🚀 Features

- 🤖 **Machine Learning-Based Classification**
  - Uses a trained **Random Forest** model to classify code complexity.

- 📊 **Static Code Analysis**
  - Extracts important software metrics including:
    - Lines of Code (LOC)
    - Number of Loops
    - Number of Conditional Statements
    - Number of Functions
    - Maximum Nesting Depth
    - Cyclomatic Complexity

- 🌐 **Multi-Language Support**
  - Python
  - C
  - C++
  - Java

- 📈 **Interactive Dashboard**
  - Complexity score visualization
  - Metric cards
  - Charts
  - Code preview
  - Improvement suggestions

- 💡 **Smart Code Insights**
  - Detects overly complex code patterns
  - Provides recommendations for refactoring and improving maintainability.

- 🖥️ **Multiple Interfaces**
  - Command Line Interface (CLI)
  - Streamlit Web Application
  - Flask Web Application

---

# 🏗️ Project Architecture

```
                    User
                      │
      ┌───────────────┴───────────────┐
      │                               │
  Streamlit UI                  Flask UI
      │                               │
      └───────────────┬───────────────┘
                      │
               Code Analyzer
       ┌──────────────┴──────────────┐
       │                             │
Python AST Analyzer         Generic Regex Analyzer
       │                             │
       └──────────────┬──────────────┘
                      │
          Feature Extraction
                      │
          Random Forest Classifier
                      │
       Complexity Classification
                      │
     Dashboard & Improvement Tips
```

---

# 📂 Project Structure

```
code-complexity-analyzer/
│
├── analyzer/
│   ├── python_analyzer.py
│   ├── generic_analyzer.py
│   └── __init__.py
│
├── app/
│   ├── cli.py
│   └── web_app.py
│
├── flask_app/
│   ├── app.py
│   ├── templates/
│   └── static/
│
├── model/
│   ├── predictor.py
│   ├── train_model.py
│   ├── model.pkl
│   └── accuracy.json
│
├── data/
│   └── dataset.csv
│
├── docs/
│   ├── PRD.md
│   └── TRD.md
│
├── main.py
└── README.md
```

---

# ⚙️ Technology Stack

| Category | Technologies |
|-----------|--------------|
| Language | Python 3.8+ |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas |
| Model Serialization | Joblib |
| Web Framework | Flask |
| Dashboard | Streamlit |
| Static Analysis | Python AST, Regular Expressions |
| Visualization | Streamlit Charts |
| Version Control | Git & GitHub |

---

# 📊 Extracted Metrics

The analyzer extracts six key software engineering metrics.

| Metric | Description |
|---------|-------------|
| Lines of Code | Total lines in the source file |
| Loops | Number of `for` and `while` loops |
| Conditions | Number of conditional statements |
| Functions | Total functions or methods |
| Nesting Depth | Maximum nested block depth |
| Cyclomatic Complexity | Complexity of control flow |

---

# 🤖 Machine Learning Model

The project uses a **Random Forest Classifier** trained on a custom dataset of software metrics.

### Input Features

- Lines of Code
- Loops
- Conditions
- Functions
- Nesting Depth
- Cyclomatic Complexity

### Output Classes

- 🟢 Easy
- 🟡 Medium
- 🔴 Hard

The application also applies rule-based validation to improve prediction accuracy for edge cases.

---

# 🌐 Supported Languages

| Language | Analysis Method |
|----------|-----------------|
| Python | AST Parsing |
| C | Regex Analysis |
| C++ | Regex Analysis |
| Java | Regex Analysis |

---

# 📈 Dashboard Features

The web interface includes:

- Code Preview
- Complexity Classification
- Complexity Score
- Software Metrics Dashboard
- Interactive Charts
- Improvement Suggestions

---

# 💡 Example Analysis

Input:

```python
for i in range(10):
    if i % 2 == 0:
        print(i)
```

Output:

```
Complexity : Easy

Metrics
-------
Lines               : 2
Loops               : 1
Conditions          : 1
Functions           : 0
Nesting Depth       : 2
Cyclomatic          : 3

Suggestions
-----------
• Consider organizing logic into functions.
• Keep nesting depth low for better readability.
```

---

# 🛠️ Installation

## 1. Clone the repository

```bash
git clone https://github.com/yourusername/code-complexity-analyzer.git

cd code-complexity-analyzer
```

## 2. Create a virtual environment

### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

### Linux / macOS

```bash
python3 -m venv venv

source venv/bin/activate
```

---

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

## Command Line

```bash
python main.py
```

---

## Streamlit Application

```bash
streamlit run app/web_app.py
```

---

## Flask Application

```bash
python flask_app/app.py
```

Open your browser:

```
http://127.0.0.1:5000
```

---

# 📖 How It Works

1. User uploads a source code file.
2. Language is automatically detected.
3. Static analysis extracts software metrics.
4. Metrics are passed to the trained Random Forest model.
5. Complexity is classified.
6. Rule-based validation refines predictions.
7. Dashboard displays metrics, score, and recommendations.

---

# 📸 Screenshots

> Add screenshots of:

- Home Page
- Upload Interface
- Dashboard
- Complexity Result
- Metrics Visualization
- Flask UI
- Streamlit UI

Example:

```
screenshots/
├── home.png
├── dashboard.png
├── result.png
├── flask.png
└── streamlit.png
```

---

# 🎯 Future Enhancements

- Support additional programming languages
- GitHub repository analysis
- Batch analysis of multiple files
- PDF report generation
- Code quality trends
- AI-powered refactoring suggestions using LLMs
- VS Code extension
- Docker deployment
- CI/CD integration

---

# 👨‍💻 Author

**Prathamesh Tashildar**

Final Year B.E. Artificial Intelligence & Machine Learning Student

Interested in:
- Machine Learning
- Software Engineering
- Static Code Analysis
- AI Applications
- Full-Stack AI Systems

---

# 📄 License

This project is licensed under the MIT License.

Feel free to use, modify, and contribute to this project.