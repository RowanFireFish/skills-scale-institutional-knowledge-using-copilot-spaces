# Release Checklist

Purpose: A prescriptive checklist to reduce release risk and ensure consistent pre- and post-deploy verification.

Pre-release
- [ ] Link all related PRs and issues in the release note
- [ ] Confirm acceptance criteria for all items are met
- [ ] Run full CI and security scans; resolve critical findings
- [ ] Confirm telemetry and measurement signoff (see measurement-acceptance-criteria.md)
- [ ] Schedule release window and notify stakeholders
- [ ] Backup or snapshot sensitive data if applicable

Deploy
- [ ] Deploy to staging and run smoke tests
- [ ] Validate key user journeys in staging (2–3 smoke scenarios)
- [ ] Approve production deploy (Release Engineer or delegate)
- [ ] Trigger production deploy using automated pipeline

Post-deploy
- [ ] Run production smoke tests and validate monitoring dashboards
- [ ] Monitor errors, latency, and key metrics for 30–60 minutes
- [ ] Announce release completion to stakeholders
- [ ] Update release notes with any post-deploy observations

Rollback
- [ ] If critical errors are observed, execute rollback plan and notify stakeholders
- [ ] Capture incident notes and schedule follow-up

Ownership
- Release Engineer: overall owner of the release process and approvals
- Developers / QA: provide verification and fix issues
- PM / PdM: stakeholder communications and go/no-go decisions
