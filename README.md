### Luke Phillips

MIS + AI + ENTR student at the University of Georgia's Terry College of Business, building software around agent systems, developer infrastructure and robotics.

The work here connects product interfaces to the systems underneath: context routing, simulation, state machines, evidence records and failure handling. Current focus: **Rekursive**, a creative studio for robot behavior.

### Selected projects

| Project | What it explores | Start with |
| --- | --- | --- |
| [Rekursive](https://github.com/lukephillips810/rekursive-sc) | Composable robot skills, simulation workflows and execution evidence | [Workflow and Run core](https://github.com/lukephillips810/rekursive-sc/tree/main/engineering) |
| [Waypoint](https://github.com/lukephillips810/waypoint-sc) | Context and capability routing for agent workflows | [Routing implementation](https://github.com/lukephillips810/waypoint-sc/tree/main/engineering) |
| [Eiko](https://github.com/lukephillips810/eiko-sc) | Understanding a codebase and evaluating changes against its current state | [Maintenance core](https://github.com/lukephillips810/eiko-sc/tree/main/engineering) |
| [Toucan](https://github.com/lukephillips810/toucan-sc) | Population simulation and reproducible prediction-market research | [Simulation and accounting](https://github.com/lukephillips810/toucan-sc/tree/main/engineering) |

Each showcase includes architecture, product media, selected implementation code and runnable tests. The code guides explain the components, their significance and their limits.

### Tools and skills

Reusable pieces distilled from building these systems:

- [Heavy Job Guard](https://github.com/lukephillips810/heavy-job-guard) — coordinate expensive local jobs across terminals with bounded waits and process cleanup.
- [Agent Receipt Kit](https://github.com/lukephillips810/agent-receipt-kit) — structured, revision-bound observations without retaining tool bodies.
- [MCP Client Bootstrap](https://github.com/lukephillips810/mcp-client-bootstrap) — client registration, private credential storage and recoverable setup.
- [Agent Handoff Workflow](https://github.com/lukephillips810/agent-handoff-workflow) — explicit ownership, shared contracts and evidence-based review.
- [Context Checkpoint Skill](https://github.com/lukephillips810/context-checkpoint-skill) — resolve missing context while preserving permission and verification boundaries.

**Working stack:** TypeScript / JavaScript, Python, React / Next.js, Node.js, SQL, MCP and robotics simulation.

For a quick code review, start with [Waypoint's router](https://github.com/lukephillips810/waypoint-sc/tree/main/engineering/src/router), [Eiko's trial controller](https://github.com/lukephillips810/eiko-sc/blob/main/engineering/src/lib/frontier/island.ts), or [Rekursive's Run journal](https://github.com/lukephillips810/rekursive-sc/blob/main/engineering/journal.py).
