# Data Lake Project - Task Tracking

## Task Management System

### Google Sheet (Real-time Tracking)
[📋 Open Tracking Sheet](https://docs.google.com/spreadsheets/d/1J8wLZQupcz7kexFHHERbHJ5BsHI2t6AkWQDk9EyPOYU/)

**Use for:**
- **time_keeping** - Who worked on what and for how long
- **project_status** - Current phase and overall progress
- **contribution** - Ideas, decisions, and individual contributions

---

### GitHub Issues (Task Assignment)

**Use GitHub Issues to:**
1. Create specific tasks with clear descriptions
2. Assign tasks to Keith or Basher
3. Track progress (Open → In Progress → Closed)
4. Link commits to issues

**Example Issues:**
- "Design S3 bucket structure for Medallion architecture"
- "Document POS system data schema"
- "Implement Phase 1 Kinesis ingestion pipeline"

---

## Task Workflow

### 1. Create Task (GitHub Issue)
```
Title: Design Bronze layer schema in Snowflake
Assignee: @basher
Labels: Phase 2, Architecture
Description:
- Define table structures for raw data
- Document naming conventions
- Create DDL scripts
```

### 2. Work on Task
- Update Google Sheet `time_keeping` when you start
- Create a branch (optional): `git checkout -b feature/bronze-schema`
- Make changes and commit: `git commit -m "Add Bronze layer schema (#2)"`
  - Note: `#2` links commit to Issue #2

### 3. Complete Task
- Push changes to GitHub
- Update Google Sheet `contribution` with what you did
- Close the GitHub Issue

---

## Task Identification System

### Use Labels in GitHub Issues:

**By Phase:**
- `Phase 1` - Data ingestion
- `Phase 2` - Snowflake architecture
- `Phase 3` - Production deployment

**By Type:**
- `Architecture` - Design decisions
- `Documentation` - Writing docs
- `Implementation` - Writing code
- `Research` - Investigating options

**By Priority:**
- `High Priority` - Blocking other work
- `Medium Priority` - Important but not urgent
- `Low Priority` - Nice to have

**By Owner:**
- Assign to `@keith` or `@basher`

---

## Quick Reference

### Creating an Issue
1. Go to your GitHub repo
2. Click **Issues** → **New Issue**
3. Fill in title, description, assignee, labels
4. Click **Create Issue**

### Linking Commits to Issues
```bash
git commit -m "Add S3 bucket design (#5)"
# The #5 automatically links to Issue #5
```

### Closing Issues via Commit
```bash
git commit -m "Implement ingestion pipeline. Closes #3"
# This automatically closes Issue #3
```

---

## Recommended Task Breakdown

### Phase 1 Tasks (Examples)
- [ ] Set up AWS account and permissions
- [ ] Design 4 S3 bucket structure
- [ ] Configure Kinesis streams for POS data
- [ ] Build E-commerce event ingestion
- [ ] Create ERP batch extraction script

### Phase 2 Tasks (Examples)
- [ ] Design Snowflake database schema
- [ ] Implement Bronze layer transformations
- [ ] Build Silver layer cleansing logic
- [ ] Create Gold layer business views
- [ ] Set up RBAC and PII masking

### Phase 3 Tasks (Examples)
- [ ] Deploy to production environment
- [ ] Build BI dashboards
- [ ] Write user documentation
- [ ] Set up monitoring and alerts
- [ ] Conduct user training

---

## Best Practices

### For Task Creation:
✅ Be specific: "Design S3 bucket naming convention"  
❌ Too vague: "Work on storage"

✅ Include acceptance criteria  
✅ Estimate effort (Small/Medium/Large)  
✅ Link related tasks

### For Time Tracking:
- Log time in Google Sheet `time_keeping` daily
- Be honest about hours (helps with planning)
- Note what you accomplished

### For Contributions:
- Document decisions in Google Sheet `contribution`
- Explain *why* you chose an approach
- Share learnings with your partner
