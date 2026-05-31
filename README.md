# Earnings Call Evasive Signal Detection

## Overview

This project uses generative AI to detect possible evasive communication signals in earnings call transcript excerpts. The goal is not to prove dishonesty, but to identify transcript sections that may contain vague language, hedging, future-focused redirection, partial explanations, or positive reframing.

The project is designed as a first-pass screening tool that can help analysts, investors, or financial researchers review long earnings call transcripts more efficiently.

## Objective

The goal of this project was to build a structured workflow for analyzing earnings call transcripts and classifying excerpts by communication clarity.

The model output includes:

- Evasiveness label
- Evasiveness score
- Main signal type
- Evidence quote
- Reasoning
- Confidence level

## Data Source

The data was collected from earnings call transcripts from Seeking Alpha.

The final dataset includes:

- 30 earnings call transcripts
- 150 transcript excerpts
- 5 excerpts per transcript
- Approximately 400 words per excerpt

## Project Files

- `evasive_signal_analysis.ipynb`: Main analysis notebook
- `evasive_signal_final_report.docx`: Final written project report
- `README.md`: Project summary and documentation
- `requirements.txt`: Python package requirements
- `.gitignore`: Files and folders excluded from Git tracking

## Methods Used

- PDF transcript collection
- Text extraction
- Text cleaning
- SQLite database storage
- Fixed-size excerpt creation
- Generative AI classification
- JSON output parsing
- Label and score distribution analysis
- Visualization of evasive signal patterns

## Key Findings

- Most transcript excerpts were classified as Medium evasiveness.
- The final label distribution was 15 Low, 112 Medium, and 23 High.
- The most common signal type was future-focused redirection.
- Other common signal types included hedging and partial explanation.
- Evasive signals appeared across different transcript positions rather than only in one section.

## Tools Used

- Python
- OpenAI API
- SQLite
- pandas
- matplotlib
- seaborn
- JSON

## Key Skills Demonstrated

- GenAI text analysis
- Prompt engineering
- Earnings call transcript processing
- SQLite database workflow
- Structured JSON output design
- Model result cleaning and analysis
- Data visualization
- Financial communication analysis
- Ethical interpretation of AI output

## Limitations

Evasiveness is subjective, and some language may sound vague because of legal, regulatory, or business disclosure limits. The model classifications should be used as screening results, not as final judgments about a company or executive.

The project also used fixed-size excerpts instead of exact Q&A sections because transcript structures were not always consistent.

## Future Improvements

- Add human-labeled validation data
- Improve transcript section parsing
- Add more transcripts
