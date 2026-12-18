# Overtone

I trained five small neural networks to play a techno set in the browser. Moss, the bassist, is a frog.

**[Play the band](https://abhishekmishragithub.github.io/overtone/)** · [Portfolio edition](https://abhishekmishra.dev/overtone/)

## Make your first drop

1. Use headphones. Choose Jazz, 30 sec and Play.
2. Tap **Voice drop**. Wait for the prompt. Say your name once in about a second. The band chops the sample into a build, plays the name in a break, then drops into techno.
3. Tap **Save WAV**. On a phone, finish with Download WAV or Share → Save to Files.

## Give the band directions

A cue is a musical change that starts on the next available bar. A bar lasts 1.6 seconds. Watch the countdown. Try switching styles during playback, clicking Build up for four bars followed by a drop, or clicking Drop the beat for a four-beat pickup. Count 4, 3, 2, 1 with the band. Tap a musician to mute them. Tap squares to loop a custom part. Undo reverses the last edit.

Type “play jazz”, “mute bass for four bars”, “only keys”, “more swing”, “make it darker” or “drop the beat” and press Cue. Talk asks before sending four seconds of voice through Vercel to Smallest AI Pulse and Electron. The shared beta has a 50-request total cap and a three-per-minute IP limit. Typed cues stay local. The public app maps a limited vocabulary to musical controls. If speech recognition is unavailable, use the text box. Voice drop is a separate local sampler. It never uploads the name clip.

## Inside a bar

The five networks predict musical symbols, with 3,749 learned parameters combined. Each player draws three patterns. Musical rules shape and score them. The arranger applies transitions and your edits. A synthesizer turns these events into stereo audio in the browser. Open the decision inspector below the grid to compare the choices. The clock, sections, hooks and transition rules are programmed. A take uses a random seed and can be replayed by rewinding. New take clears the sample and changes the seed.

This repository contains the playable static release. Serve the folder on localhost for development. Use HTTPS for microphone access on a phone. The site theme includes work by Mahendrata Harpi. See PORTFOLIO-THEME-LICENSE.txt and the included font license.

Built by [Abhishek Mishra](https://abhishekmishra.dev/).
