# Job Application Agent

A static MVP web app for tracking job applications, searching for jobs, and managing your job application pipeline.

## Current Status

This is a **first deployable MVP** — a static web application with a clean dashboard UI. The following integrations are **planned but not yet connected**:

- **Live Job-Board Search** — Automated searching across job boards (Indeed, LinkedIn, etc.) — Not connected
- **AI CV/Resume Tailoring** — AI-powered resume customization for each application — Not connected
- **Gmail Integration** — Auto-send application emails and follow-ups — Not connected
- **LinkedIn Integration** — Connect and apply via LinkedIn — Not connected
- **Google Sheets Integration** — Track applications in Google Sheets — Not connected

> **Note:** Actual automated job-board search and application submission are **not implemented yet**. The current app is a static MVP dashboard only.

## Approved Target Roles

The following four roles are approved as target positions:

1. **Business Analyst**
2. **Data Analyst**
3. **AI/LLM Analyst**
4. **Operations Analyst**

## Starting Search Filters

| Filter | Value |
|--------|-------|
| Monthly Salary Target | INR 70,000 – 90,000 |
| Geography | Global opportunities |
| Visa Sponsorship | Required |
| Work Mode | Hybrid or Remote preferred |
| Availability | Immediate |

## Features (MVP)

- **Job Search Criteria Dashboard** — Define job title, location, experience level, and job type
- **Saved Jobs Section** — Placeholder for future job-board search results
- **Application Status Tracking** — Track applications with status (Saved, Applied, Pending, Interview, Rejected, Offer Received)
- **Stats Overview** — Quick view of saved jobs, applied, interviews, and rejected counts

## Project Structure

- `index.html` — Static MVP dashboard (single-page app)
- `README.md` — This file

## How to Deploy on Render

### Option 1: Deploy as a Static Site

1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click **"New +"** then **"Static Site"**
3. Connect your GitHub account and select the `job-application-agent` repository
4. Configure the static site:
   - **Branch:** `main`
   - **Publish Directory:** `.` (leave empty or set to root)
5. Click **"Create Static Site"**
6. Render will build and deploy your site automatically

### Option 2: Using render.yaml

Create a `render.yaml` file in the repository root:

```yaml
services:
  - type: web
    name: job-application-agent
    env: static
    buildCommand: ""
    staticPublishPath: .
```

Then deploy via Render Dashboard by connecting the repository.

### Option 3: Using Render CLI

```bash
render auth login
render deploy --static
```

## Planned Integrations (Roadmap)

- [ ] Integrate live job-board search APIs
- [ ] Add AI-powered CV/resume tailoring
- [ ] Connect Gmail for automated application emails
- [ ] Add LinkedIn integration for profile sync and applications
- [ ] Add Google Sheets integration for application tracking
- [ ] Add user authentication
- [ ] Add backend API for data persistence

## License

This project is for personal use.
