# ai-university-finder
AI agent built with n8n, Gemini and Tavily that helps students find university programmes in their own field. Enter your degree, CGPA, language proof, country and budget to get matches with fees, deadlines, scholarships and documents, then download them as a PDF.

## Features
- Matches programmes to degree, field, country and budget
- Shows fees, deadlines, scholarships and documents
- Download results as PDF

## How it works
Form → AI Agent (Gemini + Tavily) → Build result page → Show and download

## Setup
1. Import university-finder.json into n8n.
2. Install the Tavily node.
3. Add your own Gemini and Tavily API keys.

## Limitations
AI results can be wrong. Always check the official university page.
Student details are sent to Google and Tavily.
Free API limits apply.

## Author
Muhammad Awais Abdullah
