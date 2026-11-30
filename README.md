# Employee AI Assistant

An AI-powered Telegram assistant designed to help employees get answers to their inquiries using Google Gemini and a structured knowledge base.

## Project Overview

This project uses n8n to automate employee inquiry processing through a Telegram bot. Google Gemini is integrated to generate relevant responses based on a structured knowledge base.

## Features

- Telegram-based employee interaction.
- AI-powered responses using Google Gemini.
- Automated workflows using n8n.
- Knowledge base containing 95 questions and answers.
- Covers Human Resources (HR), Information Technology (IT), and Finance inquiries.
- JavaScript-based question processing and knowledge retrieval.

## Technologies Used

- n8n
- Google Gemini
- Telegram Bot API
- JavaScript
- Knowledge Base

## Workflow

1. Employees send questions through Telegram.
2. n8n receives and processes incoming messages.
3. The workflow retrieves relevant information from the knowledge base.
4. Google Gemini helps generate an appropriate response.
5. The assistant sends the response back through Telegram.

## Project Files

- `employee-ai-assistant.json`: Exported n8n workflow.

## Notes

This repository contains the exported workflow for educational and portfolio purposes. API credentials and sensitive configuration must be added separately.
