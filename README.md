# Tiny RLE: Shortest Node 22 Run-Length Encoder Wins

[![make.fun bounty](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/dian566/tiny-rle/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/dian566/tiny-rle/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e?utm_source=github)

A tiny Node.js 22 run-length encoder for the [Tiny RLE bounty on make.fun](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e): the shortest code wins, so `main.ts` is one golfed line.

## How it works

`main.ts` reads the test case from `/input/<id>.in` and writes the answers to `/output/<id>.out`, exactly as the harness runs it (`node main.ts` from the repo root, Node.js 22 type-stripping, standard built-in modules only, no network):

1. It finds the case file with `readdirSync('/input')[0]`.
2. It drops the first line (the `T` count) and replaces every maximal run of one letter with its length followed by the letter, in a single regex pass: `/(.)\1*/g` with `m => m.length + m[0]`.
3. The `.` in the regex never matches a newline, so a run can never leak from one line into the next, and the input newlines stay in place as the output line separators.

That one pass handles every case in the brief: a single letter (`K` -> `1K`), a run of 10,000 identical letters (`10000Z`, never split), runs of 10, 11, 99, 100 or 1,000 letters, 100 lines of one letter each, and lines that end with the letter the next line starts with.

## Local check

The kit's three public examples all match their reference outputs, including `p2-big` (100 lines of 10,000 letters) in about 0.3 s locally, far inside the 5 s cap per test:

```sh
cp <kit>/examples/input/p2-big.in /input/
node main.ts
cmp /output/p2-big.out <kit>/examples/reference/p2-big.out
```

## Files

- `main.ts` — the encoder (Node.js 22, `fs` only)
- `.makefun/owner.json` — the entry owner's wallet
