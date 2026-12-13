# System Architecture

## Purpose
- Provide a concise architecture reference for service boundaries, ownership, and major flows.

## System Overview
- This document should describe the primary runtime components and how they interact.

## Frontend Constraints
Keep this section when filling in the rest of the document.
- Browser-only storage (`localStorage`, `sessionStorage`) is read only in client
  components, after mount (inside `useEffect`), never during render. The server render
  has no storage, so reading it during render causes a hydration mismatch.

## Recommended Sections

- `Primary Components`
	- Main services/modules and their responsibilities.
- `Data Flow`
	- Request and event flow between components.
- `Auth`
	- Where authentication is enforced.
- `External Dependencies`
	- Third-party services and integration points.
- `Operational Concerns`
	- Logging, monitoring, retries, and failure handling.
- `Change Log`
	- Date-stamped notes for major architecture updates.


