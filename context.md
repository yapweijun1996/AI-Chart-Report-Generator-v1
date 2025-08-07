# Project Context: Gemini AI Report Generator

This document outlines the architecture, workflow, and logic of the `ai_report.html` page. Its purpose is to provide a shared understanding for discussing and improving the project.

## 1. Project Overview

The Gemini AI Report Generator is a single-page web application designed to automatically analyze raw CSV data and generate a dynamic, interactive report. It uses AI to interpret the data, suggest visualizations, create charts, and provide natural language summaries of the findings.

The user provides CSV data, and the application orchestrates a series of AI-driven and local processing steps to produce a comprehensive report with tables, charts, and textual explanations.

## 2. Core Workflow & Logic

The application follows a sequential workflow, triggered when CSV data is received from a parent window or when the "Run Demo Data" button is clicked.

**Step 1: Initial Data Load (`initialLoad`)**
-   The raw CSV text and a report title are received.
-   The raw CSV is rendered into two separate tables for debugging and user reference (`renderCsvForDebug` and `renderRawCsvDataTable`).
-   The data is parsed and cleaned using a local function (`parseAndCleanCsv`), which identifies headers and converts data into a structured JSON array. This "clean data" is cached in the `window.cleanDataCache` variable.
-   The clean data is rendered into the main interactive "Table Data" DataTable.
-   **AI Interaction:** An AI agent (`aiAgentSuggestChartTypes`) is called to analyze the data headers and a sample. It returns a suggested list of chart types (e.g., `["bar", "pie"]`) that would be most insightful.
-   The UI checkboxes for chart selection are automatically checked based on the AI's suggestions.
-   The application automatically proceeds to the next step after a 2-second delay.

**Step 2: Report Generation (`runReportGeneration`)**
-   This function is the main orchestrator for generating the charts and summary. It iterates through each chart type selected in the UI.
-   **For each selected chart:**
    1.  **AI Decides Aggregation (`aiAgentDecideAggregation`):** The AI is asked to determine the best way to aggregate the data *specifically for this chart type*. It returns a `groupKey` (e.g., "Category") and an `aggregations` object (e.g., `{ "Sales": "sum" }`).
    2.  **Data is Aggregated (`groupByAndAggregate`):** The clean data is processed based on the AI's instructions from the previous step.
    3.  **AI Generates Chart Config (`aiAgentGenerateChartConfig`):** The newly aggregated data is sent to another AI agent, which returns a complete Chart.js JSON configuration object for rendering the chart.
    4.  **Render Chart & Aggregated Table:** The Chart.js config is used to render the chart (`renderChart`). **Critically, the aggregated data is also used to render the "Aggregated Summary Table" (`renderAggregatedTable`).**

-   **Step 3: Final Explanation (`aiAgentGenerateExplanation`)**
    -   After all charts are generated, all the successful Chart.js configurations and the original *clean* (un-aggregated) data are sent to a final AI agent.
    -   This agent uses Chain-of-Thought reasoning to produce a comprehensive, natural language summary of all the charts and data.
    -   The summary is rendered as Markdown in the "Explanation" panel.

## 3. Identified Logical Flaw: The Aggregated Summary Table

The current logic for the "Aggregated Summary Table" is flawed, which leads to the data integrity issues you observed.

-   **The Problem:** The aggregation logic is executed *inside the loop* for chart generation. The `renderAggregatedTable` function is called on every iteration, completely overwriting the previous table's content.
-   **The Consequence:** The final table displayed to the user is merely the aggregation performed for the **very last chart** in the generation sequence. It does not represent a holistic summary of the data.
-   **Symptoms of the Flaw:**
    1.  **Column Mismatch:** The table's grouping and columns are arbitrary and depend entirely on what the AI thought was best for the last chart (e.g., it might be grouped by "Product" when a summary by "Category" would be more logical).
    2.  **Incorrect Totals:** The footer totals are calculated on this small, specific slice of aggregated data, so they will not match the totals of the full dataset.
    3.  **User Confusion:** The table's title, "Aggregated Summary Table," is misleading. It implies a general summary, but it delivers a chart-specific, and seemingly random, aggregation.

## 4. Proposed Solution

To rectify this, we should decouple the summary table's logic from the chart generation loop.

1.  **Create a Dedicated AI Agent for Summary Aggregation:** A new function, let's call it `aiAgentCreateMasterSummary`, will be created. Its sole purpose is to devise the *most logical and comprehensive* aggregation for a general business summary. It will analyze all columns and decide on the best `groupKey` and `aggregations` for a high-level overview.
2.  **Generate the Summary Table Once:** This new function will be called only once, right after the `parseAndCleanCsv` step.
3.  **Render One Stable Table:** The resulting aggregated data will be rendered into the "Aggregated Summary Table," and it will not be overwritten by the chart generation process.

This ensures the summary table is stable, logical, and provides a true, predictable summary of the entire dataset, resolving the data mismatch and incorrect total issues.


## 5. Identified Data Cleaning Flaws (`parseAndCleanCsv`)

Further analysis of the console logs has revealed significant weaknesses in the initial data cleaning and preparation process. The current `parseAndCleanCsv` function is not robust enough, leading it to pass low-quality, noisy data to the AI agents.

-   **The Problem:** The script makes two incorrect assumptions:
    1.  That all non-data rows (footers, summaries) contain the word "total".
    2.  That all columns in the original CSV are useful and should be analyzed.
-   **The Consequences:**
    1.  **Incorrect Row Filtering:** Summary rows like `Debit Note Amount SGD` are not filtered out and are incorrectly treated as data records, skewing all subsequent calculations and AI analysis.
    2.  **Inclusion of Junk Columns:** The AI is fed useless columns like `_1`, `_2`, and other columns that are consistently empty. This "noise" reduces the quality and relevance of the AI's insights, chart suggestions, and aggregations.
-   **Symptoms of the Flaw:**
    1.  The AI may make strange grouping or aggregation choices based on irrelevant or malformed data.
    2.  The final charts and summaries may be misleading because they are based on an incomplete or incorrect understanding of the data.

## 6. Proposed Solution: Smarter Pre-Processing

To resolve these data quality issues, the `parseAndCleanCsv` function must be enhanced to perform more intelligent pre-processing *before* the data is sent to any AI agent.

1.  **Enhance Row Filtering Logic:** The row filtering mechanism will be upgraded. Instead of a simple string search for "total", it will use a more robust set of rules:
    *   It will check against a list of common summary keywords (e.g., `['total', 'debit note', 'subtotal', 'grand total']`).
    *   It will validate that data rows have a valid structure, for example, by ensuring the 'Date' column contains a value that can be interpreted as a date.

2.  **Implement Automatic Column Pruning:** A new step will be added to the function after the initial parsing. This step will automatically identify and remove useless columns from the dataset. The logic will:
    *   Detect and remove columns where every single row contains an empty or null value.
    *   Detect and remove columns with placeholder or junk names (e.g., `_1`, `_2`).

By implementing these improvements, we ensure that the AI receives only clean, high-quality, and relevant data, which will significantly improve the accuracy of the entire report generation process.