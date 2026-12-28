# Broker voice agents

Two AI voice agents for real estate brokers. One calls flat owners, the other calls buyers. The AI makes the first call, and a person takes over from there.

**[Open the live demo](https://s-scb.github.io/broker-ai-calls/)** (English and German)

[![Preview of the 73-second explainer video](assets/img/poster.jpg)](https://s-scb.github.io/broker-ai-calls/)

## The two calls

| Agent | Calls | Goal |
|:--|:--|:--|
| **Laura** | A flat owner | Find out if a sale is imaginable, and if a broker may call |
| **Lucy** | A buyer with a search profile | Present one matching flat and note a viewing time |

Each call ends in a structured result with set fields, so a broker can see what to do next without listening to a recording.

## Rules both agents follow

- They say they are an AI in the first sentence.
- They check who is on the phone before they share any detail.
- They never invent numbers, value a flat or negotiate a price.
- A "no" ends the topic. "Don't call me again" is saved.

## Status

This is a working demo with made-up people and flats. In one live test call, replies took 0.9 to 1.3 seconds. It has not been used on real phone lines yet. The demo page lists what is still needed for that.

## Built with

ElevenLabs for the voice agents. The page is plain HTML, CSS and JavaScript, hosted on GitHub Pages. This repo holds the published page.
