# 魔法動物：尋找小房子

Complete browser RPG based on HH5 L4 story pages 2–17, 75 segments of original Chinese dialogue/narration and supplied Spanish. Four selectable child protagonists, replayable character dialogue, 3 chapters, school map quests, direction exercises, dangerous-path stopping, elephant trunk and riding interactions, water, owl dialogue, rock-paper-scissors with the original winner, animal matching, sunset and lantern discovery, final comprehension question. Device Mandarin voice and optional Spanish, saves locally. No dependencies. 

Run node --check dist/app.mjs, node --check dist/story.mjs and node --check dist/late-story.mjs.

Version 9: 12 feedback items covered: three-option stop phrase and direct pig click; numeric time comprehension before the source sentence; cow and elephant quests; illustrated trunk lift; walk-to-pond and choose any unvisited owl, then Xiaoli/Xiaoming/Jiajia quests; illustrated rock-paper-scissors, then pre-rendered riding pair comprehension; dusk lantern discovery prior to the answer; expressive reaction portraits. All 75 source segments retained. Generated event art and expression portraits are contained in dist/assets.

Version 10 audio preparation: original short procedural SFX stored under dist/assets/sfx; independent FX toggle, no added music or recorded voices. The voice-recordings.json manifest documents recording roles, file names, story lines, quiz lines and optional feedback. Mandarin system speech remains until the owner supplies recordings. 

Version 11 recording preparation: the owner's 105 pre-split Mandarin recordings have been matched to their full master recording and normalized with gain only. Scene-dependent voice casting, shuffled owl order, group dialogue and Q01–Q17 use original recording IDs; optional unlabeled feedback uses SFX rather than synthetic speech. Includes the three owner-provided tracks in a continuous music rotation.

Owner-supplied three music tracks: Whimsy in the Woods, Whimsy in the Woods (1), Whispers of the Elderwood. Level-matched and cyclically crossfaded in assets/music/bgm-rotation.m4a. Music, voice and SFX each have their own toggle. Soft gain attenuation under speech, not abrupt cuts.

Version 12: title-screen music starts on load when browser autoplay allows it; first pointer/key interaction starts it otherwise. The title has its own music toggle, kept synchronized with the in-game setting.

Version 13: recorded dialogue and spoken questions must finish before advancing or answering. Next/repeat/map/route controls and actor interactions are gated; the voice-off control releases the gate for deliberately silent play. A playback failure falls back safely rather than leaving the game stuck.
