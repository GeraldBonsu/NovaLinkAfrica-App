# NovaLink OS — App Prototype

A React prototype for **NovaLink OS**, NovaLink Africa's connectivity product: campus WiFi hotspot access and a wallet for managing sessions and balance, aimed at students at Ghanaian universities (e.g. University of Ghana).

## Why this exists

NovaLink Africa's core offering is affordable connectivity — this repo prototypes the actual product experience a student would use: authenticating onto a campus hotspot, starting and tracking a session, and topping up a wallet to pay for access.

This is the standalone, extracted version of the app. Related repos:
- [`NovaLinkAfrica-Landing`](https://github.com/GeraldBonsu/NovaLinkAfrica-Landing) — the marketing site for NovaLink Africa
- [`NovaLinkAfrica-Website`](https://github.com/GeraldBonsu/NovaLinkAfrica-Website) — an earlier combined workspace containing both the site and an in-progress version of this app

## Tech stack

React (JSX components, no build tooling committed) — `nova-auth`, `nova-connect`, `nova-home`, `nova-session`, `nova-wallet` cover the auth, hotspot connection, home, session, and wallet screens; `Novalink OS.html` is the app shell.

## Status

Prototype / design exploration — not yet wired to a backend.
