# my-dashboard

Single-page personal dashboard served by GitHub Pages.

`index.html` is fully self-contained: the page body is a password-protected shell and the
dashboard contents (schedule, routines, to-dos) exist only as a single AES-256-GCM ciphertext
(payload: PBKDF2-SHA256, 300,000 iterations; salt and IV are random per build). Decryption
happens locally in the browser through the Web Crypto API — nothing readable about the
contents is stored in this repository, and no password is kept here.
