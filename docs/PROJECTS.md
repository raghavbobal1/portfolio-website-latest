# Project notes

I want the website to show what actually exists instead of making everything sound like a finished product.

## Projects I'm still working on

**AI Banking Operations Agent**

The [public repository](https://github.com/raghavbobal1/banking-operations-agent) contains a runnable Java 21 and Spring AI demo with seven read-only tools over synthetic records. CI tests customer-scoped lookups, structured refusal logging and a read-only support-case handoff. A signed-out test on Dec 31 verified a live Spring AI read-only tool trace and a refused approval with a read-only support-case handoff. The [public demo](https://banking-operations-agent.onrender.com/) may take time to wake on free hosting.

**[Policy Desk](https://raghavbobal.com/policy-desk/)**

Change a fictional wire by one dollar, compare two editions of a policy and export the supporting clauses. The demo runs in the browser. The [source](https://github.com/raghavbobal1/security-banking-rag) includes the FastAPI service, Python rules and browser tests.

The portfolio hosts a standalone export of `security-banking-rag` at `b0c13a0`. To refresh it, run `python build_dashboard.py /path/to/portfolio/policy-desk/index.html` in the simulator repo. Preserve the portfolio title, canonical link, description and return link when refreshing.

**Incident Support Agent**

This is a planned tool to help investigate production issues using logs and runbooks. It isn't a deployed application.

**BMO work**

The website can explain the features I worked on but it shouldn't include source code or internal documents from the bank.

**Payment Reliability API**

This one has working code and passing tests. It lives in its own [GitHub repository](https://github.com/raghavbobal1/payment-reliability-api). It uses fake accounts. The public demo uses in-memory storage and the source includes a tested PostgreSQL profile.

## Before adding another project

I want to be able to run it, show a real feature and explain what still needs fixing. A README, a test run and a few screenshots are more useful than making a huge list of half finished projects.

I'll add a link to the source and keep the project description up to date as the code changes.
