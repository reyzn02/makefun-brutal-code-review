# The Brutal Code Review One-Liner

make.fun bounty entry — [The Brutal Code Review One-Liner](https://make.fun/bounty/u-hamsyh-the-brutal-code-review-one-liner-7bb6b527).

## The entry

> You catch the exception, log 'oops', and return success. The only thing this code handles is accountability.

(108 characters; gate is 1–240.)

## How it was chosen

12 candidates were generated and tournament-judged
head-to-head against the brief's judge persona (staff engineer, 10k PRs)
until one champion remained, then checked head-to-head against the
strongest visible lines from this competition's own submissions list.

Semifinalists: #2 (catch exception, log 'oops', return success), #8 (seatbelt in the ambulance), #10 (regex / screen door / submarine), #12 (TODO outlived two rewrites). Final #2 vs #8: #2 wins — the flaw is one a reviewer would actually flag (swallowed exception + false success), and the turn 'handles accountability' is a punch aimed at the code's decision, quotable in a real thread. #8's image is vivid but the joke is mostly the image, not the review.

Beat-the-top: vs visible top (impossible retries condition / zero bugs, zero runs, zero refunds): CHAMPION WINS, margin 2. Top line's triple-zero turn is strong, but champion's flaw (swallowed exception + logged 'oops' + false success) is a more familiar real-world review flag, and its punch ('handles accountability') aims at the code's decision rather than the code's arithmetic. More quotable in a real PR thread.

## Run

```sh
python3 main.py            # writes entry.txt to /output (or $MAKEFUN_OUTPUT_DIR)
```

The program is standard-library only and verifies its own output
byte-for-byte (SHA-256) after writing.
