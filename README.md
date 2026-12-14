# Lilico Academy apps

Bookkeeping apps by Lilico Accounting Corporation, served at https://lilico.academy/.

- `books/`: Self-Employed Books, at https://lilico.academy/books/
- `columnar/`: Columnar (Beancount reports), at https://lilico.academy/columnar/
- `salary-dividends/`: Salary or dividends calculator, at https://lilico.academy/salary-dividends/
- `debit-cat/`: Debit Cat Books bookkeeping (formerly Columnar Books), at https://lilico.academy/debit-cat/
- `index.html`: the main page linking all four apps. Home-screen icons added before the move open Self-Employed Books.
- `sw.js` at the root only retires the old offline worker from when the app lived at the root.

Each app keeps its own `sw.js`. Bump its VERSION when you upload a new `index.html`.
