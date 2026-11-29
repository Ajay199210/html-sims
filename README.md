# Sims

Interactive physics and effects simulators that run in the browser. Each sim is a single self-contained HTML file: there is no build step and nothing to install.

**Live site:** https://ajay199210.github.io/html-sims

## Simulators

- **3D Beating Heart**: a heart you can rotate and cut open to see the chambers, valves and blood flow
- **Effects Playground**: confetti and other particle effects
- **Glass Crack Simulator**: strike a pane with a stone, hammer or bullet
- **Liquid Splash Simulator**: pressure-driven jets, droplets and a rippling pool
- **Mechanical Flywheel Simulator**: acceleration, inertia and friction braking
- **Pump Circuit Simulator**: a battery, motor and pump that inflate a balloon
- **Punching Bag**: chained punches and combos
- **Rubber Band Slingshot**: stretch, release and hit targets
- **Shake & Pop Bottle**: shake until the pressure pops the cork
- **Thermostat Simulator**: heating, thermal inertia and heat loss

The `archive/` folder holds earlier versions of the thermostat and flywheel sims.

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server
```

Then go to http://localhost:8000.

## Credits

The simulators and the index page were generated with [Claude Code](https://claude.com/claude-code), Anthropic's AI coding assistant.
