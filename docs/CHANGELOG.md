# Changelog

All notable changes to ScholarHub will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.1.0] — 2026-06-19

### Added — Backup & Restore
- **Export to JSON** — One-click download of all scholarships as `scholarhub-backup-YYYY-MM-DD.json` with metadata (app version, export timestamp, count)
- **Import from JSON** — Upload a backup file and choose to MERGE or REPLACE existing data
- Backward-compatible: accepts both raw array and `{ scholarships: [...] }` formats
- Auto-normalizes imported entries, assigns fresh IDs to avoid collisions, preserves status history when present

### Added — AI Auto-fill from URL
- Paste a scholarship URL in the Add/Edit modal — when the link is valid and the name field is empty, an "Auto-fill with AI" button appears
- AI extracts: name, country, deadline (estimates next annual cycle if exact date unknown), funding type, description
- Returns strict JSON for reliable parsing
- Never overwrites fields the user has already filled in
- Uses the currently selected AI provider

### Added — Browser Deadline Notifications
- New toggle button on the Deadlines page: "🔕 Notifications: OFF" / "🔔 Notifications: ON"
- Requests browser Notification permission on first enable
- Fires reminders at: 30, 14, 7, 3, and 1 day(s) before each deadline
- Skips Accepted / Rejected / expired scholarships
- Each (scholarship, day) notification fires at most once per day (deduplicated via localStorage)
- Auto-checks every 30 minutes while the page is open
- Notification click focuses the ScholarHub tab
- Custom 🎓 icon

### Added — Top bar export/import buttons
- New "Export" and "Import" buttons in the top bar next to "Sample Data" and "Add Scholarship"
- Import button uses a hidden file input styled as a regular button

### Changed
- Updated README with live site URL: https://subarnazen.github.io/funded/
- README "Quick Start" now lists using the live site as Option 1
- Added "Backup & restore", "AI auto-fill from URL", and "Browser notifications" bullets to the Core Tracker features

### Deployed
- **GitHub Pages enabled** — site is live at https://subarnazen.github.io/funded/
- Repo starred

## [2.0.0] — 2026-06-19

### Added — Multi-provider AI support
- **Four AI providers**: Anthropic Claude, OpenAI GPT, Google Gemini, Z.AI GLM
- **Per-provider API key management** in the new AI Settings page
- **Switch providers on-the-fly** with chip selectors on every AI page
- **Per-provider model selection** — pick from each provider's model lineup
- **Default provider setting** — pick which provider loads by default
- **One-click "Clear All Keys"** for privacy
- **Status indicators** — connected / not set for each provider
- **Automatic legacy key migration** — existing `scholarhub_apikey` values are migrated to the new multi-provider schema

### Added — AI Essay Reviewer
- New page that reviews motivation letters and application essays
- Structured output: Score, Strengths, Weaknesses, Structural Feedback, Suggested Rewrites, Final Tips
- Optional target scholarship selector for context-aware reviews
- Live word count
- Rich markdown rendering of AI responses

### Added — AI Scholarship Matcher
- New page that ranks your tracked scholarships by AI-estimated fit
- Profile form: field, degree, country, destinations, GPA, experience, highlights
- Profile is saved locally and reused across sessions
- Score badges (0-100) with color-coded urgency
- Each match includes a "why" reason and a strengthening tip
- JSON-structured output for reliable parsing

### Added — AI Application Planner
- New page that generates personalized week-by-week application plans
- Pick any tracked scholarship + your available hours per week
- Optional notes field for context (work schedule, exam dates, etc.)
- AI works backward from deadline, includes buffer time
- Final checklist at the end
- Rich markdown rendering with interactive checkboxes

### Added — AI Settings page
- Centralized hub for managing all AI provider configurations
- Masked key display with reveal-on-focus
- Per-provider model dropdown
- Default provider selector
- Quick-remove buttons per provider

### Added — Rich markdown renderer
- Headings (H1, H2, H3)
- Bold, italic, inline code
- Code blocks
- Blockquotes
- Checkbox lists (for the planner)
- Unordered lists with proper nesting
- Paragraph spacing

### Changed
- AI chat now references funding type in addition to name/country/deadline/status
- AI disclaimer updated to reflect multi-provider support
- Provider chips show key status (✓ set, ○ not set)
- Escape key now closes any open modal

### Fixed
- Legacy `scholarhub_apikey` is now auto-migrated to the new schema on first load

## [1.0.0] — Initial release
- Scholarship tracker with CRUD operations
- Status history timeline per scholarship
- Search and filter (status, funding, country)
- Deadlines dashboard with countdown and progress bars
- Sidebar stats (total, active, accepted, due this month)
- AI Advisor chat (Anthropic Claude only)
- Sample data loader (12 real-world scholarships)
- Modal-based add/edit form
- Toast notifications
- Responsive design with mobile sidebar
- localStorage persistence
