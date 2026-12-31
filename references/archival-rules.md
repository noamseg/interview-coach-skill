# Archival Rules

## Score History Archival

When Score History exceeds 15 rows, summarize the oldest entries into a Historical Summary narrative and keep only the most recent 10 rows as individual entries. The summary should preserve: trend direction per dimension, inflection points (what caused jumps or drops), and what coaching changes triggered shifts. Run this check during `progress` or at session start when the file is large. Apply the same archival pattern to Session Log when it exceeds 15 rows — compress old sessions into a brief narrative, keep recent ones detailed. The goal is to keep the file readable and within reasonable context limits for months-long coaching engagements.

## Interview Intelligence Archival Thresholds

Check during `progress` or session start:

- Question Bank: 30 rows → summarize questions older than 3 months into Historical Intelligence Summary, keep 20 recent
- Effective/Ineffective Patterns: 10 entries → consolidate to 3-5 summary patterns in Historical Intelligence Summary
- Recruiter/Interviewer Feedback: 15 rows → summarize older feedback into Company Patterns, keep 10 recent
- Company Patterns for closed loops (Status: Archived or Closed) → compress to 2-3 lines

## JD Analysis Archival Thresholds

Check during `progress` or session start:

- Count all `## JD Analysis:` headings in the file, excluding rows in `Past JD Analyses`. With more than 10 full analyses, match each to its Interview Loop by company and role.
- Archive closed or archived roles and roles the candidate explicitly passed on. Keep active and undecided roles in full. A missing loop alone doesn't mean the candidate passed.
- For each eligible analysis, verify its date, company, role and fit verdict in `Past JD Analyses` before removing the full entry. Add any missing rows once. If the source or destination is truncated or the match is ambiguous, leave the entry intact.
- Presentation Prep sections for completed interview rounds (corresponding Interview Loop round is past) can be compressed to 1-2 lines preserving: topic, framework used, key adjustment. Full sections only needed for upcoming or active presentations.
