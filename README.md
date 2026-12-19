# watch-website

## Contact section is a visual mockup

The name, email, comment box and Send button in [index.html](index.html) are not inside a `<form>`. There is no submission handler in the markup, and [script.js](script.js) is empty. The `required` flags are therefore not a working submission flow. Do not put real contact information into this demo or treat the button as sending an inquiry.

For a future functional preview, first wire the fields to a form and an explicit delivery destination, then test an empty submission and a successful submission using fake data.
