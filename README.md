# AI Resume Analyzer

Production-ready Next.js application to analyze resume-job fit using AI.

## Features

- Upload resume (`.pdf` or `.docx`) with drag-and-drop
- Parse and normalize resume text
- Paste job description and run AI analysis
- Output:
  - Resume score (`0-100`)
  - Skill match percentage
  - Missing keywords
  - Strengths and weaknesses
  - Improvement suggestions
  - ATS optimization tips
- Responsive modern UI (Hero, Upload, Results sections)
- Bonus: Download analysis report as PDF
- Bonus: AI "Improve Resume" rewrite draft button
- Modular architecture for future auth/history/chat expansion

## Tech Stack

- Frontend: Next.js App Router, Tailwind CSS
- Backend: Next.js API Route (`app/api/analyze/route.ts`)
- Parsing: `pdf-parse`, `mammoth`
- AI: OpenAI API (`openai` package)
- Validation: `zod`

## Project Structure

```text
app/
  api/improve/route.ts
  api/analyze/route.ts
  globals.css
  layout.tsx
  page.tsx
components/
  hero-section.tsx
  loading-state.tsx
  results-dashboard.tsx
  resume-analyzer-client.tsx
  upload-dropzone.tsx
lib/
  ai/
    analyzer.ts
    improver.ts
    schema.ts
  parsers/
    resume-parser.ts
  text/
    normalize.ts
api/
  analysis-contract.ts
utils/
  keyword-match.ts
types/
  pdf-parse.d.ts
```

## Setup Guide

1. Clone and open the project.
2. Install dependencies:

```bash
npm install
```

3. Create environment file:

```bash
cp .env.example .env.local
```

4. Add your OpenAI key in `.env.local`:

```bash
OPENAI_API_KEY=your_real_key
OPENAI_MODEL=gpt-4.1-mini
```

5. Run development server:

```bash
npm run dev
```

6. Open `http://localhost:3000`.

## How It Works

1. User uploads resume and pastes job description.
2. API route:
   - Extracts text from PDF/DOCX.
   - Normalizes text.
   - Sends structured payload to AI:
     - `resume_text`
     - `job_description`
   - Enforces JSON schema for deterministic structure.
3. UI renders scores, keywords, and suggestions.

## AI Output Contract

Expected strict JSON:

```json
{
  "score": 82,
  "match_percentage": 76,
  "missing_keywords": ["kubernetes", "graphql"],
  "strengths": ["Strong backend API experience"],
  "weaknesses": ["No cloud certifications listed"],
  "suggestions": ["Add measurable project impact bullets"],
  "ats_tips": ["Use exact job-title keyword in summary"]
}
```

## Error Handling Included

- Invalid file type
- Missing job description
- Failed text extraction
- Missing API key
- Invalid AI JSON schema output
- Server-side fallback errors

## Deployment (Vercel)

1. Push repository to GitHub.
2. Import project in Vercel.
3. Add environment variables in Vercel project settings:
   - `OPENAI_API_KEY`
   - `OPENAI_MODEL` (optional)
4. Deploy.

Vercel automatically builds Next.js App Router apps.

## Scalability Notes

Current architecture is designed to extend with:

- NextAuth authentication
- MongoDB history persistence
- Multiple resume version uploads
- AI chat assistant endpoint for resume rewriting

Suggested next folders for expansion:

- `lib/db/` for models and repository layer
- `lib/auth/` for auth configuration
- `app/dashboard/` for user history and analytics
