> Rate limiting na přihlášení, jinak jde heslo bruteforcovat.

> Nikdy neloguj hesla, tokeny ani celá těla requestů s finančními daty.

> IDOR: /transactions/123 musí ověřit, že 123 patří přihlášenému uživateli. Nejčastější chyba u CRUD appek.

> npm audit a pravidelné aktualizace závislostí (Dependabot na GitHubu se zapíná zdarma v Settings → Code security).

> Zálohy databáze a vyzkoušet obnovu, ne jen “mít zálohy”.