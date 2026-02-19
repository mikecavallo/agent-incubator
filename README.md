# Agent Incubator 🚀

A portfolio approach to micro-SaaS: Launch one product per week using AI agents.

## The Thesis

Instead of betting everything on one startup:
- Launch many small products ($5-50K ARR potential each)
- Use AI agents to build and maintain them
- Portfolio diversification reduces risk
- Winners can be doubled down on

**Target**: 50 products × $10K ARR average = **$500K ARR**

## The Model

### Week 1-4: Launch Phase
1. **Monday**: Identify niche problem (Reddit, Twitter, forums)
2. **Tuesday**: Validate demand (searches, competition)
3. **Wednesday-Thursday**: Build MVP (agent does 80%)
4. **Friday**: Launch (Product Hunt, Twitter, niche communities)

### Week 5+: Maintenance
- Agent handles support tickets
- Agent ships minor improvements
- Human reviews weekly metrics
- Kill products below threshold, double down on winners

## Product Selection Criteria

✅ **Good Fit:**
- Single-purpose tool (one job to be done)
- No real-time requirements
- Text/data processing (AI strengths)
- $9-49/month pricing sweet spot
- Can be built in 2-3 days

❌ **Avoid:**
- Needs mobile app
- Complex integrations
- High trust required (finance, health)
- Needs sales team
- Competitive with big players

## Example Product Ideas

| Product | Problem | Price | TAM |
|---------|---------|-------|-----|
| Invoice Parser | Extract data from invoices | $19/mo | Accountants |
| Meeting Notes AI | Auto-summarize Zoom calls | $29/mo | Remote teams |
| Changelog Writer | Generate release notes from commits | $9/mo | Dev teams |
| Menu Digitizer | Restaurant menus to online ordering | $29/mo | Restaurants |
| Job Post Writer | Generate job descriptions | $19/mo | HR/recruiters |
| Testimonial Collector | Automated review requests | $19/mo | Small biz |
| Contract Analyzer | Flag risky clauses | $49/mo | Freelancers |
| Recipe Scaler | Scale recipes for catering | $9/mo | Caterers |
| Podcast Transcriber | Transcribe + show notes | $19/mo | Podcasters |
| Email Subject Tester | A/B test subject lines | $9/mo | Marketers |

## Tech Stack (Standardized)

Every product uses:
- **Frontend**: Next.js + Tailwind + shadcn/ui
- **Backend**: Next.js API routes or Supabase Edge Functions
- **Database**: Supabase (Postgres)
- **Auth**: Supabase Auth or Clerk
- **Payments**: Stripe (Checkout + Customer Portal)
- **Hosting**: Vercel
- **AI**: OpenAI API
- **Monitoring**: Plausible Analytics

**Why standardize?** Agent can reuse patterns, faster builds, easier maintenance.

## Economics Per Product

| Item | Cost/Month |
|------|------------|
| Vercel hosting | $0-20 |
| Supabase | $0-25 |
| Domain | $1 |
| AI API (at scale) | $5-50 |
| **Total** | **$6-96/mo** |

**Break-even**: 1-4 customers at $29/mo

## Portfolio Economics

| Products | Avg Customers | ARPU | Monthly Revenue |
|----------|---------------|------|-----------------|
| 10 | 50 | $25 | $12,500 |
| 25 | 75 | $25 | $46,875 |
| 50 | 100 | $25 | $125,000 |

**At 50 products with 100 customers each: $1.5M ARR**

## Lifecycle Management

### Health Metrics (Weekly Review)
- **Green**: >$500 MRR, growing → keep/invest
- **Yellow**: $100-500 MRR, flat → minimal maintenance
- **Red**: <$100 MRR after 3 months → sunset

### Sunsetting Process
1. Email users: "Product shutting down in 30 days"
2. Offer data export
3. Refund remaining subscription
4. Archive code (might revive later)
5. Let domain expire

## Risk Mitigation

| Risk | Mitigation |
|------|------------|
| None take off | Kill fast, launch faster |
| Support overwhelm | AI handles tier-1, human escalation |
| Copycats | Speed to market, iterate fast |
| Burnout | Automate everything possible |
| Quality issues | Standardized stack, templates |

## First 10 Products (Sprint Plan)

| Week | Product | Target Niche |
|------|---------|--------------|
| 1 | Changelog Writer | Dev teams |
| 2 | Meeting Notes AI | Remote workers |
| 3 | Job Post Writer | Recruiters |
| 4 | Invoice Parser | Accountants |
| 5 | Testimonial Collector | Local biz |
| 6 | Contract Analyzer | Freelancers |
| 7 | Email Subject Tester | Marketers |
| 8 | Recipe Scaler | Caterers |
| 9 | Podcast Show Notes | Podcasters |
| 10 | Menu Digitizer | Restaurants |

## Files

```
agent-incubator/
├── README.md              # This file
├── products/              # Individual product folders
│   ├── changelog-writer/
│   ├── meeting-notes-ai/
│   └── ...
└── templates/             # Reusable components
    ├── landing-page/
    ├── dashboard/
    └── billing/
```

---

*Project created February 2026*
