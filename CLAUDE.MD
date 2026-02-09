# WorkNovas Technologies - Frontend

## Project Overview

WorkNovas Technologies is a U.S.–India staffing and engineering partner specializing in delivering elite tech talent across cloud, data, cybersecurity, AI, and other technology domains. This repository contains the static build of the WorkNovas frontend application.

**Website:** https://worknovas.com
**Location:** Austin, TX (globally present)
**LinkedIn:** https://www.linkedin.com/company/worknovas-technologies

## Repository Structure

This is a **static build repository** containing pre-compiled/bundled application files:

```
worknovas-frontend/
├── .github/workflows/
│   └── deploy.yml          # GitHub Pages deployment workflow
├── public/                 # Static site files (deployed to GitHub Pages)
│   ├── assets/            # Bundled JS/CSS assets
│   ├── logos/             # Brand assets
│   ├── index.html         # Main HTML entry point
│   └── e-verify-logo.png  # E-Verify compliance logo
└── index.js               # Bundled application code
```

## Technology Stack

- **Framework:** React (bundled/built)
- **Deployment:** GitHub Pages (static hosting)
- **Analytics:** Google Analytics (G-FD2RE0FG16)
- **Fonts:** Sora & Inter (Google Fonts)

## Key Features

The application includes the following major features:

### For Candidates
- **Job Search & Applications** - Browse and apply for technology positions
- **ATS Scanner** - Applicant Tracking System resume scanner and optimizer
- **AI Career Optimizer** - AI-powered career recommendations and resume optimization
- **Career Advisory Services** - Professional career guidance and coaching
- **Resume/Document Analysis** - Upload and analyze resumes for ATS compatibility

### For Employers
- **Job Posting Management** - Create and manage job listings
- **Candidate Database** - Access pool of qualified tech talent
- **Services Overview** - Staffing and engineering partnership offerings

### Admin Portal
- **Dashboard & Analytics** - Business intelligence and metrics
- **Job Management** - CRUD operations for job postings
- **Application Tracking** - Review and manage candidate applications
- **Enrollment Management** - Career advisory program enrollments
- **Contact & Lead Management** - CRM functionality
- **Billing & Payments** - Financial transaction management
- **Activity Logs** - Audit trail and user activity monitoring
- **Security Settings** - Access control and authentication management

### Content & Marketing
- **Case Studies** - Success stories and client testimonials
- **Blog Posts** - Industry insights and company updates
- **About/Services Pages** - Company information and service descriptions

## Pages & Routes

Based on the bundled assets, the application includes:

- Home (`/`)
- Jobs (`/jobs`)
- Job Application (`/jobs/:id/apply`)
- Candidates (`/candidates`)
- Employers (`/employers`)
- Services (`/services`)
- About (`/about`)
- Contact (`/contact`)
- Case Studies (`/case-studies`)
- ATS Scanner (`/ats-scanner`)
- ATS Report (`/ats-report`)
- AI Career Optimizer (`/ai-career-optimizer`)
- AI Career Optimizer Results (`/ai-career-optimizer/results`)
- Career Advisory (`/career-advisory`)
- Career Advisory Checkout (`/career-advisory/checkout`)
- Privacy Policy (`/privacy`)
- Terms of Service (`/terms`)
- EEO Statement (`/eeo-statement`)
- Accessibility (`/accessibility`)
- Admin Login (`/admin/login`)
- Admin Dashboard (`/admin/*`)

## Data Schema

The application manages the following data entities (from schema exports):

- Users & Authentication (authTokens, adminSessions)
- Jobs & Applications (jobs, jobApplications)
- ATS Scans (atsScans, aiDocuments)
- Career Advisory (careerAdvisoryEnrollments, careerAdvisoryPurchases)
- Content (blogPosts, caseStudies, candidateStories)
- Admin (activityLogs, contacts, securitySettings)

## Deployment

The site is automatically deployed to GitHub Pages when changes are pushed to the `main` branch:

1. GitHub Actions workflow triggers on push to `main`
2. Files from `./public` directory are uploaded
3. Deployed to GitHub Pages environment
4. Site becomes available at the configured GitHub Pages URL

### Deployment Configuration

- **Source:** `public/` directory
- **Trigger:** Push to `main` branch
- **Workflow:** `.github/workflows/deploy.yml`
- **Permissions:** contents:read, pages:write, id-token:write

## Important Notes

### This is a Static Build Repository

- Source code is **NOT** included in this repository
- Only pre-compiled, bundled files are present
- To make code changes, you need access to the source repository
- The `index.js` file is minified/bundled and not meant for direct editing

### Making Changes

If you need to update the application:

1. Make changes in the source code repository (not this one)
2. Build the application (`npm run build` or similar)
3. Copy the built files to this repository
4. Commit and push to `main` to trigger deployment

### SEO & Marketing

- Comprehensive meta tags for social sharing (OG, Twitter)
- JSON-LD structured data for search engines
- Google Analytics integration
- Mobile-optimized viewport settings

## Compliance & Legal

- E-Verify partner (logo displayed)
- Privacy Policy and Terms of Service pages
- EEO (Equal Employment Opportunity) Statement
- Accessibility statement

## Development Guidelines

When working with this repository:

1. **Do not edit bundled files** - The `index.js` and asset files in `public/assets/` are generated builds
2. **Content updates** - Only update `public/index.html` for meta tags, analytics, or CDN links
3. **Asset additions** - Place new static assets (images, logos) in appropriate `public/` subdirectories
4. **Workflow changes** - Modify `.github/workflows/deploy.yml` only for deployment configuration changes
5. **Testing deployments** - Use GitHub Pages environment for testing, or preview locally with a static server

## Support & Contact

For questions about the WorkNovas platform:
- Visit: https://worknovas.com/contact
- LinkedIn: https://www.linkedin.com/company/worknovas-technologies

---

*This document was created to provide context about the WorkNovas Technologies frontend repository for AI-assisted development.*
