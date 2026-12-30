# Workday, Greenhouse & Ashby Jobs & Salary Benchmark MCP

Remote Streamable HTTP MCP server providing one unified connector across **Workday, Greenhouse, Ashby, SmartRecruiters, and Lever** public ATS job boards, with salary band normalization and B2B tech-stack hiring signals.

**Apify Store:** [apify.com/veniron/enterprise-ats-jobs-salary-mcp](https://apify.com/veniron/enterprise-ats-jobs-salary-mcp)

## MCP Tools
- `fetch_company_ats_jobs`: fetch active job postings from any supported public ATS board URL.
- `scan_hiring_tech_stack_signals`: detect hiring demand across 50 cloud, data, QA, security, and AI technologies (`AWS`, `Kubernetes`, `Snowflake`, `Playwright`, `SOC2`, `OpenAI`, etc.).
- `benchmark_ats_role_salaries`: extract and compare annual min/max compensation bands and currencies across boards.

## Connect

### Option A: 1-Click Apify OAuth (Claude, Cursor, VS Code)
```json
{
  "mcpServers": {
    "enterprise-ats-jobs": {
      "url": "https://mcp.apify.com/?tools=Veniron/enterprise-ats-jobs-salary-mcp"
    }
  }
}
```

### Option B: Direct Standby Endpoint (Bearer Token)
```json
{
  "mcpServers": {
    "enterprise-ats-jobs": {
      "url": "https://veniron--enterprise-ats-jobs-salary-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```

## Example Prompts
- *"Fetch open roles from `https://jobs.ashbyhq.com/linear` and `https://boards.greenhouse.io/stripe` and summarize tech stack signals."*
- *"Benchmark annual salary bands for Staff Engineer roles across these boards."*

## Pricing (Pay-Per-Event)
- `apify-actor-start`: `$0.002` (once per batch run)
- `job-extracted`: `$0.0009` per valid job posting (`$0.90 / 1,000` jobs)
