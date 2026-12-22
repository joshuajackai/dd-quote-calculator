# Demand Designer quote calculator

A quote builder for web design, ad creative and video work. A visitor picks a service, sets the scope, gets a price by email and can go straight to payment or a call.

**See it live:** https://demanddesigner.com/pricing

## What is in this repository

This is the front end only. The Netlify functions that hold the prices, calculate the quote and start the payment are not in this repository, so a clone will load the page but cannot return a price.

| File | What it does |
|---|---|
| `index.html` | The whole calculator: markup, styles and script |
| `booked.html` | The booking page |
| `__forms.html` | Registers the hidden form that records abandoned quotes |
| `robots.txt` | Keeps this address out of search. The page people should find is on demanddesigner.com |
| `netlify.toml` | Build settings and headers |

## How it works

1. The page asks `/schema` for the services and options.
2. The visitor's choices go to `/quote`, which calculates the price on the server.
3. "Continue to payment" calls `/checkout`, and Square takes the payment. Card details never touch this page.

All three are Netlify functions under `/.netlify/functions`. To use another address, set `window.DD_API_BASE` before the script runs.

## Embedding

`netlify.toml` only allows the calculator to load inside demanddesigner.com and Framer. Any other site that tries to embed it will see a blank frame.

## Deploy

The live site is the Netlify project `dd-quote-calculator`. The paths in `netlify.toml` point to a folder on the original build machine, so they need to become relative paths before anyone deploys from this repository.

Built by [Joshua Jackai](https://github.com/joshuajackai) of [Demand Designer](https://demanddesigner.com).
