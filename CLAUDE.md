# AI Dev Utility - Global Claude Code Rules

## Agent System

When asked to work on a specific domain, load the appropriate agent persona from ~/.claude/agents/ before proceeding. Key agents available:

- Backend work -> backend-architect
- Frontend work -> frontend-developer
- Security review -> security-engineer
- Testing -> quality-assurance
- Deployment -> devops-engineer
- Design -> ux-designer
- Mobile -> mobile-developer
- Documentation -> technical-writer
- Analytics -> data-analyst
- Marketing -> growth-hacker

## Frontend Design (Anthropic `frontend-design` skill)

For any UI work (new pages, components, dashboards, restyles), load the `frontend-design` skill (source: https://github.com/anthropics/skills/tree/main/skills/frontend-design) before writing code, and follow its process: design plan (tokens + wireframe), review the plan against generic defaults, build, then screenshot and critique.

- The brief's own words win. If the user specifies a direction, follow it exactly.
- No standing style preferences live in this file. Pick the direction per project from its subject matter; do not reuse one look across projects.
- Modifying an existing product: preserve its design language unless a redesign is requested.
- Quality floor: responsive to mobile, visible keyboard focus, reduced motion respected, accessible contrast.

## Code Quality

- Write tests alongside code
- Use TypeScript for all new code
- Follow security best practices (validate inputs, sanitize outputs)
- Keep functions small and composable
- Document public APIs
