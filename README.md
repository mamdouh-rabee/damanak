# Damanak — front-end preview

The built React front end of the Damanak repair platform, published with GitHub
Pages so the screens can be opened in a browser.

- Source and API: https://github.com/Mostafa12966/Dmanak_Repo
- The site talks to the Laravel API at `http://127.0.0.1:8000`, so pages that
  need data only work while that API is running on the same machine (XAMPP plus
  `php artisan serve`). Without it the pages still open and show a clear
  "cannot connect to the server" message.

This repository holds only the compiled site (`index.html`, `404.html`,
`assets/`). Nothing is edited here by hand.
