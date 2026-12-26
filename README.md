# SpringMarket (frontend)

The React interface of a simple online market. It works with the [springmarket](https://github.com/syrtm/springmarket) API.

## Pages

| Page | Login needed |
|---|---|
| Home, login, register | No |
| Product list and product details | Yes |
| Order page | Yes |
| Checkout | Yes |

After login the JWT is kept in the browser and sent with each request. Pages that need a login redirect visitors to the login page.

## Run it

Start the [backend](https://github.com/syrtm/springmarket) first. It must run on `http://localhost:8083`.

```bash
git clone https://github.com/syrtm/springmarket-frontend.git
cd springmarket-frontend/springmarket-frontend
npm install
npm start
```

Then open `http://localhost:3000`.

The checkout page is a demo and there is no real payment. Never enter a real card number.

## Stack

React 18, React Router, Axios, Bootstrap 5.

---

Built by [Selay Yırtımcı](https://syrtm.github.io)
