# AI Study Assistant

## Overview

AI Study Assistant is a simple command-line application built using Python, LangChain, and Google's Gemini API. The application allows users to interact with a Large Language Model (LLM) through different study-oriented features such as concept explanation, text summarization, and quiz generation.

The project demonstrates how to integrate an LLM API into a Python application and process user input to generate AI-powered responses.

---

## Features

### 1. Explain a Concept

Provides a clear explanation of any concept entered by the user.

**Example Input:**

```
What is recursion?
```

**Example Output:**

```
Recursion is a programming technique where a function calls itself...
```

### 2. Summarize Text

Generates a concise summary of a given paragraph or article.

### 3. Generate Quiz Questions

Creates multiple quiz questions based on a topic provided by the user.

### Additional Features

* Handles empty user inputs gracefully.
* Maintains chat history during the session.
* Interactive menu-driven interface.
* Uses Gemini 2.5 Flash through LangChain.

---

## Technologies Used

* Python
* LangChain
* Google Gemini API
* python-dotenv

---

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd AI-Study-Assistant
```

### 2. Install Dependencies

```bash
pip install langchain-google-genai
pip install python-dotenv
```

### 3. Configure API Key

Create a `.env` file in the project directory:

```env
GOOGLE_API_KEY=YOUR_API_KEY
```

---

## Running the Application

Run the following command:

```bash
python app.py
```

---

## Usage

After starting the application, select one of the available features:

```text
1. Explain Concept
2. Summarize Text
3. Generate Quiz Questions
4. Exit
```

Enter your text or topic when prompted, and the AI assistant will generate a response.

---

## Example

### Input

```text
Choose feature: 1
You: What is Machine Learning?
```

### Output

```text
Machine Learning is a branch of Artificial Intelligence that enables
computers to learn patterns from data and make predictions without
being explicitly programmed.
```

---

## Project Structure

```text

```

---

## Future Improvements

* Web interface using HTML/CSS
* Markdown rendering
* Loading animation
* Export responses to files
* Additional study tools such as flashcards and study-plan generation

---


AI & Machine Learning
