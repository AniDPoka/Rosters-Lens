# Roster Lens

Roster Lens is a web app for HR spreadsheets, including messy ones. You upload a file, approve the clean-up it suggests, and then ask questions about the data in plain English or look at a dashboard.

Live app: [roster-lens.streamlit.app](https://roster-lens.streamlit.app)

## Cleaning the file

The app finds the real table inside the sheet. It skips title rows, blank rows, repeated headings and "Total" rows. It turns text such as `$52,000`, `52k` or `3 Mar 2021` into real numbers and dates, and it makes labels consistent, so `Y` and `yes` become `Yes`, and `sales` and `SALES` become `Sales`.

Each proposed fix has a tick box, and nothing changes until you approve it. The uploaded file itself is never modified. If you ask, an AI model also explains what each column means and suggests labels that mean the same thing, such as `HR` and `Human Resources`.

## Asking questions

You type a question such as "Which department has the highest turnover?" An AI agent picks from seven analysis tools (count, average, rate, trend, comparison, describe, and a driver scan), runs them, and explains the result. The driver scan answers "what is linked to people leaving?" by comparing every column and rating the evidence for each gap as strong, some or weak.

Under every answer, a "How I got this" panel lists the steps and the exact figures used.

## Charts and dashboard

Answers that compare groups come with a chart: bars for comparisons and a line for trends over time. Each chart can be downloaded as a picture.

The dashboard is built from the cleaned data without any AI calls. It shows headline numbers, headcount, the outcome rate and averages by a category you choose, people per year, and the factors most linked to the chosen outcome. You can pin a chart from an answer to the dashboard, or type a request such as "average income by gender" into the "Add any chart" box. The AI only picks the calculation. pandas does it, under the same privacy rules.

The look is frosted glass in blue and white. The colours are in `.streamlit/config.toml` and the styling is at the top of `app.py`.

## How it is built

Every figure in an answer is compared with the calculated results. If one can't be traced, the agent gets one chance to correct itself, and any figure that still doesn't match is flagged on screen. You can also download a session report with every question, answer and calculation.

The AI never does the maths. pandas code calculates every number; the AI decides which calculation to run and puts the result into words.

Cleaning uses fixed rules, so the same file always cleans the same way. AI is used only for judgement calls, and its suggestions are labelled as AI suggestions.

Columns with names, emails, IDs or managers are detected and kept away from the AI and from the analysis. Nothing goes to the AI until you have checked that list and either ask for suggestions or ask a question. The AI receives column names, example values from non-personal columns, and results for groups. It never receives individual rows. Groups of fewer than five people are left out of results, label included. Filters that would leave out only a few people are refused, so nobody can work out a small group by subtraction.

Fixes that could delete real people, such as removing identical rows from a file with no ID column, are offered unticked with a warning.

The agent is told to say when the data can't answer a question, and not to claim causes from patterns.

## Limits

- It reads Excel and CSV files with one table per sheet. Reports with merged cells or several tables on one sheet may not be understood.
- The AI runs on Groq's free tier. Groq says it does not train on what is sent, but the data still leaves the app, so only use the public demo with sample or non-confidential files. The free tier also has daily limits, and the demo stops answering when they run out.
- Text from a file is always shown as plain text. AI answers can't contain pictures or links, so a booby-trapped file can't make the AI send figures to another website. Excel files are opened with `defusedxml`. AI use is capped per visit and per hour, so one person can't use up the shared allowance.
- Uploaded files are not saved or shared. They stay in your own browser session and are gone when you close the page. The app sends no usage statistics.
- AI answers can be wrong. Check the "How I got this" panel before relying on a figure.
- Rates and averages for small groups are unreliable. The small-group rule lowers the chance of working out something about one person by combining several questions, but it doesn't remove it.
- Without a leaving-date column, "Years since" columns count up to today, so for people who have left they don't show length of service. If the file has a leaving date, the app offers a "Years of service" column that stops there.
- The demo data is fictional (see below). Hire Date, Employee Name and Work Email were added for the demo.

## Demo data

The demo uses IBM's HR Analytics Employee Attrition dataset: 1,470 fictional employees made up by IBM data scientists, with 35 columns such as job role, overtime, income, satisfaction scores and whether the person left. It's the same dataset that is widely shared on Kaggle. Source: [IBM/employee-attrition-aif360](https://github.com/IBM/employee-attrition-aif360) (Apache License 2.0). The original file is kept unchanged in `data/ibm_hr_attrition.csv`.

Real HR exports are rarely clean, so `data/make_messy_sample.py` turns it into `ibm_hr_messy.xlsx`. The messy version has title rows, blank rows, a repeated heading, a Total row, duplicated people, salaries written as `$5,993` or `5,993 USD`, Yes/No written five ways, and `R&D` next to `Research & Development`. The script also adds made-up names and emails, so you can see personal columns being withheld, and a hire date worked out from years at the company.

None of the mess loses real information. Once the suggested fixes are approved, the data matches IBM's original exactly: 1,470 people, 237 leavers (16.1%), and every salary. `tests.py` checks this.

In this data, Sales Representatives leave most often (39.8%, against 2.5% for Research Directors), and people who work overtime leave at 30.5%, against 10.4% for those who don't.

## Run it yourself

1. Fork this repository.
2. Create a free Groq API key at [console.groq.com/keys](https://console.groq.com/keys). You don't need a card.
3. Deploy on [Streamlit Community Cloud](https://share.streamlit.io) with `app.py` as the main file, and add `GROQ_API_KEY = "your-key"` under the app's Secrets.

## Files

- `app.py`: the web page, charts and dashboard
- `agent.py`: the AI agent loop, which picks tools and checks the answer
- `cleaner.py`: reads files, finds problems, applies approved fixes and detects personal columns
- `tools.py`: the analysis tools the agent can call, with the privacy rules
- `tests.py`: checks for the cleaning rules, the tools and the agent loop. Run `python tests.py` (no AI key needed).
- `.streamlit/config.toml`: the colour theme
- `data/`: IBM's original data, the script that makes the messy demo file, and a small file the tests use

## Built with

Python, Streamlit, the Groq API (tool calling and JSON output with open-weight models), pandas and Altair.
