# Minecraft Fabric Modding Capabilities Reference

A comprehensive reference of everything a Fabric mod can do on Minecraft 1.21.1. Written from the perspective of the Catzilla project — our first mod — to help plan future work with full awareness of what's possible.

## How to Use This Document

Each capability entry includes:
- **What it is** — one-sentence summary
- **What's involved** — implementation approach (2-3 sentences)
- **Complexity** — Simple / Moderate / Complex / Very Complex
- **Catzilla status** — whether we've already done this

The [Complexity Guide](#complexity-guide) at the end provides a quick-reference table.

---

## What We've Already Done (Catzilla Baseline)

Catzilla implements a single custom hostile mob with the following features:

| Feature | Implementation |
|---------|---------------|
| **Custom entity** | `CatzillaEntity` extending `HostileEntity`, registered via `ModEntities` |
| **Entity attributes** | 200 HP, 7 attack damage, 0.35 speed, 48 follow range, 6 armor, 0.8 knockback resistance |
| **AI goals** | Swim, custom laser attack, melee attack, wander, look at player, look around |
| **Target selectors** | Revenge, prefer fighting other Catzillas, then hunt players |
| **Custom AI goal** | `CatzillaLaserAttackGoal` — charge-up, sustained fire, cooldown, range-checked |
| **Data tracker sync** | `BEAM_TARGET_ID` (Integer) and `IS_FIRING_LASER` (Boolean) synced server→client |
| **Entity model** | `CatzillaEntityModel` extending `SinglePartEntityModel` — head, ears, body, tail, 4 legs |
| **Model animation** | Head tracking, leg walk cycle (cosine), tail swish (sinusoidal) |
| **Entity renderer** | `CatzillaEntityRenderer` with 3× scale, shadow, laser beam delegation |
| **Beam renderer** | `CatzillaLaserRenderer` — cross-shaped translucent quads, color transition during charge, full-bright |
| **Spawn egg** | `SpawnEggItem` registered in `ModItems` (dark gray / red) |
| **Spawn rules** | Overworld, night-only, on ground, weight 5, always solo |
| **Loot table** | JSON loot table — drops 1-3 diamonds |
| **Sound events** | 4 sounds (ambient, hurt, death, laser) registered via `ModSounds`, OGG files |
| **Localization** | `en_us.json` with entity and spawn egg names |
| **Client/server split** | Separate `src/main/` and `src/client/` source sets, two mixin configs |
| **Textures** | Entity texture (128×128), beam texture (64×16), mod icon |

---

## Capability Categories

### Items & Equipment

#### Basic Items

Custom items with unique behavior, textures, and tooltips.

**What's involved:** Create an `Item` subclass (or use vanilla `Item` with custom `Settings`), register it in a registry class, provide a texture in `assets/<modid>/textures/item/`, and add a model JSON in `assets/<modid>/models/item/`. Override methods like `use()`, `useOnBlock()`, or `useOnEntity()` for behavior.

**Complexity:** Simple

**Catzilla status:** Done — spawn egg item registered via `ModItems`

---

#### Tools (Pickaxe, Axe, Shovel, Hoe, Sword)

Custom tool items with custom mining speeds, durability, and attack damage.

**What's involved:** Extend the appropriate tool class (`SwordItem`, `PickaxeItem`, etc.) or use `ToolItem` directly. Define a `ToolMaterial` that specifies durability, mining speed, attack damage bonus, enchantability, and repair ingredient. Register the item and provide texture/model JSON. Tool materials can also be entirely custom (e.g., a ruby pickaxe faster than diamond but less durable).

**Complexity:** Simple

**Catzilla status:** Not done

---

#### Armor Sets

Wearable equipment in head, chest, legs, and feet slots with custom protection values and textures.

**What's involved:** Define an `ArmorMaterial` (via registry) specifying protection values per slot, durability, enchantability, equip sound, toughness, and knockback resistance. Create `ArmorItem` instances for each slot. Provide two texture layers (`layer_1.png` and `layer_2.png` in `assets/minecraft/textures/models/armor/`) that render on the player. Optionally override `ArmorItem` for special behavior (e.g., set bonuses via checking equipped slots in `inventoryTick()`).

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Food & Crops

Custom food items with hunger/saturation values, status effects, and optionally custom crop blocks.

**What's involved:** For food items, use `Item.Settings.food(FoodComponent)` to define hunger, saturation, eating speed, and applied status effects. For crops, create a `CropBlock` subclass, a seed item, and a blockstate JSON with age-based models. Register a `PlacedFeature` if the crop should generate naturally. Crops require both block and item registration.

**Complexity:** Simple (food item only) / Moderate (with crop block and growth stages)

**Catzilla status:** Not done

---

#### Enchantments

Custom enchantments that modify item behavior, combat, or mining.

**What's involved:** In 1.21.1, enchantments are data-driven — defined via JSON files in `data/<modid>/enchantment/`. The JSON specifies applicable items (via tags), max level, weight, slot, exclusive set, and effects. Enchantment effects reference built-in effect types (damage, protection, etc.) or custom ones registered via the Fabric API. Custom effect logic requires implementing the effect handler. Enchantments appear in enchanting tables and anvils automatically based on their configuration.

**Complexity:** Moderate (using built-in effects) / Complex (custom effect types)

**Catzilla status:** Not done

---

#### Potions & Brewing

Custom potion types and brewing recipes.

**What's involved:** Register a custom `StatusEffect` (see [Status Effects](#status-effects)), then register a `Potion` with that effect using `Registry.register()`. Add brewing recipes using `BrewingRecipeRegistry.registerPotionRecipe()` in the mod initializer, specifying the input potion, ingredient item, and output potion. The potion automatically gets drinkable, splash, lingering, and tipped arrow variants.

**Complexity:** Moderate

**Catzilla status:** Not done

---

### Blocks & Structures

#### Basic Blocks

Simple solid blocks with custom textures, hardness, and mining behavior.

**What's involved:** Create a `Block` with appropriate `Settings` (hardness, resistance, required tool, sounds, luminance, etc.) and register it. Provide a blockstate JSON (`data/<modid>/blockstates/`), block model JSON (`assets/<modid>/models/block/`), item model JSON, and texture. Add a loot table for drops. Register a `BlockItem` so players can place it. Add to appropriate mine-ability tags (e.g., `mineable/pickaxe`).

**Complexity:** Simple

**Catzilla status:** Not done

---

#### Directional & Shaped Blocks

Blocks with orientation (stairs, slabs, pillars, rotatable blocks like logs or furnaces).

**What's involved:** Extend `StairsBlock`, `SlabBlock`, `PillarBlock`, `HorizontalFacingBlock`, or `FacingBlock`. These parent classes handle blockstate properties (`FACING`, `AXIS`, etc.) and collision/outline shapes. Provide blockstate JSON with model variants for each orientation. For custom shapes, override `getOutlineShape()` and `getCollisionShape()` with `VoxelShape` definitions.

**Complexity:** Simple to Moderate

**Catzilla status:** Not done

---

#### Block Entities (Containers & Machines)

Blocks with persistent data and/or inventory — furnaces, chests, custom machines.

**What's involved:** Create a `BlockEntity` subclass with NBT serialization (`writeNbt()` / `readNbt()`), register a `BlockEntityType`, and associate it with a block that extends `BlockWithEntity`. For inventory, implement `Inventory` or use `SimpleInventory`. For processing (smelting, crafting), implement tick-based logic in a `static tick()` method registered via `BlockEntityTicker`. Requires a `ScreenHandler` and client `Screen` for the GUI (see [Custom Screens/GUIs](#custom-screensguis)). Also needs a `BlockEntityRenderer` if you want custom in-world rendering (items spinning on a pedestal, etc.).

**Complexity:** Complex

**Catzilla status:** Not done

---

#### Redstone Components

Blocks that interact with redstone — emitting, receiving, or conducting redstone signals.

**What's involved:** Override `emitsRedstonePower()`, `getWeakRedstonePower()`, and/or `getStrongRedstonePower()` in your `Block`. For blocks that respond to redstone input, check `world.isReceivingRedstonePower(pos)` in the block's tick method. For comparator output, override `hasComparatorOutput()` and `getComparatorOutput()`. More complex components (repeater-like timing, directional output) require blockstate properties and scheduled ticks via `world.scheduleBlockTick()`.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Multiblock Structures

Structures spanning multiple blocks that act as one unit (e.g., beds, doors, portals, custom machines).

**What's involved:** Use blockstate properties to track part positions (e.g., `BedPart.HEAD` / `BedPart.FOOT`). On placement, place all parts and store relative offsets. On break, remove all connected parts. Validate the structure on interaction (check if all blocks are present). For rendering as a single model, use a `BlockEntityRenderer` on the master block. This is one of the harder patterns in Minecraft modding — there's no built-in multiblock API.

**Complexity:** Very Complex

**Catzilla status:** Not done

---

#### World-Generated Structures

Structures that generate in the world like villages, temples, and dungeons.

**What's involved:** Define a structure using the Jigsaw system or custom `StructurePiece` implementations. Register a `StructureType`, create JSON configuration in `data/<modid>/worldgen/structure/`, and add to structure sets (`data/<modid>/worldgen/structure_set/`) for placement rules. Structure pieces define the actual blocks using NBT templates (structure blocks) or procedural generation. Add the structure to biome tags for placement. The Jigsaw system allows modular assembly from template pools.

**Complexity:** Very Complex

**Catzilla status:** Not done

---

### Entities & Mobs

#### Custom Mobs

New living entities with custom models, AI, and behavior.

**What's involved:** Extend `HostileEntity`, `PassiveEntity`, `AnimalEntity`, or another living entity class. Define attributes via `createAttributes()`. Register the entity type with dimensions and tracking config. Create a model (`SinglePartEntityModel`), renderer, and texture on the client side. Add spawn rules, loot table, localization, and optionally a spawn egg. Requires both server and client registration.

**Complexity:** Complex

**Catzilla status:** Done — `CatzillaEntity` with full model, renderer, AI, sounds, and spawn configuration

---

#### AI / Behavior Goals

Custom mob behaviors using the goal system.

**What's involved:** Extend `Goal` and implement `canStart()`, `shouldContinue()`, `start()`, `tick()`, and `stop()`. Set control flags (`MOVE`, `LOOK`, `JUMP`, `TARGET`) to prevent conflicting goals. Add goals to the mob's `goalSelector` (behaviors) or `targetSelector` (target picking) with priority numbers. Lower priority numbers take precedence. Vanilla provides many reusable goals: `MeleeAttackGoal`, `FollowOwnerGoal`, `TemptGoal`, `BreedGoal`, `FleeEntityGoal`, `SitGoal`, etc.

**Complexity:** Moderate (using vanilla goals) / Complex (custom goals)

**Catzilla status:** Done — custom `CatzillaLaserAttackGoal` plus several vanilla goals

---

#### Tameable & Breedable Mobs

Mobs that can be tamed by players and/or bred with food items.

**What's involved:** Extend `TameableEntity` (for tameable) or `AnimalEntity` (for breedable). For taming, override `interactMob()` to handle the taming item, use `setOwner()`, and add `SitGoal` / `FollowOwnerGoal`. For breeding, override `isBreedingItem()` and `createChild()`. Tameable entities persist their owner UUID, follow their owner, and can be commanded to sit. Breedable entities produce baby variants with growth timers.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Spawning Rules

Control where, when, and how often mobs spawn in the world.

**What's involved:** Use `SpawnRestriction.register()` to set location type (on ground, in water, in lava), heightmap type, and a spawn predicate function. Add to biome spawn lists via `BiomeModifications.addSpawn()` with spawn group, weight, and min/max group size. Custom predicates can check light level, biome, time of day, dimension, or any world state. Spawn caps are per spawn group (monster, creature, etc.).

**Complexity:** Simple

**Catzilla status:** Done — Overworld, night-only, on-ground, weight 5, solo spawns

---

#### Projectiles

Throwable or launched entities (arrows, fireballs, tridents, custom projectiles).

**What's involved:** Extend `ProjectileEntity`, `PersistentProjectileEntity` (arrow-like), or `ExplosiveProjectileEntity` (fireball-like). Override `onEntityHit()` and `onBlockHit()` for impact behavior. Set velocity, gravity, drag. For rendering, register a renderer that draws the projectile model or sprite. Fire from an item's `use()` method or from a mob's AI goal. Handle collision via the built-in ray-tracing system.

**Complexity:** Moderate

**Catzilla status:** Not done (laser is ray-traced, not a projectile entity)

---

#### Boss Mobs (Health Bars)

Mobs with a client-visible boss health bar (like the Ender Dragon or Wither).

**What's involved:** Create a `ServerBossBar` in your entity class. Call `bossBar.addPlayer()` when players enter range and `bossBar.removePlayer()` when they leave (typically in `onStartedTrackingBy()` / `onStoppedTrackingBy()`). Update `bossBar.setPercent()` in the entity's tick based on current health. The boss bar renders automatically on clients. Customize name, color (`BossBar.Color`), and style (`BossBar.Style`).

**Complexity:** Simple (on top of existing mob implementation)

**Catzilla status:** Not done

---

#### Villager Trades & Professions

Custom villager professions and trade offers.

**What's involved:** Register a `VillagerProfession` with a point-of-interest type (the job site block). Register `TradeOffers.Factory` instances for each profession level (novice through master) using `TradeOfferHelper.registerVillagerOffers()`. Each factory defines input items and output items with price multipliers, max uses, and XP rewards. Custom job site blocks need their own `PointOfInterestType` registration.

**Complexity:** Moderate

**Catzilla status:** Not done

---

### World Generation & Dimensions

#### Custom Biomes

New biomes with custom terrain, vegetation, mob spawns, sky color, and ambient effects.

**What's involved:** Define biome JSON in `data/<modid>/worldgen/biome/` specifying temperature, precipitation, sky/water/fog/grass colors, spawn settings, and feature lists. Add to biome source via `OverworldBiomes` or a custom `BiomeSource`. Adding biomes to vanilla generation requires using Fabric's `TheEndBiomes` API or third-party APIs like TerraBlender for overworld placement. Biome-specific features, carvers, and spawns are referenced by ID.

**Complexity:** Complex

**Catzilla status:** Not done

---

#### Ore Generation & Custom Features

Custom ores, geodes, trees, flowers, and other world generation features.

**What's involved:** Register a `Feature` (or use built-in ones like `Feature.ORE`), then create a `ConfiguredFeature` JSON with the feature configuration, and a `PlacedFeature` JSON with placement modifiers (height range, rarity, biome filter). Add to biome generation via `BiomeModifications.addFeature()`. For ores specifically, define an `OreFeatureConfig` with target block states and vein size. For trees, define a `TreeFeatureConfig` with trunk/foliage providers and decorators.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Terrain Features & Carvers

Custom terrain shapes, cave systems, and surface rules.

**What's involved:** Create a `Carver` subclass for cave generation (define carve shape, probability, height range). Register as a `ConfiguredCarver` and reference from biome JSON. For surface rules (what blocks appear at the surface), define `MaterialRules` that map biome/height conditions to block states. Custom terrain shapes require modifying the noise router via data-driven JSON in `data/<modid>/worldgen/noise_settings/`. This is highly technical and version-sensitive.

**Complexity:** Very Complex

**Catzilla status:** Not done

---

#### Custom Dimensions

Entirely new dimensions with custom world generation, sky rendering, and rules.

**What's involved:** Define a dimension type JSON (`data/<modid>/dimension_type/`) with properties like ambient light, bed behavior, ceiling, coordinate scale, and logical height. Define the dimension JSON (`data/<modid>/dimension/`) referencing a chunk generator and biome source. Implement a custom `ChunkGenerator` for procedural generation or use the noise generator with custom settings. Create a portal mechanic to enter the dimension (see [Blocks](#basic-blocks) — portal blocks require custom teleportation logic). Custom sky rendering requires client-side `DimensionRenderingRegistry`.

**Complexity:** Very Complex

**Catzilla status:** Not done

---

#### Custom Fluids

New fluid types (like water and lava) with custom behavior, textures, and flow mechanics.

**What's involved:** Extend `FlowableFluid`, implementing `isInfinite()`, `getLevelDecreasePerBlock()`, `getTickRate()`, `getFlowSpeed()`, and `matchesType()`. Create still and flowing block states and register them as `FluidBlock`. Register fluid textures as sprites. Provide bucket item. Handle fluid rendering via `FluidRenderHandlerRegistry`. Fluids need both block registration and fluid registry entries, plus tags for behavior (e.g., drowning, swimming).

**Complexity:** Very Complex

**Catzilla status:** Not done

---

### Rendering & Visuals

#### Entity Models & Animation

Custom 3D models for entities with animated parts.

**What's involved:** Extend `SinglePartEntityModel<T>` (for 1.21.1). Build the model tree using `ModelPartBuilder` with cuboids, UV mappings, and pivots in `getTexturedModelData()`. Animate in `setAngles()` using entity state (limb angle, head rotation, custom flags). Register the model layer in client init. Provide a 2D texture PNG that maps to the UV coordinates. More complex animations can use interpolation between keyframes or custom animation systems.

**Complexity:** Complex

**Catzilla status:** Done — `CatzillaEntityModel` with head tracking, leg walk cycle, tail swish

---

#### Block & Item Models

Custom 3D models for blocks and items beyond the default cube.

**What's involved:** Define model JSON files in `assets/<modid>/models/block/` and `assets/<modid>/models/item/`. Block models can use parent templates (`block/cube_all`, `block/cross`, `block/orientable`) or define custom elements with position, rotation, UV, and face culling. Item models can reference block models or use `item/generated` for flat sprites. Complex block shapes (non-full-cube) require matching `VoxelShape` definitions for collision. Blockstate JSON maps block properties to model variants or multipart definitions.

**Complexity:** Simple (standard shapes) / Moderate (custom geometry)

**Catzilla status:** Not done (entity models only)

---

#### Particle Effects

Custom particle types with unique textures and behavior.

**What's involved:** Register a `ParticleType` (simple or with custom data via `ParticleEffect`). On the client, register a `ParticleFactory` that creates `Particle` instances with custom motion, color, size, and lifetime. Provide particle texture(s) in `assets/<modid>/textures/particle/` and reference them in `assets/<modid>/particles/<name>.json`. Spawn particles via `world.addParticle()` (client) or `ServerWorld.spawnParticles()` (server, sends to all nearby clients). Custom `Particle` subclasses can override `tick()` for complex behavior.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Shaders & Post-Processing

Custom rendering shaders for special visual effects.

**What's involved:** Fabric provides `CoreShaderRegistrationCallback` for registering core shaders (used during world rendering) and access to the post-processing pipeline. Core shaders are written in GLSL and define vertex/fragment programs. Provide shader JSON in `assets/<modid>/shaders/core/` and GLSL files in `assets/<modid>/shaders/core/`. Post-processing effects are applied as full-screen passes after the world renders. This requires deep knowledge of OpenGL, GLSL, and Minecraft's rendering pipeline. Very version-sensitive — rendering internals change significantly between versions.

**Complexity:** Very Complex

**Catzilla status:** Not done

---

#### HUD Overlays

Custom UI elements rendered on the in-game HUD (health bars, minimaps, status indicators).

**What's involved:** Register a HUD render callback via `HudRenderCallback.EVENT.register()`. In the callback, use `DrawContext` to draw textures, text, shapes, or custom elements at screen coordinates. Handle scaling for different GUI scales. For elements tied to game state (custom health bar, mana bar), read from the player's data. HUD renders every frame, so keep the rendering code lightweight. Consider `InGameHud` injection via mixin for more control over render order.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Emissive & Special Textures

Textures that glow in the dark or have special rendering properties (transparency, animated textures).

**What's involved:** For animated textures, provide a `.mcmeta` file alongside the texture PNG defining frame order, duration, and interpolation. For emissive rendering, use the `getLight()` override in entity renderers to return `LightmapTextureManager.MAX_LIGHT_COORDINATE`, or use emissive overlay textures via `FeatureRenderer`. Block luminance is set in `Block.Settings.luminance()`. True per-pixel emissive mapping on entities requires custom render layers or shaders. Translucent/cutout rendering uses `RenderLayer.getEntityTranslucent()` or `getEntityCutout()`.

**Complexity:** Simple (basic glow) / Complex (per-pixel emissive mapping)

**Catzilla status:** Partially done — beam renderer uses full-bright lighting and translucent render layer

---

### User Interface

#### Custom Screens / GUIs

In-game interfaces for interacting with blocks, items, or custom systems.

**What's involved:** Create a `Screen` subclass (client-side) that renders the interface using `DrawContext`. For screens tied to block entities or items with inventory, also create a `ScreenHandler` subclass (common code) that manages slot layout and validation. Register the screen handler type and associate it with the screen via `HandledScreens.register()`. The screen handler syncs inventory contents between server and client. For non-inventory screens (config, info displays), a plain `Screen` without a handler suffices.

**Complexity:** Moderate (simple screen) / Complex (with inventory sync)

**Catzilla status:** Not done

---

#### Screen Handlers (Inventory Sync)

Server-client inventory synchronization for container GUIs.

**What's involved:** Extend `ScreenHandler` and define `Slot` instances for the container's inventory and the player's inventory. Override `canUse()` for access control, `quickMove()` for shift-click behavior. Register a `ScreenHandlerType` on both sides. Open from the server via `player.openHandledScreen()` with a `NamedScreenHandlerFactory`. Properties (like furnace progress bars) sync via `PropertyDelegate`. The screen handler validates all client actions server-side to prevent cheating.

**Complexity:** Complex

**Catzilla status:** Not done

---

#### Keybindings

Custom keyboard/mouse bindings that trigger mod actions.

**What's involved:** Register a `KeyBinding` via `KeyBindingHelper.registerKeyBinding()` in client init. In a client tick callback (`ClientTickEvents.END_CLIENT_TICK`), check `keyBinding.wasPressed()` and perform the action (open a screen, send a packet to the server, toggle a mode). Keybindings automatically appear in Minecraft's controls menu and support rebinding. Multiple keybindings can share a category. For server-side effects, send a custom packet when the key is pressed (see [Custom Packets](#custom-packets)).

**Complexity:** Simple

**Catzilla status:** Not done

---

### Gameplay Mechanics

#### Events & Callbacks

Reacting to game events using Fabric API's event system.

**What's involved:** Register listeners on Fabric API events like `ServerEntityEvents.ENTITY_LOAD`, `AttackEntityCallback`, `UseBlockCallback`, `ServerPlayerEvents.COPY_FROM`, `ServerLifecycleEvents`, `ServerTickEvents`, etc. Callbacks receive context (world, player, entity, position) and can modify behavior or cancel the event (by returning `ActionResult.FAIL`). Many callbacks have client and server variants. This is the primary way to hook into vanilla behavior without mixins.

**Complexity:** Simple

**Catzilla status:** Not done (we use the event system for biome modification and attribute registration, but not custom callbacks)

---

#### Custom Commands

Server-side commands registered with the command dispatcher.

**What's involved:** Register commands via `CommandRegistrationCallback.EVENT.register()`. Use Brigadier's `CommandManager.literal()` and `.argument()` to build the command tree. Argument types include built-in ones (entity selector, block position, item stack, etc.) and custom parsers. Set permission levels via `.requires(src -> src.hasPermissionLevel(2))`. Commands execute server-side with full access to the world, players, and entities. Commands appear in tab completion and `/help`.

**Complexity:** Simple

**Catzilla status:** Not done

---

#### Advancements / Achievements

Custom advancement trees that track player progress with criteria and rewards.

**What's involved:** Define advancement JSON files in `data/<modid>/advancement/`. Each advancement specifies a parent (for tree structure), display (icon, title, description, frame type), criteria (triggers like `minecraft:player_killed_entity`, `minecraft:inventory_changed`), and rewards (experience, items, recipes, loot tables, functions). Custom criteria require implementing a `Criterion` and `CriterionConditions`. Trigger custom criteria from server code via `Criteria.trigger()`. Advancements appear in the advancement screen automatically.

**Complexity:** Simple (using built-in criteria) / Complex (custom criteria)

**Catzilla status:** Not done

---

#### Game Rule Modifications

Adding custom game rules or modifying vanilla game rule behavior.

**What's involved:** Register custom game rules via `GameRuleRegistry.register()` with a category, rule type (boolean or integer), and default value. Access via `world.getGameRules().get(MY_RULE)`. Custom rules appear in the `/gamerule` command and world creation screen. For modifying vanilla game rule behavior, use callbacks or mixins that check rule values. Fabric API provides `GameRuleFactory` for creating rules with change callbacks.

**Complexity:** Simple

**Catzilla status:** Not done

---

#### Status Effects

Custom status effects applied to entities (like poison, speed, strength).

**What's involved:** Extend `StatusEffect`, specifying the effect category (`BENEFICIAL`, `HARMFUL`, `NEUTRAL`) and color (for particles). Override `applyUpdateEffect()` for periodic effects (runs every N ticks, controlled by `canApplyUpdateEffect()`) or `onApplied()` / `onRemoved()` for attribute-modifying effects. Register via `Registry.register()`. Provide an icon texture at `assets/<modid>/textures/mob_effect/`. Effects can be applied programmatically, via potions, beacons, or custom mechanics.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### Damage Types

Custom damage types with unique death messages, bypasses, and scaling.

**What's involved:** Define damage type JSON in `data/<modid>/damage_type/` specifying exhaustion, message ID, and scaling behavior. Add to damage type tags for bypass behavior (`bypasses_armor`, `bypasses_shield`, `is_fire`, `is_projectile`, etc.). Create death message translations in the lang file (`death.attack.<name>`, `death.attack.<name>.player`). Apply via `entity.damage(new DamageSource(world.getDamageSources().registry, damageTypeKey), amount)`. Used for things like magic damage, environmental effects, or custom weapon types.

**Complexity:** Simple

**Catzilla status:** Not done (uses vanilla `mobAttack` damage type)

---

### Sounds & Audio

#### Sound Events

Custom sounds triggered by game events.

**What's involved:** Register `SoundEvent` instances via `Registry.register()`. Define sound entries in `assets/<modid>/sounds.json` mapping event IDs to OGG files with volume, pitch, weight, and stream settings. Place OGG files in `assets/<modid>/sounds/`. Play via `world.playSound()` (server, broadcasts to nearby clients) or `entity.playSound()` (for entity sounds). Subtitle translations go in the lang file.

**Complexity:** Simple

**Catzilla status:** Done — 4 sound events (ambient, hurt, death, laser) with generated OGG files

---

#### Ambient & Positional Sounds

Background sounds tied to biomes, dimensions, or locations.

**What's involved:** Biome ambient sounds are specified in biome JSON (`ambient_sound` field for looping, `mood_sound` for periodic cave sounds, `additions_sound` for random ambient). Custom ambient sound sources can be implemented via a `SoundInstance` subclass played through `MinecraftClient.getSoundManager().play()`. Positional sounds use `world.playSound()` with coordinates. For continuously tracking sounds (following an entity), use `MovingSoundInstance`.

**Complexity:** Moderate

**Catzilla status:** Not done (we have ambient sound event but use vanilla entity sound system)

---

#### Custom Music

Background music for biomes, dimensions, or game states.

**What's involved:** Biome music is specified in biome JSON with the `music` field (sound event, min/max delay, replace current). For custom music discs, create an item extending `Item` with `JukeboxPlayable` component. Dimension-specific music is configured in the dimension type JSON. Overriding global music playback requires mixins into `MusicTracker`. OGG files for music should use `"stream": true` in `sounds.json` to avoid loading the entire file into memory.

**Complexity:** Simple (biome/disc music) / Complex (custom music system)

**Catzilla status:** Not done

---

### Data & Persistence

#### NBT Data (Entity & Block Entity)

Saving custom data to entities, block entities, or item stacks.

**What's involved:** Override `writeNbt()` and `readNbt()` on entities or block entities to persist custom fields. Use `NbtCompound` methods (`putInt()`, `putString()`, `putBoolean()`, `getList()`, etc.) to serialize state. For item stacks, use `stack.getOrCreateNbt()` (or component system in newer versions). NBT data persists across save/load cycles and chunk unloading. Data tracker fields (see [Networking](#data-trackers)) are separate — they handle client sync, not persistence.

**Complexity:** Simple

**Catzilla status:** Partially done — data tracker fields are initialized but we don't persist custom NBT beyond vanilla entity data

---

#### Configuration Files

Mod configuration loaded at startup (server settings, client preferences).

**What's involved:** Use a config library like Cloth Config (with Mod Menu integration) or roll a simple JSON/TOML config loader. Config files typically go in `config/<modid>.json`. Cloth Config provides a GUI builder for in-game settings screens. For simple configs, load a JSON file in the mod initializer using `Gson` and `FabricLoader.getInstance().getConfigDir()`. Server-side configs should sync relevant values to clients via custom packets if needed.

**Complexity:** Simple (manual JSON) / Moderate (with GUI via Cloth Config)

**Catzilla status:** Not done

---

#### Data Generation

Programmatic generation of JSON files (recipes, loot tables, tags, models, advancements).

**What's involved:** Implement data generation providers (`FabricBlockLootTableProvider`, `FabricRecipeProvider`, `FabricTagProvider`, `FabricModelProvider`, etc.) and register them via a `DataGeneratorEntrypoint`. Run the data generator with `./gradlew runDatagen` to output JSON files to `src/main/generated/`. This replaces hand-writing JSON for recipes, loot tables, block/item tags, model files, and advancements. Generated files are deterministic and version-controlled.

**Complexity:** Moderate

**Catzilla status:** Not done (loot table is hand-written JSON)

---

#### Datapacks

Custom datapacks bundled with the mod or loaded externally.

**What's involved:** Place datapack JSON files under `data/<modid>/` in the mod's resources — they're loaded automatically like a built-in datapack. This includes recipes, loot tables, advancements, tags, world generation, and structure data. For external datapack support, use `ResourceManagerHelper` to register reload listeners. Datapacks override or extend vanilla content using the same JSON format as standalone datapacks. Tags can add to vanilla tags (e.g., adding custom ore to `#minecraft:iron_ores`).

**Complexity:** Simple (bundled data) / Moderate (custom reload listeners)

**Catzilla status:** Done — loot table JSON functions as datapack content

---

#### Recipes

Custom crafting, smelting, and other recipe types.

**What's involved:** Define recipe JSON files in `data/<modid>/recipe/`. Supported types include shaped crafting, shapeless crafting, smelting, blasting, smoking, campfire cooking, stonecutting, and smithing. Each recipe specifies ingredients (items or tags), the result item/count, and optional group/category. Custom recipe types require implementing `Recipe`, `RecipeType`, and `RecipeSerializer`. Recipes appear automatically in the recipe book. Can also be generated via data generation.

**Complexity:** Simple (standard recipes) / Complex (custom recipe types)

**Catzilla status:** Not done

---

### Networking & Multiplayer

#### Custom Packets

Sending custom data between client and server.

**What's involved:** Define packet payload classes implementing `CustomPayload` with a `CustomPayload.Id`. Register packet types and handlers on both sides using Fabric Networking API v2: `PayloadTypeRegistry.playS2C().register()` (server-to-client) and `PayloadTypeRegistry.playC2S().register()` (client-to-server). Send packets via `ServerPlayNetworking.send()` or `ClientPlayNetworking.send()`. Register receivers via `ServerPlayNetworking.registerGlobalReceiver()` or `ClientPlayNetworking.registerGlobalReceiver()`. Always validate client-sent data on the server.

**Complexity:** Moderate

**Catzilla status:** Not done (we use data trackers for sync, not custom packets)

---

#### Data Trackers

Syncing entity state from server to client efficiently.

**What's involved:** Define `TrackedData<T>` fields using `DataTracker.registerData()` with a `TrackedDataHandler` (Integer, Boolean, Float, String, Optional, NbtCompound, etc.). Initialize in `initDataTracker()`. Set values with `dataTracker.set()` (server-side) — changes are automatically sent to clients tracking the entity. Read on client with `dataTracker.get()`. This is the standard way to sync entity state that the client renderer needs. Changes only send when the value actually changes (delta sync).

**Complexity:** Simple

**Catzilla status:** Done — `BEAM_TARGET_ID` (Integer) and `IS_FIRING_LASER` (Boolean) for laser beam rendering

---

#### Client-Server Architecture

Understanding the split between client and server code in Fabric.

**What's involved:** Fabric Loom supports split source sets: `src/main/` for common/server code and `src/client/` for client-only code. The client source set can reference main code but not vice versa. Entry points are declared separately in `fabric.mod.json` (`main` vs `client`). Client code includes renderers, models, screens, particle factories, and keybindings. Server code includes entity logic, world generation, commands, and game mechanics. `Environment` annotations (`@Environment(EnvType.CLIENT)`) mark client-only code in shared files, but the split source set approach is preferred.

**Complexity:** Moderate (understanding) / Simple (once set up)

**Catzilla status:** Done — full split source set with `src/main/` and `src/client/`

---

### Mixins

#### What Are Mixins?

A bytecode manipulation framework for modifying vanilla Minecraft classes at runtime.

**What's involved:** Mixins let you inject code into, redirect, or replace methods in vanilla or other mod classes without overwriting them. Declare mixin classes in a mixin config JSON (`<modid>.mixins.json`). Mixin classes use `@Mixin(TargetClass.class)` and various injection annotations. Mixins are the most powerful but also the most fragile modding tool — they break more easily across Minecraft versions and can conflict with other mods. Always prefer Fabric API events/callbacks when available.

**Complexity:** Varies by annotation type (see below)

**Catzilla status:** Mixin infrastructure configured (two mixin configs) but no mixins implemented yet

---

#### @Inject

Inject custom code at specific points in a vanilla method.

**What's involved:** `@Inject(method = "targetMethod", at = @At("HEAD"))` injects your code at the method's start. Use `@At("RETURN")` for end, `@At("TAIL")` for before the last return, or `@At(value = "INVOKE", target = "...")` to inject before/after specific method calls. The callback receives a `CallbackInfo` (void methods) or `CallbackInfoReturnable<T>` (return methods). Call `ci.cancel()` to prevent the original method from continuing (for `@At("HEAD")`). This is the most common and safest mixin type.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### @Redirect

Replace a specific method call within a vanilla method.

**What's involved:** `@Redirect(method = "outerMethod", at = @At(value = "INVOKE", target = "innerMethod"))` replaces the call to `innerMethod` within `outerMethod` with your implementation. You receive the same arguments as the original call and must return a compatible type. Only one mod can redirect the same call site — multiple redirects on the same target cause a hard crash. Use sparingly; prefer `@Inject` when possible.

**Complexity:** Complex

**Catzilla status:** Not done

---

#### @Overwrite

Completely replace a vanilla method implementation.

**What's involved:** Annotate a method with `@Overwrite` and give it the exact same signature as the target method. Your implementation entirely replaces the original. This is the nuclear option — it prevents any other mod from modifying the same method and completely discards the original logic. Almost never the right choice. Use `@Inject` with `CallbackInfo.cancel()` instead. Only justified when the entire method needs fundamentally different logic and no injection point suffices.

**Complexity:** Simple (to write) / Very Complex (compatibility implications)

**Catzilla status:** Not done

---

#### @ModifyVariable

Modify a local variable's value within a vanilla method.

**What's involved:** `@ModifyVariable(method = "target", at = @At(...), ordinal = 0)` captures and replaces a local variable's value at a specific point in the method. The annotated method receives the variable's current value and returns the modified value. Use `ordinal` to select among multiple locals of the same type. Useful for tweaking calculations (e.g., modifying damage values, adjusting positions) without replacing entire methods.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### @ModifyArg / @ModifyArgs

Modify arguments passed to a method call within a vanilla method.

**What's involved:** `@ModifyArg(method = "outer", at = @At(value = "INVOKE", target = "inner"), index = 0)` modifies a specific argument to `inner()` before it's called within `outer()`. `@ModifyArgs` allows modifying multiple arguments at once via an `Args` object. These are lightweight alternatives to `@Redirect` when you only need to change arguments, not the entire call. Less conflict-prone than `@Redirect`.

**Complexity:** Moderate

**Catzilla status:** Not done

---

#### @Accessor / @Invoker

Access private fields or invoke private methods on vanilla classes.

**What's involved:** Create a mixin interface with `@Mixin(TargetClass.class)`. Use `@Accessor("fieldName")` for getter/setter methods on private fields. Use `@Invoker("methodName")` for calling private methods. These are duck-typing interfaces — cast the target instance to your interface to access the members. No bytecode injection occurs; these generate accessor methods at load time. Safe and low-conflict. Useful for reading/writing internal state that has no public API.

**Complexity:** Simple

**Catzilla status:** Not done

---

#### When to Use Mixins vs. Events

Guidelines for choosing the right approach.

**What's involved:** Always check Fabric API events first — they're stable, mod-compatible, and well-documented. Common events: `AttackEntityCallback`, `UseBlockCallback`, `UseItemCallback`, `ServerTickEvents`, `ServerLifecycleEvents`, `ServerEntityEvents`, `LootTableEvents`, `ServerPlayerEvents`, `BiomeModificationContext`. Use mixins only when no event exists for your use case. If you need a mixin, prefer `@Inject` > `@ModifyVariable`/`@ModifyArg` > `@Redirect` > `@Overwrite`, in order of decreasing compatibility. Document all mixins thoroughly for future maintenance.

**Complexity:** N/A (design decision)

**Catzilla status:** N/A — we use Fabric API events where possible (attribute registration, biome modification, spawn restrictions)

---

## Complexity Guide

Quick-reference table for planning. Complexity accounts for code, assets, testing, and cross-cutting concerns.

| Capability | Complexity | Notes |
|-----------|-----------|-------|
| **Items & Equipment** | | |
| Basic items | Simple | Item class + texture + model JSON |
| Tools | Simple | ToolMaterial + tool class |
| Armor sets | Moderate | ArmorMaterial + 4 items + 2 texture layers |
| Food & crops | Simple–Moderate | FoodComponent; crops add block + growth stages |
| Enchantments (built-in effects) | Moderate | Data-driven JSON, straightforward |
| Enchantments (custom effects) | Complex | Custom effect handler implementation |
| Potions & brewing | Moderate | StatusEffect + Potion + brewing recipe |
| **Blocks & Structures** | | |
| Basic blocks | Simple | Block + blockstate + model + loot table |
| Directional/shaped blocks | Simple–Moderate | Parent class handles states; custom VoxelShapes if non-cube |
| Block entities (containers) | Complex | Block entity + screen handler + screen + NBT |
| Redstone components | Moderate | Redstone signal methods + scheduled ticks |
| Multiblock structures | Very Complex | No built-in API; manual multi-block coordination |
| World-generated structures | Very Complex | Jigsaw system or custom pieces + placement |
| **Entities & Mobs** | | |
| Custom mobs | Complex | Entity + model + renderer + AI + sounds + spawn rules |
| AI goals (vanilla) | Moderate | Configure and add existing goals |
| AI goals (custom) | Complex | Full goal lifecycle implementation |
| Tameable/breedable mobs | Moderate | Extends TameableEntity/AnimalEntity + interaction |
| Spawning rules | Simple | SpawnRestriction + BiomeModifications |
| Projectiles | Moderate | ProjectileEntity + renderer + firing logic |
| Boss mobs (health bar) | Simple | ServerBossBar on existing mob |
| Villager trades | Moderate | Profession + POI + trade factories |
| **World Generation** | | |
| Custom biomes | Complex | Biome JSON + placement in world gen |
| Ore generation | Moderate | Feature + configured feature + placed feature |
| Terrain features/carvers | Very Complex | Custom carvers or noise settings |
| Custom dimensions | Very Complex | Dimension type + chunk generator + portal |
| Custom fluids | Very Complex | FlowableFluid + blocks + rendering + bucket |
| **Rendering & Visuals** | | |
| Entity models/animation | Complex | Model tree + animations + texture UV |
| Block/item models | Simple–Moderate | JSON models; complex shapes need VoxelShapes |
| Particle effects | Moderate | ParticleType + factory + textures |
| Shaders | Very Complex | GLSL + deep rendering pipeline knowledge |
| HUD overlays | Moderate | HudRenderCallback + DrawContext |
| Emissive textures | Simple–Complex | Luminance setting (simple) to custom render layers |
| **User Interface** | | |
| Custom screens | Moderate | Screen subclass + DrawContext rendering |
| Screen handlers | Complex | ScreenHandler + slots + sync + validation |
| Keybindings | Simple | KeyBinding + tick callback |
| **Gameplay Mechanics** | | |
| Events/callbacks | Simple | Register listener on Fabric API events |
| Custom commands | Simple | Brigadier command tree + registration |
| Advancements (built-in criteria) | Simple | JSON advancement files |
| Advancements (custom criteria) | Complex | Custom Criterion implementation |
| Game rules | Simple | GameRuleRegistry + factory |
| Status effects | Moderate | StatusEffect subclass + texture |
| Damage types | Simple | JSON + tags + death messages |
| **Sounds & Audio** | | |
| Sound events | Simple | SoundEvent + sounds.json + OGG files |
| Ambient/positional sounds | Moderate | SoundInstance or biome JSON |
| Custom music | Simple–Complex | Biome/disc (simple) to custom systems |
| **Data & Persistence** | | |
| NBT data | Simple | writeNbt/readNbt overrides |
| Configuration files | Simple–Moderate | Manual JSON or Cloth Config GUI |
| Data generation | Moderate | Provider classes + runDatagen |
| Datapacks | Simple | JSON in data/ resources |
| Recipes | Simple–Complex | JSON (simple) or custom RecipeType |
| **Networking** | | |
| Custom packets | Moderate | Payload classes + registration + handlers |
| Data trackers | Simple | TrackedData fields + initDataTracker |
| Client/server split | Moderate | Split source sets + correct entry points |
| **Mixins** | | |
| @Inject | Moderate | Most common; safe and flexible |
| @Redirect | Complex | Single-owner; conflict-prone |
| @Overwrite | Very Complex (compat) | Nuclear option; avoid if possible |
| @ModifyVariable | Moderate | Tweak locals without replacing methods |
| @ModifyArg / @ModifyArgs | Moderate | Lighter than @Redirect |
| @Accessor / @Invoker | Simple | Read/call private members safely |

---

## Key Resources

- **Fabric Wiki** — https://fabricmc.net/wiki/ — Official guides and tutorials
- **Fabric API Source** — https://github.com/FabricMC/fabric — Event interfaces, API modules, and examples
- **Fabric Loom** — https://github.com/FabricMC/fabric-loom — Gradle plugin documentation
- **Yarn Mappings** — https://github.com/FabricMC/yarn — Minecraft source mappings (class/method/field names)
- **Mixin Javadoc** — https://jenkins.liteloader.com/view/Other/job/Mixin/javadoc/ — Official Mixin annotation reference
- **Minecraft Wiki (Technical)** — https://minecraft.wiki/ — Block/item/entity IDs, NBT formats, JSON schemas
- **Fabric Discord** — https://discord.gg/v6v4pMv — Community support and discussion
- **Mod Menu** — https://github.com/TerraformersMC/ModMenu — Config screen integration (pairs with Cloth Config)
- **Cloth Config** — https://github.com/shedaniel/cloth-config — Config GUI library for Fabric
