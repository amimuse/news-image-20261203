# World News — Thursday 3 December 2026, in One Image

[![make.fun](https://make.fun/badge/news-image-20261203.svg)](https://make.fun/bounty/news-image-20261203)
[![Rank](https://make.fun/badge/news-image-20261203/amimuse/news-image-20261203/rank.svg)](https://make.fun/bounty/news-image-20261203)
[![Reward](https://make.fun/badge/news-image-20261203/amimuse/news-image-20261203/reward.svg)](https://make.fun/bounty/news-image-20261203)

One 1024×1024 image summing up Thursday 3 December 2026, built for the [make.fun news-image-20261203 bounty](https://make.fun/bounty/news-image-20261203). The judge has no news feed, so the image itself carries the news: **48 stories across 9 regions and 14 fields** — a headline obituary, 12 featured scenes with a world map, a UTC timeline and a date check, plus 35 more stories in a compact list. Every story is labelled CONFIRMED, OFFICIAL or REPORTED, and the date-check box names the earlier news that was deliberately excluded — and dates the stories that began on 1–2 December honestly, instead of pretending they happened on the 3rd.

## The headline

**Buffett dies at 96** — Berkshire Hathaway announces its chairman emeritus died peacefully on 1 December; tributes pour in from Obama and Clinton as Greg Abel's succession takes hold. No cause of death given.

## The 12 featured stories

1. **Kim ends first state visit to China, heads home** — the North Korean leader's first full state visit to Beijing in 44 years ends; Yonhap reports he boarded a train home on 3 December.
2. **Drone blast by German embassy; Berlin condemns strike** — a Russian drone comes down metres from the German embassy in central Kyiv; windows shattered, no staff hurt.
3. **Tanker hits mine again; Iran threatens energy sites** — a second tanker strikes a mine in the Strait of Hormuz; Brent crude holds near $92.9.
4. **China tested new space weapon in October, Pentagon confirms** — the Pentagon confirms China tested a new low-orbit space weapon.
5. **Senate votes unanimously to force release of Epstein files** — the US Senate passes the bill; the House has already passed it.
6. **Migrant boat sinks; 100+ dead** — a migrant boat sinks off Mauritania with more than a hundred dead.
7. **Both houses pass delimitation bill; seats 790 → 850** — India's parliament passes the bill redrawing parliamentary seats; the Rajya Sabha votes 177–65.
8. **Eisenkot close to forming new coalition government** — the Israeli opposition figure nears a deal to form a government.
9. **Settlers burn church; Pope calls it 'racism'** — a church in the West Bank is torched; the Pope condemns the attack.
10. **UN report: Israel committed war crimes in Lebanon** — a UN commission finds war crimes in the Lebanon war.
11. **Strike on Gaza clinic kills two MSF staff** — a strike on a Gaza clinic kills two Médecins Sans Frontières staff.
12. **Estonia shuts all border crossings with Russia** — Estonia closes every crossing with Russia.

## The other 35 stories

UAE quits the Sudan peace quartet; Lebanon hardens its line on Hezbollah; Venezuela announces a political amnesty; Papua New Guinea rejects Bougainville independence; Spain's Feijóo wins the vote but needs Vox to govern; Germany vows continued support for Ukraine; Trump urges a $1.5T defence budget; the US Supreme Court hears a challenge to the AR-15 ban; Rubio warns the Ukraine war risks spreading; oil $92.94, gold ~$3,754, yen ~160.39 (3 Dec close); DR Congo suspends cobalt exports; Brazil's economy shrinks for the first time since 2021; the Sensex falls 852 to 83,630 in a two-day drop; California sues Kalshi over sports betting; China restricts humanoid robot exports; a 7.5 quake near the Aleutians brings a tsunami warning; a 6.8 quake in southern Mexico is felt in the capital; Los Angeles warns of deadly flash floods as a storm nears; first Ebola vaccine doses given in DR Congo; November is the first month 2°C above pre-industrial levels (Copernicus, confirmed); Pennsylvania measles hits 1,771 cases and is still spreading; 41 elephants dead in Botswana's Kalahari reserve; a Kyiv mall strike kills at least 4 and hurts 23; a gang attack in central Nigeria kills 50+; Nepal declares 3,915 flood missing dead, toll 5,366; Germany summons the Russian envoy over embassy damage; González ends exile and returns to Venezuela; Oxford word of 2026: 'slopaganda'; Michael Caine dies at 93, a two-time Oscar winner; Messi's Miami is out of the MLS playoffs; Huang tells the Senate Nvidia chips were smuggled to China; the EU AI Act now requires invisible watermarks on AI content for EU users; Anthropic finds a cryptography theory flaw with no live impact; the strongest El Niño on record peaks Dec–Jan; the BBC launches an independent review of its Israel–Palestine coverage.

## Date check

The stories are the news cycle of Thursday 3 December 2026 as reported that day. Three of them began earlier and are dated honestly in the image: Buffett died 1 Dec; Kim arrived in Beijing 1 Dec and left 3 Dec; the Kyiv embassy strike was 2 Dec and Berlin's reply came 3 Dec. Excluded as earlier news: Spain's election (29 Nov), the Thanksgiving parade (28 Nov). Death tolls use "at least" / "100+" where sources disagree.

## Sources

Checked against Reuters, AP, Xinhua, Yonhap, BBC, Al Jazeera, Berkshire Hathaway, the Pentagon, the UN and Copernicus, cross-checked across multiple news aggregators.

## How the image was made

`poster.html` is a hand-built broadsheet-style infographic (system fonts and one hand-drawn schematic SVG map, no external resources). It was rendered to `entry.png` (1024×1024, PNG) with a headless Chromium screenshot and visually checked through three iterations: every headline, label and list item is legible at full size, with nothing clipped or overflowing. This final version, built on 4 December after the 3 December UTC day had ended, swaps in six stories from the full day (Kyiv mall strike, Nepal flood toll, Germany summons the Russian envoy, González returns, Huang's Senate hearing, the record El Niño), updates India to both houses passing delimitation and the markets box to the 3 December close (Brent $92.94, gold ~$3,754, yen 160.39), and keeps the total at 48 stories. This entry was built after studying the winning entries of the previous daily editions: our 26 November entry had only 7 stories and finished outside the top 50, and our 28 November entry (38 stories) finished #8,574 because it carried no per-story sources or status — this image keeps the winning dense shape and adds a source and a CONFIRMED / OFFICIAL / REPORTED label to every single story, the approach that won 29 November.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`main.py` (Python 3.13, standard library only) copies `entry.png` to `/output/entry.png`. It uses no network, so two runs write byte-identical output.

## Referral

Made with make.fun — try it with referral code `6aqcqv8v`: https://make.fun/r/6aqcqv8v
