# AGENTS.md

This project is built with **AdonisJS v7** and **Edge.js** templates (server-rendered monolith). 
An MCP server (donis-docs-mcp) is available with documentation and community package search — **use it before guessing**.

## Key Rules

- This is a **server-rendered app**, not a SPA. Do not introduce React, Vue, Svelte, or any frontend framework.
- Controllers render Edge views directly. No REST API for frontend consumption.
- Use Edge layouts, partials, and components — do not duplicate HTML structure.
- Validate with VineJS validators, not manually in controllers.
- Use Lucid ORM models with migrations. Never modify the database directly.
- Follow the existing project structure. Do not invent new directories or patterns.
- Keep changes surgical — only touch files related to the task.
- Read existing code before adding new code. Match naming conventions.

## When You Need Documentation

- **AdonisJS v7 docs:** search_docs(query="..."", version="v7") or get_doc(permalink="..."", version="v7").
- **Edge.js templates:** dge_search_docs(query="..."") or dge_get_doc(permalink="..."").
- **Lucid ORM (models, queries, migrations):** lucid_search_docs(query="..."") or lucid_get_doc(permalink="..."").
- **Community packages:** packages_search(query="..."") to find packages, packages_get(name="..."") to read full README.

## Frontend Development Guidelines

- **Semantic HTML:** Use proper semantic elements (<header>, <main>, <article>, <nav>). Avoid div soup.
- **Clean UI:** Rely on the CSS framework already installed in the project (e.g., Tailwind CSS). Keep styles clean and standard.
- **Accessibility:** Ensure interactive elements have :focus-visible styles, forms have <label>s, and images have lt text.
- **Responsive:** Build layouts mobile-first.
- **States:** Handle hover, focus, disabled, loading, and error states for all components.

## Code Quality Guidelines

- Touch only the files directly related to what was asked. 
- Do not add excessive inline comments. Code should be self-explanatory.
- Never output placeholder text like "Lorem ipsum" or "TODO: implement". 
- Do not add new npm packages, frameworks, or tools unless explicitly asked. Work with what is already in package.json.
- Do not build speculative features or over-engineer abstractions.
