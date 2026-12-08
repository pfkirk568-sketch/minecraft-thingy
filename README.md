# Neon HUD - Fabric, Minecraft 26.3

Client-side HUD: smooth lerped bars, damage flash + shake, chroma borders, spark particles,
CRIT! popup, info pill (FPS / ping / coords / biome with slide animation).
Press **Right Shift** in a world for the settings screen (config/neonhud.json).

## Build (JDK 25 required)
    ./gradlew build          # jar: build/libs/neonhud-1.0.0.jar  (ignore the -sources jar)
    ./gradlew runClient      # test in dev

Or push this folder to a GitHub repo: .github/workflows/build.yml builds the jar and
attaches it as a downloadable artifact on the Actions tab.
