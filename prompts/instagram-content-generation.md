# Instagram Content Generation Prompt — Rumah123

## 1. Overview

This prompt is used in the Gemini API integration inside the n8n workflow to generate Instagram carousel content for Rumah123.

The workflow retrieves property-related articles from Detik Properti and ANTARA RSS feeds, filters relevant articles, and sends the selected articles to Gemini for content generation.

## 2. AI Model

- Model: Gemini 3.5 Flash Lite
- Integration: Google Gemini API
- Platform: n8n Community Edition
- Output format: JSON
- Temperature: 0.4

## 3. Main Prompt

The following is the prompt currently implemented in the HTTP Request node:

```text
Buat konten Instagram Rumah123 berdasarkan 5 artikel berikut. Buat satu post untuk setiap artikel, tepat 7 slide per post. Gunakan bahasa Indonesia profesional dan menarik. Jangan mengarang fakta, angka, harga, atau kebijakan. Sertakan caption, 5-10 hashtag, URL sumber, dan catatan verifikasi. Semua post berstatus needs_human_review. Kembalikan JSON dengan struktur posts, source_name, source_title, source_url, content_angle, slides, caption, hashtags, fact_check_notes, verification_status. Artikel: [RSS input]
```

`[RSS input]` represents the article data dynamically passed from the previous n8n node.

## 4. Expected Output Structure

The generated JSON contains:

- `posts`: generated Instagram posts.
- `source_name`: original article source.
- `source_title`: original article title.
- `source_url`: original article URL.
- `content_angle`: content perspective.
- `slides`: exactly 7 carousel slides.
- `caption`: Instagram caption.
- `hashtags`: 5–10 relevant hashtags.
- `fact_check_notes`: notes for human fact verification.
- `verification_status`: `needs_human_review`.

## 5. Validation and Human Review

The generated content is passed to the `Validate AI Content` node.

The workflow checks:
- Valid JSON structure.
- Required content fields.
- Exactly 7 carousel slides per post.
- 5–10 hashtags per post.
- Availability of fact-check notes.
- Human review status.

Posts that pass structural validation are marked as ready for human review.

**Important:** Passing automated validation does not guarantee factual accuracy. Human verification against the original article is required before publication.

## 6. Publishing Policy

This workflow does not automatically publish content to Instagram. All generated posts must be reviewed and approved by a human before manual publication.
