# Contributing

## Requirements

- You must currently be waiting for Claude
- Your animation must loop forever, like your hope of getting a response
- No actual productivity. This is a safe space

## Accepted formats

- GIF (optimized — we're not animals)
- APNG if you're feeling fancy
- CSS animations if you've truly lost the plot

## How to contribute

1. Hit your Claude limit
2. Channel that mass of unspent creative energy into a looping animation
3. Optimize it (see below)
4. Open a PR with a title that conveys your emotional state

## Animation guidelines

- Must loop seamlessly. The waiting never ends and neither should your animation
- Keep it under 500KB. Claude already took your time — don't take people's bandwidth too
- Crop to the action. Nobody needs 480x480 pixels of existential white space around a 30px spinner

## Optimization

Run your GIFs through gifsicle before submitting:

```bash
gifsicle -O3 --lossy=80 --colors 32 input.gif -o output.gif
```

If your GIF is still over 500KB after optimization, it contains too much hope. Simplify.

## What we will not accept

- Anything that finishes
- Progress bars that reach 100%
- Animations with resolution or closure
- Productivity tools
