
# MultiMongo AI

### Multilingual (Indian-Language) Natural Language Interfaces to MongoDB

## Problem ID
BD-45

## Project Overview
MultiMongo AI is a multilingual natural language interface that allows users to interact with MongoDB databases using questions written directly in Telugu, Hindi, Tamil, Malayalam and English.

It converts natural-language questions into MongoDB aggregation pipelines using Qwen2.5-1.5B-Instruct and executes them on MongoDB Atlas.

## Technologies Used
- Python
- Qwen2.5-1.5B-Instruct
- Hugging Face Transformers
- MongoDB Atlas
- PyMongo
- Gradio
- Google Colab

## Supported Languages
- Telugu
- Hindi
- Tamil
- Malayalam
- English

## Dataset
DocSpider dataset, based on the Spider text-to-SQL benchmark.

## Project Features
- Direct multilingual question input
- Natural-language-to-MongoDB pipeline generation
- MongoDB aggregation execution
- Pipeline validation
- Interactive Gradio interface

## How to Run
1. Open the project notebook in Google Colab.
2. Configure MongoDB credentials using Colab Secrets.
3. Run the notebook setup and model-loading cells.
4. Launch the Gradio interface.
5. Enter a question in a supported language.

## Project Notebook
MultiMongo_AI_Final_Demo.ipynb

## Team
BD-45 – Big Data Analytics
