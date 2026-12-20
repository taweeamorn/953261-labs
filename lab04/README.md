# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Taweeamorn |
| **Nickname** | Beef |
| **Student ID** | 692115016 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| GET / → 200 (6 ms)
GET /style.css → 200 (1 ms)
GET /main.js → 200 (2 ms)
GET /api/shop → 200 (3 ms)
GET /api/menu → 200 (1 ms)
GET /api/orders → 200 (1 ms)
POST /api/orders → 201 (6 ms)
GET /api/orders → 200 (1 ms)
POST /api/orders → 201 (1 ms)
GET /api/orders → 200 (1 ms)
DELETE /api/orders/1 → 204 (1 ms)
GET /api/orders → 200 (1 ms)
DELETE /api/orders/2 → 204 (0 ms)
GET /api/orders → 200 (1 ms)
GET /try.html → 200 (1 ms) | |

## Screenshot

_Order two items on your page and take a screenshot: save it as `screenshot.png` in lab04 and it shows here._

![My Kad Café order page](Screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: what is the difference between 400 and 404? Why are your orders gone after a restart?_
400 invaid data like unknown item
404 not found 
and gone because it store in in-memor javascript so when u restart it recreate new array
## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_
yes chatgpt to explain error and some line that i confuse
