# CipherLab – Communications Security Toolkit (EEC 280)
Run: open `index.html` in any browser (no server, no network). Tests: the "Run tests" page, or `node js/tests.js`.

Structure: `index.html` · `css/style.css` · `js/ciphers.js` (all algorithms + step engine + analyzer) · `js/app.js` (UI) · `js/tests.js` (112 tests).

Ciphers: Caesar (+brute force), Monoalphabetic, Playfair, Hill 2×2/3×3, Vigenère (letters or digits), Auto-key (plaintext / ciphertext), Vernam, OTP (alphabetic/binary, random key button), Rail Fence, Row Transposition (numeric/keyword, optional padding), Double Transposition (rail/row combinations).

Conventions: letter ciphers keep case and punctuation (Caesar, Monoalphabetic, Vigenère, auto-key, OTP); Playfair/Hill output uppercase letters only (J→I, X padding); transposition ciphers strip spaces. Numbers stay in text only for XOR/transposition ciphers. Vernam repeats a short key (flagged); OTP requires equal length.
Every run shows a solution (A=0…Z=25, formula, each calculation, reverse-operation verification). Analyzer results are guesses, never claimed as verified.
