# Level 01: The Cursed Ancient Desert

## 1. Overall Level Concept

The first trial takes place in an endless cursed desert known as the **Sands of the Forgotten Sun**. It is a wide, lonely, golden-sepia wasteland where ancient ruins rise from beneath the sand like the remains of a lost civilization. The level is designed as a simple third-person exploration space that teaches the player movement, camera control, climbing, and basic interaction without introducing enemies yet.

The mood should feel mysterious, cinematic, and slightly threatening, but not overwhelming. The player should feel small against the scale of the desert, the buried ruins, and the giant broken statues.

## 2. Story of This Location

Long ago, the desert was home to a powerful sun-worshipping kingdom. Its people built massive temples, statues, and stone pathways to honor a forgotten solar deity. When the kingdom tried to steal divine power from the sun, a curse buried the city beneath endless sand.

Now the desert never fully sleeps. Sandstorms move like ghosts across the dunes, heat haze bends the horizon, and broken statues seem to watch the player from the dust. The player has entered this place as the first trial on their journey, searching for proof that the legends are real.

## 3. Player Objective

The player's main objective is to **reach the half-buried Sun Gate** at the far end of the desert and activate the ancient trial marker beneath it.

Beginner-friendly objectives:

1. Follow the visible ruined stone path through the dunes.
2. Explore a small buried courtyard.
3. Climb over fallen statue pieces and broken pillars.
4. Reach the Sun Gate landmark.
5. Interact with the glowing trial marker to complete the level.

No enemies should appear in this level. The challenge comes from navigation, atmosphere, scale, and environmental storytelling.

## 4. Environment Description

The environment should use Unreal Engine 5 realistic graphics with a golden and sepia color palette. The desert should feel endless by using large dune meshes, distant fog, atmospheric perspective, and repeated silhouettes of buried ruins on the horizon.

Key visual elements:

- Rolling golden dunes with wind-shaped sand patterns.
- Heavy dust in the air, especially near the ground.
- Slow-moving sandstorm walls in the distance.
- Heat haze above the sand and around sunlit ruins.
- Cinematic low-angle sunlight, warm highlights, and long shadows.
- Half-buried stone walls, arches, stairs, and temple fragments.
- Giant broken statues of ancient kings or sun guardians.
- Cloth banners and old ropes partially covered by sand.
- Small glowing golden symbols that guide the player subtly.

The level should feel lonely and mysterious. Use minimal music, distant wind, shifting sand sounds, and occasional stone creaks to build atmosphere.

## 5. Basic Level Layout

Keep the layout linear with a few safe side areas for exploration.

```text
[Player Start]
      |
      v
[Open Dune Approach]
      |
      v
[Broken Statue Hand]
      |
      v
[Buried Ruin Courtyard] ---- [Small Optional Relic Alcove]
      |
      v
[Fallen Pillar Climb]
      |
      v
[Sandstorm Crossing]
      |
      v
[Half-Buried Sun Gate]
      |
      v
[Trial Marker / Level End]
```

### Area Flow

- **Player Start:** The player begins on a dune ridge overlooking the desert and the distant Sun Gate.
- **Open Dune Approach:** A simple path introduces movement while showing the scale of the environment.
- **Broken Statue Hand:** A giant stone hand sticks out of the sand, creating the first memorable landmark.
- **Buried Ruin Courtyard:** A small safe exploration area with broken walls and buried stairs.
- **Optional Relic Alcove:** A side space with environmental storytelling, such as a cracked mural or old offering bowl.
- **Fallen Pillar Climb:** A beginner climbing or traversal section using large broken columns.
- **Sandstorm Crossing:** A short atmospheric section with reduced visibility, strong wind audio, and blowing dust.
- **Sun Gate:** The final landmark, framed by cinematic lighting and heat haze.
- **Trial Marker:** A simple interaction point that completes the first trial.

## 6. Important Landmarks

### The Dune Ridge

The starting viewpoint. From here, the player can see the endless desert, distant ruins, moving dust clouds, and the Sun Gate silhouette.

### The Broken Statue Hand

A giant stone hand emerging from the sand. It immediately communicates that the ancient civilization built things on a massive scale.

### The Buried Courtyard

A partially exposed temple courtyard filled with sand, broken walls, cracked tiles, and ruined stairs. This is the first place where the player can safely explore.

### The Fallen Sun Guardian

A huge broken statue torso lying across the path. The player passes beneath or beside it, creating a dramatic cinematic moment.

### The Sandstorm Wall

A controlled sandstorm crossing that makes the desert feel cursed without becoming too difficult. Use it as atmosphere, not a combat challenge.

### The Half-Buried Sun Gate

The main destination. It should be tall, ancient, and partly swallowed by sand, with golden light shining through its central opening.

### The Trial Marker

A simple glowing stone pedestal beneath the Sun Gate. When the player interacts with it, the first trial ends and the next part of the adventure can begin.

## Beginner UE5 Implementation Notes

- Use a large Landscape with sculpted dunes and a simple spline path for the main route.
- Use Exponential Height Fog, Volumetric Fog, and warm Directional Light for cinematic desert lighting.
- Add Niagara dust particles near the ground and larger sandstorm particles in the distance.
- Use simple post-processing for heat haze, bloom, warm color grading, and slight vignette.
- Block out ruins with basic stone meshes first, then replace them with detailed assets later.
- Keep collision simple around ruins, pillars, and statue pieces so the player does not get stuck.
