# Minecraft Fabric Mod

A Minecraft 1.21.1 Fabric mod. This project was created from the `minecraft-mod-template` and built using Claude Code.

## Build Commands

JDK 21 is required. If installed via Homebrew (macOS), it may not be on the system PATH:

```bash
# Set JAVA_HOME if needed (macOS Homebrew)
export JAVA_HOME=/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home

./gradlew build        # Compile and produce JAR in build/libs/
./gradlew runClient    # Launch Minecraft with the mod loaded
```

## Project Layout

Uses **split client/common sources** via Fabric Loom:

- `src/main/` — Server/common code and all resources (textures, sounds, loot tables, fabric.mod.json)
- `src/client/` — Client-only code (renderers, models) and client mixin config

**Critical rule**: Client code must never be referenced from `src/main/` — it doesn't exist on dedicated servers.

Entry points are declared in `fabric.mod.json`:
- `ModInitializer` (main) — registered in `src/main/`
- `ClientModInitializer` (client) — registered in `src/client/`

## Conventions & Patterns

### Naming
- **Package**: `com.example.<mod_id>`
- **Mod ID / namespace**: Used in all `Identifier.of()` calls, must match the `id` in `fabric.mod.json`
- **Registry classes**: Create `ModEntities`, `ModItems`, `ModSounds`, `ModBlocks` as needed — each with a `register()` method that triggers static initialization

### Entity Registration
```java
// In ModEntities.java
public static final EntityType<MyEntity> MY_ENTITY = Registry.register(
    Registries.ENTITY_TYPE,
    Identifier.of(MOD_ID, "my_entity"),
    EntityType.Builder.create(MyEntity::new, SpawnGroup.MONSTER)
        .dimensions(1.0f, 2.0f)  // width x height hitbox
        .build()  // no-arg build() — the RegistryKey overload doesn't exist in this yarn version
);
```

### Entity Models
- Extend `SinglePartEntityModel<T>` (NOT `EntityModel` — constructor signature differs in 1.21.1)
- Build model tree using `ModelPartBuilder` with cuboids and UV mappings in `getTexturedModelData()`
- Animate in `setAngles()` using entity state

### Entity Attributes
```java
// In your entity class
public static DefaultAttributeContainer.Builder createMyEntityAttributes() {
    return HostileEntity.createHostileAttributes()
        .add(EntityAttributes.GENERIC_MAX_HEALTH, 40.0)
        .add(EntityAttributes.GENERIC_ATTACK_DAMAGE, 6.0)
        .add(EntityAttributes.GENERIC_MOVEMENT_SPEED, 0.3);
}

// In your ModInitializer
FabricDefaultAttributeRegistry.register(ModEntities.MY_ENTITY, MyEntity.createMyEntityAttributes());
```

### Spawn Rules
```java
// Spawn restriction
SpawnRestriction.register(
    ModEntities.MY_ENTITY,
    SpawnLocationTypes.ON_GROUND,
    Heightmap.Type.MOTION_BLOCKING_NO_LEAVES,
    MyEntity::canSpawn  // custom predicate or use HostileEntity::canSpawnInDark
);

// Natural spawning
BiomeModifications.addSpawn(
    BiomeSelectors.foundInOverworld(),
    SpawnGroup.MONSTER,
    ModEntities.MY_ENTITY,
    10,   // weight (higher = more common; zombie is 95)
    1,    // min group size
    1     // max group size
);
```

### Sound Registration
```java
// In ModSounds.java
public static final SoundEvent MY_SOUND = Registry.register(
    Registries.SOUND_EVENT,
    Identifier.of(MOD_ID, "my_sound"),
    SoundEvent.of(Identifier.of(MOD_ID, "my_sound"))
);
```

Sounds require:
1. OGG files in `assets/<mod_id>/sounds/`
2. `sounds.json` mapping event IDs to files
3. `SoundEvent` registration in a registry class

### Item Registration
```java
// In ModItems.java
public static final Item MY_ITEM = Registry.register(
    Registries.ITEM,
    Identifier.of(MOD_ID, "my_item"),
    new Item(new Item.Settings())
);

// Spawn egg
public static final Item MY_ENTITY_SPAWN_EGG = Registry.register(
    Registries.ITEM,
    Identifier.of(MOD_ID, "my_entity_spawn_egg"),
    new SpawnEggItem(ModEntities.MY_ENTITY, 0x333333, 0xFF0000, new Item.Settings())
);
```

### Client-Side Registration
```java
// In your ClientModInitializer
EntityRendererRegistry.register(ModEntities.MY_ENTITY, MyEntityRenderer::new);
EntityModelLayerRegistry.registerModelLayer(ModModelLayers.MY_ENTITY, MyEntityModel::getTexturedModelData);
```

### Data Tracker (Server-to-Client Sync)
```java
// Define tracked data
private static final TrackedData<Boolean> IS_ACTIVE = DataTracker.registerData(
    MyEntity.class, TrackedDataHandlerRegistry.BOOLEAN
);

// Initialize in initDataTracker()
@Override
protected void initDataTracker(DataTracker.Builder builder) {
    super.initDataTracker(builder);
    builder.add(IS_ACTIVE, false);
}

// Set on server, read on client
this.dataTracker.set(IS_ACTIVE, true);
boolean active = this.dataTracker.get(IS_ACTIVE);
```

## Key Technical Notes

- **Hitbox vs visual**: Entity dimensions in `EntityType.Builder` define the collision hitbox. The visual scale in the renderer (e.g., `matrixStack.scale(3f, 3f, 3f)`) is independent. Both must be adjusted together when resizing.

- **Mixin configs**: Two JSON files are required for split sources — `<mod_id>.mixins.json` (common) and `<mod_id>.client.mixins.json` (client). Both must exist even if empty.

- **Loot tables**: Place in `data/<mod_id>/loot_table/entities/<entity_name>.json`

- **Lang files**: Place in `assets/<mod_id>/lang/en_us.json` with entries like:
  - `"entity.<mod_id>.<entity_name>": "Display Name"`
  - `"item.<mod_id>.<item_name>": "Item Name"`

- **Textures**: Entity textures go in `assets/<mod_id>/textures/entity/`. Item textures go in `assets/<mod_id>/textures/item/`. Block textures go in `assets/<mod_id>/textures/block/`.

- **AI Goals**: Add to `goalSelector` (behaviors) or `targetSelector` (target picking) with priority numbers. Lower priority = higher precedence. Commonly used vanilla goals:
  - `SwimGoal` (priority 0)
  - `MeleeAttackGoal` (priority 2-3)
  - `WanderAroundFarGoal` (priority 5)
  - `LookAtEntityGoal` (priority 6)
  - `LookAroundGoal` (priority 7)
  - `FollowOwnerGoal` — for tameable mobs
  - `SitGoal` — for tameable mobs
  - `TemptGoal` — follow player holding specific item
  - `BreedGoal` — for breedable animals

- **Custom AI Goals**: Extend `Goal`, implement `canStart()`, `shouldContinue()`, `start()`, `tick()`, `stop()`. Set control flags (`MOVE`, `LOOK`, `JUMP`, `TARGET`). Key lesson from Catzilla: if your goal has a cooldown, decrement it in `canStart()` (not `tick()`) so it ticks down while the goal is inactive.

## Asset Generation

### Programmatic Textures
Generate pixel art PNGs programmatically using Java's `BufferedImage` and `ImageIO`, or describe what you want and create the PNG data directly. Entity textures must match the UV mapping defined in the entity model.

### Sound Generation via FFmpeg
Generate OGG sound files using FFmpeg synthesis:
```bash
# Example: growling ambient sound
ffmpeg -f lavfi -i "anoisesrc=d=2:c=brown:r=44100:a=0.3" \
  -af "lowpass=f=200,tremolo=f=5:d=0.7,afade=t=in:st=0:d=0.3,afade=t=out:st=1.5:d=0.5" \
  -t 2 -y sound.ogg

# Example: hiss/hurt sound
ffmpeg -f lavfi -i "anoisesrc=d=0.5:c=pink:r=44100:a=0.5" \
  -af "highpass=f=2000,afade=t=in:st=0:d=0.05,afade=t=out:st=0.2:d=0.3" \
  -t 0.5 -y hurt.ogg
```

## Capabilities Reference

See `docs/minecraft-fabric-modding-capabilities.md` for a comprehensive reference of everything a Fabric mod can do, with complexity ratings and implementation guidance.
