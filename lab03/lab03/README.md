# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

| | |
|---|---|
| **Name** | Taweeamorn Nathongkorn |
| **Nickname** | Beef |
| **Student ID** | 692115016 |
| **Section** | 701 |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

The first `await` waits for the fetch response, and the second `await` waits for the response body to be parsed as JSON. The page shows a loading message while the menu is being fetched, displays the menu when successful, and shows an error message if the request fails.

## AI-use statement

I used ChatGPT to help implement and check the async functions, API requests, HTML rendering, and DOM interactions. I reviewed the code and will make sure I can explain each part.
