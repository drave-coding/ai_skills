# Flow Instructions

How data and control move through the app, end to end.

## Main flows
<!-- One short section per core flow, e.g. login, checkout, data sync -->

### <Flow name>
1. Trigger: <user action / event>
2. Frontend: <component → service call>
3. Backend: <route → service → data access>
4. Database: <tables touched>
5. Response/UI update: <what the user sees>

## Cross-cutting flows
- Auth/session: <summary>
- Error propagation: <summary>
- Background jobs/events: <summary>

## Rule
Any new feature must state in its `investigation.md` which of these flows it touches or extends.