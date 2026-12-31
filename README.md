# Hi, I'm Nick

**When anyone can build anything, what's worth building?**

I'm a product manager, and that's the question I keep coming back to. AI is collapsing the distance between an idea and a
working thing, which leaves the harder parts: taste, judgement, and knowing when it's actually good. I explore that by
building games, instruments and strange software with AI agents, and by writing about what I find at
**[BPM (Big Product Management)](https://nickjmilani.substack.com)**.

These three run in your browser. Nothing to install.

<table>
<tr>
<td width="33%" valign="top">
<a href="https://nick-milani.github.io/ausciv/"><img src="https://raw.githubusercontent.com/nick-milani/ausciv/main/web/og-image.png" alt="AUSCIV: a hex map of Australia with a red target on the Pilbara"></a>
<h3>AUSCIV</h3>
<p>A satirical real-time strategy game: build Australia's AI economy from dirt to data centres.</p>
<p><a href="https://nick-milani.github.io/ausciv/"><b>Play</b></a> · <a href="https://github.com/nick-milani/ausciv">Code</a></p>
</td>
<td width="33%" valign="top">
<a href="https://hiddenforest-entertainment.github.io/pulse-the-koala/"><img src="https://raw.githubusercontent.com/hiddenforest-entertainment/pulse-the-koala/main/media/04-rave-parade.jpg" alt="Pulse the koala running through a rave parade in Berlin"></a>
<h3>Pulse the Koala</h3>
<p>A fast 3D platformer about a koala, a glowing tree and a mining billionaire. Nine zones, from Santa Cruz to Uluru.</p>
<p><a href="https://hiddenforest-entertainment.github.io/pulse-the-koala/"><b>Play</b></a> · <a href="https://github.com/hiddenforest-entertainment/pulse-the-koala">Code</a></p>
</td>
<td width="33%" valign="top">
<a href="https://hiddenforest-ent.github.io/vibe-zoo/"><img src="https://raw.githubusercontent.com/hiddenforest-ent/vibe-zoo/main/docs/img/social.png" alt="Vibe Zoo on the M-VAVE FM-1 synth"></a>
<h3>Vibe Zoo</h3>
<p>Free firmware that turns a pocket synth into a beginner's groovebox. Pick an animal, press play, make a house track.</p>
<p><a href="https://hiddenforest-ent.github.io/vibe-zoo/"><b>Play</b></a> · <a href="https://github.com/hiddenforest-ent/vibe-zoo">Code</a></p>
</td>
</tr>
</table>

## Under the hood

- **AUSCIV** is plain JavaScript and Canvas 2D, with no framework and no build step. The simulation is deterministic, so the
  same inputs always replay to the same battle. A Python pipeline turns public elevation data into the map, and 187 tests
  run on every push.
- **Pulse** is over 20,000 lines of TypeScript on three.js, with no art or audio files. Every model, course and sound is made
  in code, and each zone's soundtrack is synthesized live.
- **Vibe Zoo** is C running on a real synth, with the same instrument playable in the browser.

## [Prophecystack](https://github.com/nick-milani/prophecystack)

An integration platform where you describe the connection you want and a team of AI agents builds it: a web app, an iPhone
app and a command line. I built it from November 2025 to January 2026, while models and coding tools were changing month to
month, then set it aside. It taught me how quickly AI gets you to a capable product, and how much judgement the last 20%
still takes.

I wrote about [how it works](https://nickjmilani.substack.com/p/inside-a-vibe-coded-enterprise-app), and the [code is here](https://github.com/nick-milani/prophecystack).

<table>
<tr>
<td width="50%"><img src="images/prophecystack-agent.jpg" alt="The Prophecystack agent describing an alert pipeline it has just built"></td>
<td width="50%"><img src="images/prophecystack-workflow.jpg" alt="The Prophecystack workflow view: a trigger followed by two steps"></td>
</tr>
</table>

## Also building (private code)

### ARTIFACT

A story game set in a future Bay Area, built on a stochastic game engine. Type anything you like: an AI game
master plays it out, and when something's at stake, the dice decide. The characters have lives of their own. They roam the
city, make plans, and can befriend you or turn you down. In development, for release under Hidden Forest Entertainment.

<table>
<tr>
<td width="50%"><img src="images/artifact-rave.jpg" alt="ARTIFACT play screen: neon rope lights lead down to a clifftop rave"></td>
<td width="50%"><img src="images/artifact-chowder-house.jpg" alt="ARTIFACT play screen: the host of a foggy chowder house holds up his tide clock"></td>
</tr>
</table>

## Some things I've written

- [The State of AI Monetization](https://nickjmilani.substack.com/p/the-state-of-ai-monetization): why I think AI pricing is in its 3G phase
- [The hard tech transition](https://nickjmilani.substack.com/p/pm-guide-to-infinite-money-glitch-ecosystem): the energy, compute and robotics flywheel, and the post behind AUSCIV
- [What's the hardest part about building enterprise AI agents?](https://nickjmilani.substack.com/p/whats-the-hardest-part-about-building)

Pulse and more to come are released under [Hidden Forest Entertainment](https://github.com/hiddenforest-entertainment).
Views here are my own, not my employer's.
