System Architecture

1. Overview

The Cozeem AI-Powered Acquisition System is a workflow automation demonstration built with n8n, JavaScript and Google Sheets.

It demonstrates a structured approach to app user acquisition, from research and audience intelligence to campaign planning and performance analysis.

2. Workflow Architecture

The system contains seven major functional stages.

Stage 1: Market Intelligence

- Retrieves application profile information.
- Retrieves research evidence.
- Normalises research records.
- Builds a structured intelligence payload.

Stage 2: Audience Intelligence

- Processes research observations.
- Identifies potential audience opportunities.
- Associates audience hypotheses with supporting evidence IDs.
- Separates observations from unvalidated hypotheses.

Stage 3: Audience Segmentation

- Prepares audience profiles.
- Defines audience problems, intent and motivations.
- Proposes acquisition channels and messaging angles.
- Saves audience records to Google Sheets.

Stage 4: Campaign Strategy Generation

- Creates audience-specific value propositions.
- Defines campaign objectives.
- Generates campaign messages.
- Proposes acquisition channels and validation metrics.

Stage 5: Campaign Asset Generation

- Creates campaign headlines.
- Generates promotional copy.
- Creates social media content.
- Assigns calls to action and content formats.

Stage 6: Campaign Distribution Planning

- Converts campaign assets into distribution tasks.
- Associates each task with its audience and channel.
- Tracks planned distribution status.

Stage 7: Performance Intelligence

- Creates performance tracking records.
- Reads stored campaign performance data.
- Calculates available performance metrics.
- Generates recommendations based on available data.

3. Data Storage Architecture

Google Sheets provides the demonstration's structured data storage.

Sheet| Function
App_Profile| Application information
Audience_Segments| Audience profiles
Research_Evidence| Research records
Campaign_Strategies| Generated strategies
Campaign_Assets| Promotional materials
Campaign_Distribution| Distribution tasks
Campaign_Performance| Performance records
Performance_Insights| Analytical outputs

4. Technology

- n8n: Workflow orchestration.
- JavaScript: Data transformation and processing.
- Google Sheets: Data storage.
- Grok: Optional AI analysis component.
- GitHub: Version control and documentation.

The demonstration includes deterministic JavaScript processing so its core audience intelligence logic does not depend on Grok returning a valid response.

5. Data Integrity

The system distinguishes between:

- Research observations.
- Unvalidated audience hypotheses.
- Proposed campaign strategies.
- Draft promotional assets.
- Planned distribution tasks.
- Actual campaign performance data.

No actual campaign results are claimed by this demonstration.

6. Future Development

Potential extensions include:

- Live app attribution integrations.
- Automated campaign publishing.
- Advertising platform integrations.
- Conversion tracking.
- Automated reporting dashboards.
- Audience and channel optimisation.
