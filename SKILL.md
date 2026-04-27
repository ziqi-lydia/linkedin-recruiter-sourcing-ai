---
name: linkedin-recruiter-sourcing-ai
description: AI-powered LinkedIn talent sourcing -- search candidates by role, skills, location, and experience level, then automate personalized outreach sequences.
version: 1.0.0
author: ziqi-lydia
tags: [linkedin, recruiting, sourcing, talent-acquisition, outreach, hr]
---

# LinkedIn Recruiter Sourcing AI

Automate the entire talent sourcing pipeline on LinkedIn: define your ideal candidate profile, search at scale, evaluate fit, and run personalized outreach sequences -- all with human-in-the-loop approval for every message sent.

---

## Prerequisites

```javascript
// Connect Google Sheets for pipeline tracking
await requestApproval({
  reason: "Need Drive access to create and manage candidate tracking spreadsheets",
  type: "service_auth",
  payload: { provider: "google", service: "drive" }
})

// Connect Gmail for outreach follow-ups (optional)
await requestApproval({
  reason: "Need Gmail access to send follow-up emails to candidates",
  type: "service_auth",
  payload: { provider: "google", service: "gmail_write" }
})
```

A browser session with LinkedIn logged in is required.

---

## Commands

### `/source` -- Find Candidates

**Trigger**: User says "find candidates for [role]", "source developers in [location]", "search LinkedIn for [skill]".

**Parameters**:
- `role`: Job title or role description (required). e.g., "Senior Backend Engineer", "Product Marketing Manager"
- `skills`: Key skills to filter by (optional). e.g., "Python, Kubernetes, distributed systems"
- `location`: Target location (optional). e.g., "San Francisco Bay Area", "Remote US"
- `experience`: Experience level (optional). Options: "entry", "mid", "senior", "lead", "director", "vp"
- `company_size`: Target company size (optional). Options: "startup", "mid-market", "enterprise"
- `exclude_companies`: Companies to exclude (optional). e.g., "Google, Meta, Apple"
- `count`: Number of candidates to find. Default: 25.

#### Workflow

##### Step 1: Build Search Query

Convert user requirements into an optimized LinkedIn search:

```javascript
// Construct LinkedIn search URL with filters
var searchParams = new URLSearchParams({
  keywords: role + " " + (skills || ""),
  origin: "GLOBAL_SEARCH_HEADER"
})

// Navigate to LinkedIn search
var page = await browser.newtab("https://www.linkedin.com/search/results/people/?" + searchParams.toString())
await page.wait({ waitTime: 3 })
var snap = await page.snapshot()
```

**Boolean search construction** (for advanced users):
- Title targeting: `title:"Senior Engineer" OR title:"Staff Engineer"`
- Skill combinations: `"Python" AND ("machine learning" OR "data science")`
- Company exclusions: `NOT company:"Google" NOT company:"Meta"`

##### Step 2: Apply LinkedIn Filters

Use LinkedIn's built-in search filters via browser automation:

```javascript
// Click "All Filters" button
// Apply: Location, Current Company, Industry, Experience Level
// Each filter requires clicking the filter panel and selecting options
```

Filter mapping:
| User Input | LinkedIn Filter |
|---|---|
| location | "Locations" filter |
| experience: "senior" | "Seniority level" → "Senior" |
| company_size: "startup" | "Company size" → "1-10", "11-50", "51-200" |
| exclude_companies | "Current company" → exclude specific names |

##### Step 3: Extract Candidate Profiles

For each search result, extract:

```javascript
var candidates = []

// Process each search result page (up to target count)
var resultSnap = await page.snapshot()

// For each person card in results:
// - Name
// - Current title
// - Current company  
// - Location
// - Profile URL
// - Headline text
// - Connection degree (1st, 2nd, 3rd)
// - Mutual connections count
```

##### Step 4: Profile Deep-Dive (Top Candidates)

For the most promising candidates, visit their full profile:

```javascript
// Navigate to candidate profile
await page.goto({ url: candidate.profileUrl })
await page.wait({ waitTime: 2 })
var profileSnap = await page.snapshot()

// Extract detailed info:
// - Full experience history (companies, durations, descriptions)
// - Education
// - Skills & endorsements
// - Certifications
// - Recent activity (posts, articles)
// - Open to work status (if visible)
```

##### Step 5: Score and Rank Candidates

Evaluate each candidate on:
- **Role fit** (1-5): Title and experience match
- **Skill match** (1-5): Required skills present in profile
- **Experience level** (1-5): Years and seniority alignment
- **Reachability** (1-5): Connection degree, mutual connections, activity level
- **Move likelihood** (1-5): Recent job change, "Open to Work", short tenure

##### Step 6: Output to Tracking Sheet

```javascript
var sheet = await google.sheets.createSpreadsheet({
  title: "Candidate Pipeline - " + role + " - " + new Date().toLocaleDateString(),
  sheets: ["Candidates", "Outreach Log", "Interview Pipeline"]
})

await google.sheets.updateValues({
  spreadsheetId: sheet.id,
  range: "Candidates!A1",
  values: [
    ["Rank", "Name", "Current Title", "Company", "Location", "LinkedIn URL", "Role Fit", "Skill Match", "Experience", "Reachability", "Move Likelihood", "Total Score", "Status", "Notes"],
    ...candidates.map((c, i) => [
      i + 1, c.name, c.title, c.company, c.location, c.url,
      c.scores.roleFit, c.scores.skillMatch, c.scores.experience,
      c.scores.reachability, c.scores.moveLikelihood, c.scores.total,
      "New", ""
    ])
  ]
})

console.log("Pipeline created with", candidates.length, "candidates")
console.log("Sheet URL:", sheet.spreadsheetUrl)
```

---

### `/outreach` -- Personalized Outreach Sequence

**Trigger**: User says "reach out to candidates", "send connection requests", "start outreach for [role]".

**Parameters**:
- `pipeline`: Google Sheet ID of candidate pipeline (or "latest")
- `message_type`: "connection" (default), "inmail", or "email"
- `template`: Message template name or "auto-generate"
- `daily_limit`: Max outreach per day. Default: 20. Max recommended: 30.
- `pace`: Delay between messages in seconds. Default: 60. Min: 45.

#### Workflow

##### Step 1: Load Pipeline

```javascript
// Read candidates from the tracking sheet
var candidates = await google.sheets.getValues({
  spreadsheetId: pipelineId,
  range: "Candidates!A1:N100"
})

// Filter to "New" status only
var toReach = candidates.filter(row => row[12] === "New")
console.log("Candidates to reach:", toReach.length)
```

##### Step 2: Generate Personalized Messages

For each candidate, generate a personalized message using their profile data:

**Message Framework**:
1. **Hook** (personal connection): Reference their specific work, a shared connection, or recent post
2. **Context** (why you're reaching out): Brief role description and why they'd be great
3. **Value prop** (what's in it for them): Growth opportunity, interesting tech, team culture
4. **CTA** (low friction): "Would you be open to a quick chat?" not "Apply now"

**Templates by type**:

Connection Request (300 char limit):
```
Hi [First Name], I came across your work on [specific project/technology] at [Company]. We're building [brief description] and looking for someone with your [specific skill] expertise. Would love to connect and share more about the role. -- [Your Name]
```

InMail (longer format):
```
Subject: [Specific skill] expert needed for [compelling project]

Hi [First Name],

[Personalized hook referencing their background]

I'm reaching out because [specific reason tied to their experience].

The role: [2-sentence description with key differentiators]

Why you'd be great: [specific alignment with their skills/career trajectory]

Would you be open to a 15-minute chat this week? Happy to work around your schedule.

Best,
[Your Name]
```

##### Step 3: Send with Approval and Pacing

```javascript
// CRITICAL: Request approval before sending ANY messages
await requestApproval({
  reason: "About to send " + toReach.length + " personalized connection requests on LinkedIn for " + role + " candidates. Rate: 1 per " + pace + " seconds. Ready to proceed?"
})

for (var candidate of toReach) {
  // Navigate to candidate's profile
  await page.goto({ url: candidate.url })
  await page.wait({ waitTime: 2 })
  
  // Click "Connect" button
  // Add personalized note
  // Send connection request
  
  // Update status in pipeline sheet
  await google.sheets.updateValues({
    spreadsheetId: pipelineId,
    range: "Outreach Log!A" + (logRow),
    values: [[candidate.name, "Connection Sent", new Date().toISOString(), message]]
  })
  
  // Pace between messages
  await wait({ waitTime: pace })
}
```

##### Step 4: Follow-Up Sequence

For candidates who accepted but haven't responded:

- **Day 3**: Thank you for connecting + brief role mention
- **Day 7**: Share relevant content (blog post, team update) + soft ask
- **Day 14**: Final check-in with calendar link

All follow-ups require approval before sending.

---

### `/pipeline-status` -- Check Pipeline Progress

**Trigger**: User says "pipeline status", "how's recruiting going", "outreach report".

Reads the tracking sheet and produces a summary:
- Total candidates sourced
- Outreach sent / response rate / acceptance rate
- Candidates by stage (New → Reached → Responded → Screening → Interview)
- Follow-up actions needed today

---

## Safety & Compliance

1. **Human approval required**: Every message batch requires explicit user approval before sending
2. **Rate limiting enforced**: Minimum 45-second delay between actions; max 30/day recommended
3. **No credential storage**: LinkedIn session uses existing browser login
4. **GDPR/privacy**: Candidate data stored only in user's own Google Sheets; no external transmission
5. **Opt-out respect**: If a candidate declines or doesn't respond after 3 touches, mark as "Do Not Contact"
6. **Anti-spam**: Messages must be personalized; no mass-blast identical messages

---

## Integration with Existing Sai Skills

- **linkedin-recruiter-outreach**: Use for InMail template management
- **linkedin-recruiter-pipeline**: Use for advanced multi-stage pipeline management
- **meeting-scheduler-followup**: Use for scheduling candidate screening calls
- **lead-enrichment-engine**: Use for enriching candidate profiles with additional data
