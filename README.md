# AETHER FRONTIER — build notes and design plan

## How Wes Roth built the reference prototype

The accessible transcript of Wes Roth's December 11, 2026 video makes the workflow clearer than the short social summaries. He says he had already been building an EVE-like space-mining game that morning: the basic engine and mechanics existed, but the prototype had no 3D graphics yet. He asked Astra to make that existing game fully 3D and visually impressive; he says the transformation took roughly 30 minutes. It was not a from-scratch MMO generated in one shot.

He describes ships with shields, hit points and hull, a large carrier entering the battle, a Saturn-like ringed planet, and 100,000 visible drones. Crucially, he says the drones were not all individually controlled. In other words, the visual count is not the same thing as 100,000 independent AI/physics simulations. He also says some earlier work and existing assets were reused: some 2D material came from previous model work, and some 3D assets came from open-source models generated locally; Astra improved visual details such as lighting and movement and assembled the presentation. He then shows mining, scanning, loading ore into a hangar and returning to an asteroid belt. He explicitly says the larger player-driven economy was still future work. The persistent-agent discussion later in the video is a separate feature/experiment, not the technique used to draw the drone swarm.

## What this build does differently

1. **GPU swarm rendering.** WebGL 2 draws each drone as a tiny triangle in one instanced call. Each instance derives its orbit position and color from its instance ID in the vertex shader. The CPU does not create or update 100,000 separate game objects.
2. **A richer procedural environment.** A layered nebula shader, procedural planet surface, ring system, moons, station, asteroid field, a carrier, engine glow, salvage nodes, projectile effects, and tactical radar create the world without downloaded textures or external 3D libraries.
3. **A playable loop, not only a fly-through.** Pilot steering, throttle, target lock, shield/hull damage, enemy pursuit and strafing, photon fire, drone-assisted attacks, scan pulses, asteroid mining, salvage credits, contract completion and ship upgrades are included.
4. **Mobile-first control.** Touch steering and throttle controls coexist with mouse and keyboard controls. The phone preset starts with a smaller swarm; tap the top mission panel to cycle 12K, 32K, 65K and 100K drones. The 100K setting is actual instanced geometry, but frame rate depends on the device GPU and browser.
5. **No backend required.** The whole single-player prototype is a self-contained HTML file. It needs no CDN, account, API key, game server or internet connection after download.

## Run

- Save `index.html` to the device.
- Open it in a recent Safari, Chrome, Firefox, or desktop browser with WebGL 2 enabled.
- On iPhone/iPad, open the file from Files and use the share/open-in-browser flow. IMPORTANT: ChatGPT attachment preview may display HTML as a static document instead of executing it. If buttons do not respond, this is an execution restriction of the preview, not a game-control setting. Open the file in Safari or another full browser over file:// or HTTPS.
- No network access is required after the file has been saved.

## Controls

**Touch:** left virtual pad steers; +/- adjusts throttle; FIRE is held to shoot; SCAN reveals contacts; MINE extracts a nearby asteroid; DRONES launches a homing volley; WARP boosts forward movement; FIT opens ship upgrades.

**Desktop:** WASD or arrow keys steer; Space fires; Shift engages warp; P pauses; drag the mouse over the scene to steer.

Tap the **BREAK THE SIEGE** mission panel to cycle carrier swarm density: 12,000 → 32,000 → 65,000 → 100,000.

## Scope and honest limits

This is a self-contained single-player prototype, not an MMO, not a networked persistent universe, and not a clone of EVE Online. Enemies, mining, contract progress, and credits are local simulations; progress is not shared across devices. The economy is a simple local credit loop, not a player-run market. A genuine shared universe would need an authoritative backend for identity, persistence, markets, economy, combat validation, and synchronization. GitHub Pages or similar free static hosting could publish the client, but it would not provide that backend. Since this build works offline, no server or external account has been created.


## ChatGPT iPhone app compatibility

The embedded ChatGPT preview may sandbox local HTML and prevent JavaScript/WebGL from starting. This revision detects unavailable WebGL 2 and launches a moving 2D compatibility scene with touch steering, weapons, warp, scan and drone feedback. For the full shader-lit 3D scene, save the HTML to Files and use Share → Open in Safari. If the preview suppresses all JavaScript, no code inside the HTML can override that host restriction; use Safari or publish the folder to an HTTPS static host.


## Running from the ChatGPT iOS app

The ChatGPT attachment viewer is not a guaranteed HTML runtime. It may render an attached `.html` file as a static preview, in which case **none of its JavaScript buttons can work**. This cannot be repaired by changing button CSS or event listeners inside the file. Use the app's Share/Save action to place the file in iOS Files, then choose Safari (or open a hosted HTTPS page in Safari). The compatibility renderer in this build is used only when JavaScript runs but WebGL 2 is unavailable.