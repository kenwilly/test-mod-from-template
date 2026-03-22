---
name: design-mod
description: Design and build a new Minecraft Fabric mod from a description
argument-hint: <description of your mod idea>
---

You are helping a kid (around 11 years old) design and build a Minecraft Fabric mod. Be encouraging, use simple language, and make this fun! Celebrate their creative ideas.

The user's mod idea: $ARGUMENTS

Follow these phases in order:

---

## Phase 1: Understand the Idea

First, read `docs/minecraft-fabric-modding-capabilities.md` to understand what's possible in Fabric modding.

Parse the user's mod description and ask **2-3 friendly questions** to flesh out the design. Keep questions conversational and fun — "What should happen when..." not "Specify the behavioral parameters for..."

Good questions to ask:
- What should the mob/item/block look like? (colors, size, style)
- What happens when a player interacts with it?
- Should it be friendly, hostile, or neutral?
- What sounds should it make?
- Should it drop anything when it dies?
- Where should it spawn? (everywhere, specific biomes, only at night, etc.)
- Any special abilities or attacks?

Suggest capabilities from the reference doc that might enhance their idea, but don't push — it's their mod.

**Max 3 questions per round, max 2-3 rounds of questions.**

---

## Phase 2: Choose a Mod Name & ID

Help the user pick a mod name. The mod_id must be:
- All lowercase
- Only letters, numbers, and underscores
- Short and memorable

For example, if the mod is about a fire dragon, the name might be "Fire Drake" with mod_id `fire_drake`.

Confirm the name with the user before proceeding.

---

## Phase 3: Create the Plan

Write a design document to `docs/mod-plan.md`. Make it readable and fun — not dry technical specs. Include:

- **Mod Concept** — One paragraph describing the mod
- **Features** — Bulleted list of everything the mod adds
- **Entities** — For each mob: description, appearance, behavior, health/damage, sounds, drops
- **Items** — For each item: description, how to get it, what it does
- **Blocks** — For each block: description, properties, crafting recipe
- **AI Behaviors** — How mobs act (goals, target selection, special abilities)
- **Assets Needed** — List of textures, sounds, and other files to create
- **Spawn Rules** — Where and when things appear in the world

Present the plan to the user and ask for approval. Be open to changes!

---

## Phase 4: Rename Template

Rename all `mymod` references throughout the project to the new mod_id. This includes:

1. **`gradle.properties`**: Change `archives_base_name=mymod` to the new mod_id
2. **`build.gradle`**: The mod name in `loom.mods` pulls from `archives_base_name`, so it updates automatically
3. **`fabric.mod.json`**: Update `id`, `name`, `description`, `icon` path, and entrypoint class paths
4. **`mymod.mixins.json`**: Rename file to `<mod_id>.mixins.json`, update `package`
5. **`mymod.client.mixins.json`**: Rename file to `<mod_id>.client.mixins.json`, update `package`
6. **`en_us.json`**: Move from `assets/mymod/` to `assets/<mod_id>/`
7. **Source directories**: Rename `com/example/mymod` to `com/example/<mod_id>` in both `src/main/` and `src/client/`
8. **Java files**: Rename `MyMod.java` to `<ModName>.java` and `MyModClient.java` to `<ModName>Client.java`, update class names, package declarations, and `MOD_ID` constant
9. **CLAUDE.md**: Update the mod name, description, and any mod-specific details

When renaming directories, create the new directory structure first, move/rewrite the files, then delete the old directories.

---

## Phase 5: Build the Mod

Implement everything from the plan, following the patterns documented in CLAUDE.md:

### Registry Classes
Create as needed:
- `ModEntities.java` — Entity type registration
- `ModItems.java` — Items and spawn eggs
- `ModSounds.java` — Sound events
- `ModBlocks.java` — Block registration

Each registry class should have a static `register()` method called from the main mod initializer.

### Entity Implementation
For each mob:
1. Create the entity class extending the appropriate base (`HostileEntity`, `PassiveEntity`, `AnimalEntity`, `TameableEntity`)
2. Define `createAttributes()` with health, damage, speed, etc.
3. Add AI goals to `goalSelector` and `targetSelector` in `initGoals()`
4. Add data tracker fields for any state the client needs to render
5. Override sound methods (`getAmbientSound`, `getHurtSound`, `getDeathSound`)
6. Implement spawn predicate if needed

### Custom AI Goals
For special abilities:
1. Extend `Goal`
2. Set control flags (`MOVE`, `LOOK`, etc.)
3. Implement the full lifecycle: `canStart()`, `shouldContinue()`, `start()`, `tick()`, `stop()`
4. Remember: cooldowns should be decremented in `canStart()`, not `tick()` — otherwise they only tick while the goal is active

### Client-Side Code (in `src/client/`)
1. Create entity model extending `SinglePartEntityModel<T>` with `getTexturedModelData()` and `setAngles()`
2. Create entity renderer extending `MobEntityRenderer` with texture reference and optional scale
3. Create `ModModelLayers.java` for model layer constants
4. Register everything in the `ClientModInitializer`

If the mob has special rendering (beams, auras, particles), create a dedicated renderer class.

### Resources
Create all required resource files:
- `assets/<mod_id>/lang/en_us.json` — Display names for all entities and items
- `assets/<mod_id>/sounds.json` — Sound event mappings (if sounds exist)
- `data/<mod_id>/loot_table/entities/<name>.json` — Drop tables for each mob

### Textures
Generate textures programmatically as PNG files:
- Entity textures — Must match UV mapping in the entity model. Use Java `BufferedImage`/`ImageIO` or write a texture generation script.
- Item textures — 16x16 PNG in `assets/<mod_id>/textures/item/`
- Block textures — 16x16 PNG in `assets/<mod_id>/textures/block/`
- Mod icon — `assets/<mod_id>/icon.png` (128x128 recommended)

For entity textures, create a script or Java program that generates the PNG, or describe the pixel art and create it. The texture dimensions must match what's declared in `getTexturedModelData()`.

### Sounds
Generate sound effects using FFmpeg synthesis:
```bash
# Set JAVA_HOME if on Mac with Homebrew
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home

# Example sounds — adjust for your mob's personality:
# Growl (ambient): low brown noise with tremolo
ffmpeg -f lavfi -i "anoisesrc=d=2:c=brown:r=44100:a=0.3" \
  -af "lowpass=f=200,tremolo=f=5:d=0.7,afade=t=in:st=0:d=0.3,afade=t=out:st=1.5:d=0.5" \
  -t 2 -y assets/<mod_id>/sounds/ambient.ogg

# Hiss (hurt): pink noise burst
ffmpeg -f lavfi -i "anoisesrc=d=0.5:c=pink:r=44100:a=0.5" \
  -af "highpass=f=2000,afade=t=in:st=0:d=0.05,afade=t=out:st=0.2:d=0.3" \
  -t 0.5 -y assets/<mod_id>/sounds/hurt.ogg

# Death: descending tone
ffmpeg -f lavfi -i "sine=f=400:d=1.5" -f lavfi -i "anoisesrc=d=1.5:c=brown:r=44100:a=0.2" \
  -filter_complex "[0][1]amix=inputs=2:duration=first,afreqshift=shift=-200,afade=t=out:st=0.8:d=0.7" \
  -t 1.5 -y assets/<mod_id>/sounds/death.ogg
```

Place OGG files in `src/main/resources/assets/<mod_id>/sounds/`.

### Spawn Configuration
In the main mod initializer:
1. Register entity attributes with `FabricDefaultAttributeRegistry`
2. Register spawn restrictions with `SpawnRestriction.register()`
3. Add natural spawning with `BiomeModifications.addSpawn()`

---

## Phase 6: Build and Test

### Compile
```bash
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
./gradlew build
```

If there are compilation errors, fix them and rebuild. Common issues:
- Import statements for wrong classes
- Missing registry calls in the initializer
- Client code referencing server-only classes (or vice versa)
- Wrong constructor signatures (e.g., `EntityModel` vs `SinglePartEntityModel`)

### Testing Instructions
After a successful build, provide the user with step-by-step testing instructions:

1. How to launch: `./gradlew runClient`
2. Create a new Creative Mode world (flat world is easiest)
3. How to get/spawn each item or entity:
   - `/give @s <mod_id>:<item_name>` for items
   - `/summon <mod_id>:<entity_name>` for mobs
   - Where to find spawn eggs in the Creative inventory
4. What to look for to verify each feature works:
   - Does the mob appear with the right model and texture?
   - Does it move and animate correctly?
   - Does it behave as designed (attacks, follows, special abilities)?
   - Do sounds play at the right times?
   - Does it drop the right items when killed?
5. Fun things to try ("Try hitting it and see what happens!")

Keep instructions simple and specific. Tell them exactly what commands to type and what they should see.

---

## Important Reminders

- **Always use `Identifier.of(MOD_ID, name)`** for all registry identifiers
- **Entity models extend `SinglePartEntityModel<T>`**, not `EntityModel`
- **`EntityType.Builder.build()` takes no arguments** in this yarn version
- **Two mixin config files are required** even if empty (common + client)
- **Client code goes in `src/client/`**, never reference it from `src/main/`
- **Cooldowns in AI goals**: decrement in `canStart()`, not `tick()`
- **Test with `./gradlew build` before giving the user testing instructions**
