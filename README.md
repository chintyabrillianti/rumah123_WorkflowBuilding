# Rumah123 WorkflowBuilding

AI-powered Instagram content generation workflow for Rumah123 using n8n and Google Gemini.

## Project Overview

Rumah123 WorkflowBuilding is an AI-powered workflow designed to generate Instagram carousel content from Indonesian property news articles.

The workflow collects articles from RSS feeds, filters relevant property topics, removes previously processed articles, generates Instagram content using Google Gemini, validates the output structure, and saves the results as JSON files.

This project demonstrates how AI and workflow automation can support a more efficient social media content creation process.

## Objectives

- Automate the collection of property-related news articles.
- Generate engaging Instagram carousel content for Rumah123.
- Maintain source traceability for generated content.
- Reduce duplicate article processing.
- Validate AI-generated content before human review.
- Keep human approval as part of the content publishing process.

## Technology Stack

## AI Prompt Documentation

The prompt used for Instagram content generation is documented in:

`prompts/instagram-content-generation.md`

This file contains the actual prompt implementation used in the Google Gemini API request.

| Technology | Purpose |
|---|---|
| n8n Community Edition | Workflow automation |
| Google Gemini API | AI content generation |
| JavaScript | Data filtering, processing, and validation |
| RSS Feed | News article collection |
| JSON | Output and processed article storage |

## Workflow Architecture

The workflow consists of the following stages:

1. **Manual Trigger** – Starts workflow execution.
2. **RSS Collection** – Retrieves articles from detikProperti and ANTARA.
3. **Article Filtering** – Filters relevant property topics and recent articles.
4. **Article Deduplication** – Removes duplicate articles and previously processed URLs.
5. **AI Content Generation** – Sends article data to Google Gemini.
6. **Content Validation** – Checks the generated JSON structure, carousel slide count, captions, hashtags, and required fields.
7. **Output Storage** – Saves generated content into a JSON file.
8. **Processed URL Tracking** – Updates the article processing history to prevent repeated processing.

## Content Generation Requirements

Each generated Instagram post is designed to include:

- Exactly 7 carousel slides.
- An engaging Instagram caption.
- 5–10 relevant hashtags.
- Original article title and source URL.
- Content angle.
- Fact-check notes.
- `needs_human_review` verification status.

The target audience is Gen Z and Millennials, particularly property seekers.

## Data Sources

- detikProperti RSS: https://www.detik.com/properti/rss
- ANTARA RSS: https://www.antaranews.com/rss/ekonomi-bisnis.xml

## Output Files

The workflow generates and maintains:

- `weekly_property_content.json` – Generated Instagram content.
- `processed_articles.json` – Previously processed article URLs.

## Human Review and Content Accuracy

AI-generated content is not automatically published.

All generated posts retain the `needs_human_review` status and must be reviewed by a human before publication.

The validation node checks structural requirements. It does not independently verify the factual accuracy of every generated statement.

Reviewers should compare generated claims, numbers, and other factual details against the original source article before approving content.

## Setup and Configuration

### Requirements

- Node.js
- n8n Community Edition
- Google Gemini API key

### Installation

Install and start n8n:

```bash
npx n8n
```

Open the local n8n instance:

```text
http://localhost:5678
```

### Import Workflow

1. Download `rumah123-instagram-generator.json` from this repository.
2. Open n8n.
3. Import the workflow JSON.
4. Configure the Google Gemini API credential.
5. Reconfigure local file paths for the target environment.
6. Test the workflow using the manual trigger.

### API Credential Configuration

The workflow uses Header Auth credentials for Google Gemini.

Configure the credential in n8n:

- Credential type: Header Auth
- Header name: `x-goog-api-key`
- Header value: Your Google Gemini API key

Do not hardcode API keys in workflow JSON files or commit credentials to GitHub.

### Local File Paths

The exported workflow currently references local Windows paths:

```text
C:\Users\Chintya\.n8n-files\weekly_property_content.json
C:\Users\Chintya\.n8n-files\processed_articles.json
```

These paths must be adjusted to match the environment where the workflow is imported and executed.

## Current Implementation Scope

- Workflow execution currently uses a manual trigger.
- The workflow filters articles from the configured RSS sources.
- Up to five eligible articles are selected per execution.
- Generated content is stored locally as JSON.
- Previously processed article URLs are tracked.
- Human review is required before publication.
- Automatic Instagram publishing is not implemented.
- Scheduled weekly execution is not yet implemented.

## Project Status

Core workflow implementation and initial testing have been completed. The workflow has been tested for article processing, AI generation, structural validation, and processed URL tracking.

Further improvements can include scheduled execution, more portable storage configuration, and expanded content quality checks.

## Repository Structure

```text
rumah123_WorkflowBuilding/
├── README.md
├── rumah123-instagram-generator.json
└── prompts/
    └── instagram-content-generation.md
```

## Disclaimer

This project is a workflow automation demonstration. AI-generated content should always be reviewed against its original sources before being used for public communication.

---

**Built with n8n and Google Gemini.**
