# SQL Injection (SQLi)

- Target: DVWA (Low/Medium/High)
- Objective: Extract user credentials using UNION, error-based, boolean-based, and blind SQLi.

## Example (error-based)
`' OR 1=1 -- -`

## Prepared Statement mitigation
Use parameterized queries (prepared statements) and least-privilege DB accounts.

## Notes
- Do not test against production systems.
