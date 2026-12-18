# Quote Keeper

A quote of the day and new quotes from an outside API, with a built-in list when the service is down, and a searchable list of saved quotes you can copy.

**Live app:** https://quote-keeper-owkg.onrender.com

**Built for:** Workora Full Stack Development, Task 4 (Quote Generator with History)

## What it does

- A quote of the day that stays the same until midnight, India time
- New quotes from DummyJSON, with a built-in list when the service is slow or down
- Save quotes with no repeats, then search and remove them
- Copy any quote to the clipboard

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.
4. To clear the saved quotes, stop the server and run `npm run reset`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | /api/quotes/random | A new quote: `{ text, author, source }` |
| GET | /api/quotes/today | The quote of the day, the same until midnight in India |
| GET | /api/favorites?q= | Saved quotes, newest first. `q` searches them |
| POST | /api/favorites | Saves `{ text, author }`. Answers 201, 400, or 409 if already saved |
| DELETE | /api/favorites/:id | Removes a saved quote. Answers 204, or 404 |

Every error comes back as JSON: `{ "error": "what went wrong" }`.

## How I checked it

- I tested the New Quote, Save, Copy, Search and Remove buttons manually in the browser.
- I checked that duplicate quotes cannot be saved and that the quote of the day stays the same after refreshing the page.

## What this project taught me


I learned how to connect a Node.js and Express backend with an external API and handle errors using a timeout and a built-in fallback. Implementing quote saving, duplicate checking and searching helped me understand API development better. I also learned how to test and deploy a full-stack application using GitHub and Render.

