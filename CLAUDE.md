# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project Overview
A Next.js/React front-end application integrating AI-powered features via external APIs, with a focus on modern UI/UX and secure handling of credentials and user data.

## Stack
- **Framework:** Next.js
- **Library:** React
- **Language:** JavaScript
- **Styling:** (Tailwind CSS / CSS Modules — update once decided)
- **APIs:** External AI APIs (e.g. OpenAI, Anthropic)
- **Package manager:** npm

## Conventions
- Use **Conventional Commits** for all commit messages (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `style:`, `test:`)
- Use functional React components with Hooks (no class components)
- Keep components small, reusable, and organized under `/components`
- Use environment variables (`.env.local`) for all API keys and secrets — never hardcode credentials
- Validate and sanitize all external input (forms, API responses)
- Prefer async/await over `.then()` chains
- Follow mobile-first, responsive design principles

## Security Practices
- Never commit `.env` files or API keys
- Always use HTTPS for external API calls
- Sanitize any user input before rendering or sending to APIs
- Review AI-generated code for security issues before merging

## Project Structure