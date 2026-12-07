# gemini-student-study-builder
this a problem and solved by using google sheets, gemini and google sheets
# AI Student Study Coach & Motivator (Make.com + Gemini)

An automated academic support workflow built with **Make** and **Google Gemini 2.5 Flash**. The automation monitors student exam scores in Google Sheets, identifies students who need academic support, generates personalized study and exam-hall strategies using AI, and updates each student's row automatically.

## Tech Stack
- **Automation Platform:** Make (formerly Integromat)
- **AI Model:** Google Gemini (`Gemini 2.5 Flash`)
- **Database & Output:** Google Sheets

## How the Workflow Works
1. **Trigger (`Google Sheets - Watch New Rows`):** Monitors the `students marks list` spreadsheet for student names and exam scores.
2. **AI Study Plan Generation (`Google Gemini AI - Simple Text Prompt`):** Reads each student's name and marks, then generates a tailored, encouraging action plan covering how to study, exam approach, examination-hall strategy, and passing tips.
3. **Sheet Update (`Google Sheets - Update a Row`):** Dynamically maps the row number (`__ROW_NUMBER__`) and writes the generated AI study guide back into the `ai content` column.

## Workflow Architecture
![Make Workflow Screenshot](<YOUR_SCREENSHOT_NAME.png>)

## How to Use This Blueprint
1. Download the `.json` blueprint file from this repository.
2. Open Make and create a **New Scenario**.
3. Click **`...` (More)** on the bottom toolbar → **Import Blueprint** and upload the `.json` file.
4. Connect your own Google Sheets and Google Gemini accounts, select your spreadsheet, and run the scenario.
