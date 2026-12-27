# wakeAPI — historical hosting experiment (2024)

An early infrastructure automation experiment from my JavaScript backend development in 2024. This repository is preserved as historical context, not a maintained service or a recommended production pattern.

## Problem and approach
According to my development experience at the time, an application hosted on Glitch could become inactive between requests. The next user request then had to wait for the backend to start (a cold-start delay). I experimented with scheduled HTTP requests as a workaround. The backend itself used JavaScript and JSON data storage; its source code is not part of this repository.

The public workflow, dated August 2024, implements scheduled and manual GitHub Actions triggers with HTTP requests. It establishes the historical implementation of the automation, not measured latency improvements or service availability.

## Retrospective
The approach was specific to a hosting constraint at that time. Today, I would evaluate hosting lifecycle, resource limits, provider policies, cold-start measurements and supported capacity options rather than keeping an inactive service awake by default. The workflow is disabled and no execution history was visible during review; do not re-enable it. Glitch [announced the end of project hosting in 2025](https://blog.glitch.com/post/changes-are-coming-to-glitch).

Documentation prepared with AI assistance and approved by Pedro. For current, more relevant engineering work: [AI Engineering Case Studies](https://github.com/doggydogg213/ai-engineering-case-studies) and [Agent Reliability Lab](https://github.com/doggydogg213/agent-reliability-lab).
