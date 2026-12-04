# Rule: Reuse First

1. Before writing any new function, component, service, table, or util, search the codebase for something that already does it (or nearly does).
2. If an existing piece does exactly what is needed, use it.
3. If it needs a slight change, create a **wrapper** or adapter that calls the original. Do not copy-paste it, and do not modify the original in a way that could break other callers.
4. Modify the original only if the user explicitly approves, and only when the change is backward compatible.
5. In `investigation.md`, list what was found, what will be reused, and what needs a wrapper. If nothing is reusable, say why.
6. Never create a second version of something that exists.