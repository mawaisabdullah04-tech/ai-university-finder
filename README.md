# ai-university-finder
AI agent built with n8n, Gemini, and Tavily that helps students find university programmes in their own field. Enter your degree, CGPA, language proof, country, and budget to get matches with fees, deadlines, scholarships, and documents, then download them as a PDF.

## Features
1. Matches programmes to degree, field, country, and budget
2. Shows fees, deadlines, scholarships, and documents
3. Download results as PDF

## How it works
Form → AI Agent (Gemini + Tavily) → Build result page → Show and download

## Setup
1. Import university-finder.json into n8n.
2. Install the Tavily node.
3. Add your own Gemini and Tavily API keys.

## Screenshots
1. workflow.png
2. form1.png
3. form2.png
4. results1.png
5. results2.png

## Limitations
AI results can be wrong. Always check the official university page.
Student details are sent to Google and Tavily.
Free API limits apply.

## Author
Muhammad Awais Abdullah
