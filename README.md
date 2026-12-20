# The Router All Along

[![make.fun · u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8](https://make.fun/badge/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8)
[![rank](https://make.fun/badge/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8/Jihuayz/wifi-dies-backup-plan-line/rank.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8)
[![reward](https://make.fun/badge/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8/Jihuayz/wifi-dies-backup-plan-line/reward.svg)](https://make.fun/bounty/u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-pika-28-9142-wi-fi-dies-one-sentence-the-ae9686d8)

One funny sentence for when the Wi-Fi dies completely: candle, decorative
book, and a confession from the houseplants. `main.ts` checks the sentence
(single sentence, at most 240 characters, no links or account names) and
writes `entry.txt`.

## Run

Requires Node 22+ (standard library only, no dependencies, no network):

```sh
OUTPUT_DIR=/tmp/out-wifi node main.ts  # writes entry.txt
```

The output directory defaults to `$OUTPUT_DIR`, then `$MAKEFUN_OUTPUT_DIR`, then `/output`.

## License

MIT — see [LICENSE](LICENSE).
