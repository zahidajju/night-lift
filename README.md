# Night Lift

A browser horror game. Ride the lift down through the Halvard Tower. At every floor the doors open on their own and someone walks toward you down the hallway. Close the door if they aren't human.

- Five nights, with new rules each night
- Optional microphone mode: some of the things out there hunt by sound
- Single static `index.html`, no build step

Play: https://night-lift.pages.dev

## Deploy

```
npx wrangler pages deploy site --project-name night-lift --branch main
```

`site/` holds the deployed copy of `index.html` plus a `_headers` file.
