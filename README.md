# Test Django Project

Created to test Django's Content Security Policy (CSP) implementation and to check if the django-debug-toolbar will load when nonces are required.

This uses a simple CSP configuration:

```python
SECURE_CSP = {
    "script-src": [CSP.NONCE],
    "style-src": [CSP.NONCE],
}
```

There is a single view that returns the `home.html` template.
This template includes the basic Bootstrap starter template, and includes the `nonce="{{ csp_nonce }}"` attribute in the `<script>` and `<style>` tags.

When the `runserver` command is executed, you can browse to `http://127.0.0.1:8000/` to see the home page.
The Bootstrap CSS and JS files are loaded successfully, but the django-debug-toolbar fails to load due to the CSP nonce requirement.
