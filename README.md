# Split the Flat Fairly v1.0.0

An offline-first room and rent divider for 2–6 people. Open `index.html` in a modern browser or deploy this directory as static files on GitHub Pages. No build, account, backend, external asset, or runtime dependency is needed.

## Use

1. Choose a preset or enter the full rent/trip cost, currency, people, and rooms.
2. In pass-the-phone mode, each person enters values privately on their turn. In all-at-once mode, enter every person's values on one screen. Each person's values must add to the total; **Normalise** distributes pennies exactly.
3. Review the assignment, prices, savings, and pairwise no-envy margins. A zero margin is a tie.
4. Copy the `#split=` link from a hosted site, or use the `SFF1:` code for an offline file. The link/code includes names and **all room values**; share only with the group. Download a 1080×1350 PNG or print the summary.

## Mathematics

`solver.js` enumerates at most 720 room assignments and chooses maximum total stated value. A two-phase linear-program tableau solves for nonnegative room prices using cent-valued bids subject to: prices sum to the total; each assigned price does not exceed the person's own valuation; and every person's utility for their assigned room is at least their utility for each alternative room at its price. It rounds to whole pennies and re-verifies every constraint before returning a result. When a user gives values that cannot be represented by a cent-level envy-free price vector, it reports an error instead of presenting a false proof.

Envy-free means **no one strictly prefers another person's room-price pair**. Equal preference is possible, so a strictly positive margin cannot be guaranteed. The agreement reflects the supplied values and is not legal or financial advice.

## Verification

- `node tests/math.cjs` checks 150 seeded valuation matrices across 2–6 people, exact welfare assignment, nonnegative savings, all pairwise margins, and exact penny totals.
- `tests/browser.cjs` tests sealed bids, hash and portable-code round trips, PNG download, errors, overflow, and external requests at 390px and 1280px. It requires `playwright-core` as a **test-only** dependency and a local Chrome/Chromium binary; set `CHROME_PATH` if needed.
- Browser runs on 13 December 2026 passed at both widths with zero console/page errors, zero horizontal overflow, and zero external requests. All-at-once mode, the 4-room preset, and normalisation also passed.
- The tested screenshots are separate issue attachments: `screenshot-1280.png` and `screenshot-390.png`.

## Integrity

`SHA256SUMS.txt` lists hashes of the files inside this archive. Run `sha256sum -c SHA256SUMS.txt` after extraction.

## License

MIT. See `LICENSE.txt`.
