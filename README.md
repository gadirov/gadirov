# Rufat Gadirov

**Frontend engineer. React, TypeScript, Next.js, micro frontends. Baku, Azerbaijan (UTC+4).**

5+ years building web interfaces, now at ABB Bank. My work is mostly on frontend architecture: splitting large apps between teams, sharing code safely, and controlling who can access what.

## Engineering

### Micro frontends

- Webpack Module Federation with remotes loaded at runtime
- React and other core libraries shared as singletons, so a page never runs two copies
- Version alignment between hosts and remotes that are built separately
- UI components shared across teams

### Architecture and state

- One-way dependencies between layers, enforced by lint rules instead of code review
- Server state (React Query) kept apart from client state (Redux Toolkit)
- Filters, sorting and pagination in the URL, so a view survives reload and can be shared
- API data validated at runtime with Zod, with TypeScript types inferred from the schema

### Auth and security

- Keycloak authentication with role-based access to routes and components
- UI checks treated as user experience only: the server must enforce every permission
- M.Sc. in Cyber Security

### Quality

- Unit and integration tests with Jest and mock servers
- CI that blocks on formatting, lint, types, tests and build
- Architecture decisions written down as short ADRs

## AI engineering

- **Claude Code** as part of my daily development work
- **Model Context Protocol (MCP)** for connecting models to tools and data
- **LLM API integration** in web applications
- **AI-assisted delivery:** in [pulse-dashboard](https://github.com/gadirov/pulse-dashboard), Claude writes the code in small pull requests. Each one must pass every CI check before it is merged, and AI authorship is stated openly.

## Stack

| Area          | Tools                                                             |
| ------------- | ----------------------------------------------------------------- |
| Core          | TypeScript, JavaScript, React, Next.js                            |
| Architecture  | Micro frontends, Webpack Module Federation                        |
| State and API | Redux Toolkit, React Query, REST, WebSockets, Express.js          |
| UI            | Tailwind CSS, Styled Components, Chakra UI, Ant Design, shadcn/ui |
| Auth          | Keycloak, role-based access control                               |
| Testing       | Jest, mock servers                                                |
| AI            | Claude Code, MCP, LLM APIs                                        |

## Projects

### [pulse-dashboard](https://github.com/gadirov/pulse-dashboard)

Real-time analytics dashboard in Next.js and strict TypeScript, built with Claude (AI). Layers are enforced by ESLint, and the simulated data source is a pure function of time, so tests need no mocks. Live streaming, a 100k-row table and charts are next. In progress.

### [resource_explorer](https://github.com/gadirov/resource_explorer)

React app for exploring a public dataset, built for a 24-hour challenge. The URL holds search, filters and sorting, and React Query handles caching.

### [react-keycloak-implementation-v2](https://github.com/gadirov/react-keycloak-implementation-v2)

Keycloak in a React and TypeScript app, with role checks that decide what each user can see.

## Education

- M.Sc. in Cyber Security, Baku Engineering University
- B.Sc. in Computer Engineering, National Aviation Academy

## Contact

[LinkedIn](https://www.linkedin.com/in/rufat-gadirov-427710221)
