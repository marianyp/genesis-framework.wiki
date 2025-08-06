## Getting Started

### Include in your dev environment

Add the following to your build script (`build.gradle`):

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    modImplementation "com.github.marianyp:genesis-framework:${genesis_framework_version}"
}
```

![](https://jitpack.io/v/marianyp/genesis-framework.svg)

Additionally, set the `fabric-api.datagen.modid` field in the CLI arguments of your data generation gradle task.

For example, `-Dfabric-api.datagen.modid=yourmodid`

<img width="846" height="700" alt="image" src="https://github.com/user-attachments/assets/29642634-3aac-4bd6-8abe-983a23797f38" />

## Data Generation

**Before getting into data generation, it is recommended that you review the data structure for ages and instructions. For more information, please see the [Datapacks page](https://github.com/marianyp/genesis-framework/wiki/Datapacks).**

Genesis Framework provides two data providers, `AgeProvider` and `InstructionProvider`. Assuming you have data generation setup in your project (for more information, view the [Fabric Wiki](https://wiki.fabricmc.net/tutorial:datagen_setup)), you can use these providers to create ages and instructions in your mod. 

### Ages

To showcase how to use the AgeProvider, let's create an **Archer Age**. The **Archer Age** will be achievable by using a crossbow and will lock bow recipes.

```java
public class ExampleAgeProvider extends AgeProvider {
    public ExampleAgeProvider(
            FabricDataOutput output,
            CompletableFuture<RegistryWrapper.WrapperLookup> registryLookup
    ) {
        super(output, registryLookup);
    }

    @Override
    public void generateAges(RegistryWrapper.WrapperLookup registryLookup, Consumer<AgeEntry> consumer) {
        RegistryWrapper<Item> itemRegistry = registryLookup.getOrThrow(RegistryKeys.ITEM);

        Age.Builder.create()
                .display(
                        Items.BOW, // Icon used for the age advancement.
                        Text.of("Archer Age"), // Name of the age.
                        Text.of("Kill five mobs with a crossbow. Unlocks the bow.") // Description. Inform how you achieve it and what gets unlocked.
                )
                .criterion("killed_with_crossbow",
                        KilledByArrowCriterion.Conditions.createCrossbow(
                                itemRegistry, NumberRange.IntRange.atLeast(5) // Kill at least five mobs to meet criteria
                        )
                )
                .itemUnlocks(List.of(Ingredient.ofItem(Items.BOW))) // Make the bow craftable after completing this.
                .build(consumer, Identifier.of("examplemod:archer")); // The ID of the age.
    }

    @Override
    public String getName() {
        return "Example Ages";
    }
}
```

This will create the **Archer Age** when we run our data generator. Just be sure to include your provider in your mod's `DataGeneratorEntrypoint` class.

Let's create another age. This age will be a child of the **Archer Age**, meaning that the **Archer Age** needs to be completed before you can start unlocking it. This age will be called the **Swordsman Age** and will require killing 10 mobs with a bow or crossbow.

```java
Age.Builder.create()
                .parent(Identifier.of("examplemod:archer")) // Reference the Archer Age ID.
                .display(
                        Items.IRON_SWORD,
                        Text.of("Swordsman Age"),
                        Text.of("Kill 10 mobs with either a bow or crossbow. Unlocks swords.")
                )
                .criterion("killed_with_crossbow",
                        Criteria.KILLED_BY_ARROW
                                .create(
                                        new KilledByArrowCriterion.Conditions(
                                                Optional.empty(), // Conditions about the player, irrelevant here.
                                                List.of(), // Condition about the arrow victim, irrelevant here.
                                                NumberRange.IntRange.atLeast(10), // Kill at least 10 mobs to meet criteria
                                                Optional.of(
                                                        ItemPredicate.Builder.create().items(itemRegistry,
                                                                Items.CROSSBOW,
                                                                Items.BOW
                                                        ).build()
                                                )
                                        )
                                )
                )
                .itemUnlocks(List.of(Ingredient.ofTag(itemRegistry.getOrThrow(ItemTags.SWORDS)))) // Make all swords craftable after completing this.
                .build(consumer, Identifier.of("examplemod:swordsman"));
```

As stated, this **Swordsman Age** cannot be completed until the Archer Age is completed. This also means the player cannot earn progress for this age until the Archer Age is completed. So if the player were to get their hands on a bow before completing the Archer Age (e.g, from loot in a chest, mob drop, etc.), and they killed ten mobs with the bow, none of those kills will be attributed to the progress of the Swordsman Age.

If you do want to allow an age to be progressed before completing its parent, you can use the `.parentOptional()` method in the `Age` builder. This will enable you to keep the hierarchy of ages visually, but allows players to progress through the age whenever.

It is recommended that you look at other methods made available in `Age.Builder`. It is worth mentioning that some methods are created with the [Genesis](https://www.curseforge.com/minecraft/mc-mods/genesis-official) mod in mind, but can obviously still be used by other mods.

Additionally, it can be helpful to view Minecraft's `Criteria` class to see all of the vanilla criteria/criterion that are in the game. These can be used to build your Age progression system, similar to how we did above. Alternatively, you can create your own criteria/criterion in your mod and use them when building your ages.

For more examples on how to generate ages, you can view the [GenesisAgeProvider](https://github.com/marianyp/Genesis/blob/main/src/main/java/dev/mariany/genesis/datagen/GenesisAgeProvider.java) to see how the [Genesis mod](https://www.curseforge.com/minecraft/mc-mods/genesis-official) creates its ages.

### Instructions

To showcase how to use the InstructionProvider, let's create an instruction toast that tells the player to find a nearby Desert Pyramid and to loot it.

```java
public class ExampleInstructionProvider extends InstructionProvider {
    public ExampleInstructionProvider(
            FabricDataOutput output,
            CompletableFuture<RegistryWrapper.WrapperLookup> registryLookup
    ) {
        super(output, registryLookup);
    }

    @Override
    public void generateInstructions(
            RegistryWrapper.WrapperLookup registryLookup,
            Consumer<InstructionEntry> consumer
    ) {
        RegistryEntryLookup<Structure> structureRegistry = registryLookup.getOrThrow(RegistryKeys.STRUCTURE);

        InstructionEntry enterVillage = Instruction.Builder.create()
                .parent(InstructionEntry.VIEW_AGES_INSTRUCTION_ID) // Use Genesis Framework's initial instruction as the parent
                .display(
                        Items.EMERALD, // Icon used for the instruction toast.
                        Text.of("Enter a Desert Pyramid") // Title text used for the instruction toast.
                )
                .criterion("enter_pyramid", TickCriterion.Conditions.createLocation(
                                LocationPredicate.Builder.createStructure(
                                        structureRegistry.getOrThrow(StructureKeys.DESERT_PYRAMID)
                                )
                        )
                )
                .build(consumer, Identifier.of("examplemod:enter_desert_pyramid"));

        Instruction.Builder.create()
                .parent(enterVillage) // Use the instruction we just created as the parent
                .display(
                        Items.CHEST, // Icon used for the instruction toast.
                        Text.of("Loot the Desert Pyramid!"), // Title text used for the instruction toast.
                        Text.of("Be cautious of traps..") // Optional description/subtext used for the instruction toast.
                )
                .criterion("loot_pyramid", PlayerGeneratesContainerLootCriterion.Conditions.create(
                                LootTables.DESERT_PYRAMID_CHEST
                        )
                )
                .build(consumer, Identifier.of("examplemod:loot_pyramid"));
    }

    @Override
    public String getName() {
        return "Example Instructions";
    }
}
```

Something worth noting is that for the initial instruction, we make its parent `InstructionEntry.VIEW_AGES_INSTRUCTION_ID`. This is because the Genesis Framework has an instruction toast that shows and directs the player to open their ages screen. We want the instructions we're making to show after this toast.

Setting the first instruction's parent to `InstructionEntry.VIEW_AGES_INSTRUCTION_ID` is entirely optional, but if you don't do this, then there will be multiple instruction toasts on the screen at the same time. In some cases, this may be desirable. In most cases, though, it is not and can cause unwanted clutter on the player's screen.