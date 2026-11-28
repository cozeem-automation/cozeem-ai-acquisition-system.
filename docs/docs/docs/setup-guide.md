Setup Guide

1. Requirements

Before importing the workflow, prepare:

- An n8n instance.
- A Google account.
- A Google Spreadsheet.
- Google Sheets credentials configured in n8n.
- The exported workflow JSON file.

2. Google Sheets Preparation

Create a spreadsheet named:

"Cozeem_Acquisition_System"

Create these eight worksheet tabs:

1. App_Profile
2. Audience_Segments
3. Research_Evidence
4. Campaign_Strategies
5. Campaign_Assets
6. Campaign_Distribution
7. Campaign_Performance
8. Performance_Insights

Use the column headers documented in the project README and configure the initial application profile and research records.

3. Import the Workflow

1. Open your n8n instance.
2. Navigate to the Workflows section.
3. Select Import from File.
4. Choose "cozeem-ai-acquisition-system.json".
5. Open the imported workflow.

4. Configure Credentials

Reconnect the required Google Sheets credentials.

If using the optional Grok AI component, configure its credentials separately.

Never store API keys or credentials directly in exported workflow files.

5. Configure Google Sheets Nodes

Review each Google Sheets node and select the correct spreadsheet and worksheet.

Check:

- Spreadsheet selection.
- Worksheet selection.
- Column mapping.
- Matching columns for Append or Update Row operations.

6. Test the Workflow

Use the Manual Trigger to execute the workflow.

Check each stage and confirm that:

- Research records are retrieved.
- Audience intelligence is generated.
- Audience segments are saved.
- Campaign strategies are generated.
- Campaign assets are created.
- Distribution tasks are generated.
- Performance records are stored.
- Performance insights are generated.

7. Important Notes

This is a demonstration workflow using a fictional application called FlowPilot.

Research records, audience hypotheses and campaign recommendations require independent validation.

No real campaign publication or advertising results are implied.

Performance analysis requires actual campaign metrics to be entered or integrated.
