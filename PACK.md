# The Lighthouse That Walked Away: Production Pack
1080x1920, 30 fps, 31.2 s (936 frames). Voice: voice.wav (mono, 44.1 kHz).

## Script
The ocean was eating a lighthouse. So engineers did something wild. They walked it away.
In eighteen seventy, Cape Hatteras Lighthouse stood fifteen hundred feet from the sea. Eventually, the waves were sixty feet away.
So they lifted it. Thousands of tons of brick, on hydraulic jacks. Then they pushed it along steel tracks, five feet at a time.
Twenty-three days later, it had crept almost three thousand feet through the forest.
Half a mile, just to stand where it began: fifteen hundred feet from the sea.

## Facts (NPS): built 1870, 1500 ft from sea; ocean within 60 ft before move; moved 2,900 ft, June 17 - July 9 1999 (23 days); 5-ft jack increments; set back about 1,500 ft.

## Timing (s / frame)
The ocean was eating a lighthouse 0.00/0 | So engineers did something wild 2.12/64 | They walked it away 4.23/127 | In eighteen seventy... 5.97/179 | Eventually, the waves... 11.00/330 | So they lifted it 13.86/416 | Thousands of tons... 15.04/451 | Then they pushed it... 18.35/550 | Twenty-three days later... 21.82/655 | Half a mile, 26.46/794 | just to stand where it began: 27.47/824 | fifteen hundred feet from the sea. 29.17/875
Every visual reaction lands 0-3 frames before its word.

## Shots (frames)
1. 0-54 low wide, waves chew beach below striped tower, creeping push.
2. 54-179 whip to cartoon engineers with blueprint (ting f62); on "walked" (f124) stubby cartoon legs pop out under the tower and tiptoe (the one gag).
3. 179-330 1870 wide, carved plaque "1870" (not mirrored), dashed line tower-to-sea "1,500 FT", slow crane back.
4. 330-416 storm light, waves reach base, line shrinks to "60 FT", 3-5 degree roll.
5. 416-550 jacks clamp and lift (f413), crane through the deck as jacks pump.
6. 550-655 low push along steel track, jacks extend/retract/reset every 15 frames, "5 FT" ticks.
7. 655-782 calendar flips 1 to 23 (f653), tracking beside tower crawling through forest, day-dusk-day light.
8. 782-936 pull back and up (f792) old site, path, new site; settle with sea in distance, line reads "1,500 FT"; sting f873; end with creeping push.

## Sound
Music: short march loop (kick/snare, plucked bass, brass pad) enters f54, stops on twist at f873, low drone continues.
SFX: f0 wave crash + ocean bed; f56 whoosh; f62 ting; f124 pop + 3 thunks; f177 whoosh + plaque ting; f240 pencil zip; f329 rumble + wave; f413 metal clamp + hydraulic hiss; f451-541 pump chug, brick groan; f550-639 ratchet every 15 f, steel scrape; f653 23 paper flips; f690-780 forest wind, leaves, creak; f792 whoosh; f873 sting then drone.
Levels via mix.py only: music -6.0 dB vs voice, SFX at or below, peaks capped 0.7x voice peak.

## Claude Code prompt
Use the cartoon-audio-short skill. Skip to Stage 4. voice.wav, SKILL.md, kit/ and PACK.md are in this repo. Title: "The Lighthouse That Walked Away". Follow the shot list and timing in PACK.md. Send me the stills contact sheet before the long render, then render, mix with mix.py, run finish.sh and give me the MP4.
