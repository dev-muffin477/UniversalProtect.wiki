# Building from Source

*Compile the Paper plugin with Maven and the Fabric mod with Gradle.*

## Paper edition

The plugin lives in the `paper/` folder of the repository.

### Requirements

- JDK 25 (required by Minecraft 26.3)
- Maven 3.8 or newer
- Internet access for the first build (the Paper API is downloaded from `repo.papermc.io`)

Arch Linux:

```bash
sudo pacman -S --needed jdk-openjdk maven
archlinux-java status
```

## Build

```bash
cd UniversalProtect/paper
mvn -DskipTests clean package
```

The result is `paper/target/UniversalProtect.jar`. Copy it into your server's `plugins/` folder.

## Use a specific Java for the build only

Your system's default Java stays untouched when you set `JAVA_HOME` for a single command:

```bash
JAVA_HOME=/usr/lib/jvm/java-25-openjdk mvn -DskipTests clean package
```

On Arch, `archlinux-java status` lists the installed versions.

## Project layout

```text
paper/
    pom.xml
src/main/resources/
    plugin.yml
    config.yml
src/main/java/de/muffin/universalprotect/
    UniversalProtect.java       Main class
    ActionLogger.java           Server events -> log entries
    DatabaseManager.java        Database access
    DbType.java                 Engines and SQL dialects
    Migrator.java               Live database migration
    RollbackEngine.java         Rollback, restore, preview
    CommandHandler.java         The /up command
    InspectorListener.java      Inspector mode
    LookupView.java             Chat output
    Settings.java, Blacklist.java, ParamUtils.java, Query.java
    api/                        Public API (modelled on CoreProtect API v13)
```

## Common build errors

| Message                                        | Cause                                                                 |
|------------------------------------------------|-----------------------------------------------------------------------|
| `release version 25 not supported`             | Maven uses an older Java. Set `JAVA_HOME` as shown above.             |
| `Could not resolve io.papermc.paper:paper-api` | `repo.papermc.io` is not reachable. Check network or proxy.           |
| `cannot find symbol`                           | The Paper API version does not match. Check the version in `pom.xml`. |

## More classes

```text
Pager.java                  20-line paging of all output
Investigator.java           /up investigate and /up timeline
AnomalyDetector.java        X-ray and other alerts
Causes.java                 Cause tracking
CommandRegions.java         Reads /fill, /setblock, /clone for #command
Compactor.java              /up compact
CoreProtectImporter.java    /up import-coreprotect
RollbackJournal.java        Crash recovery
StaffAudit.java             /up audit
```

## Fabric edition

The Fabric mod lives in the `fabric/` folder of the repository and is built with Gradle and Fabric Loom. The Gradle wrapper is included, so a system-wide Gradle is not needed (Loom 1.19 needs Gradle 9.8 or newer, which the wrapper provides).

```bash
sudo pacman -S --needed jdk25-openjdk
git clone https://github.com/dev-muffin477/UniversalProtect.git
cd UniversalProtect/fabric
./gradlew build
```

The result is in `fabric/build/libs/`. Use the jar **without** the `-sources` suffix and copy it into your server's `mods/` folder.

```bash
JAVA_HOME=/usr/lib/jvm/java-25-openjdk ./gradlew build
```

The versions of Minecraft, Fabric Loader, Loom and Fabric API are set in `fabric/gradle.properties`. Current values for each Minecraft version are listed at <https://fabricmc.net/develop>. After changing them, also check the `minecraft` and `fabricloader` ranges in `fabric.mod.json`.

```text
fabric/
    build.gradle, settings.gradle, gradle.properties
    src/main/resources/
        fabric.mod.json
        universalprotect.mixins.json
        config.yml
    src/main/java/de/muffin/universalprotect/
        UniversalProtect.java       Mod entry point and /up command registration
        Hooks.java                  Fabric events -> log entries
        Mc.java                     Minecraft access (blocks, items, entities)
        mixin/                      Mixins for explosions, fire, decay and more
        (the other classes are the same as in the Paper edition)
```

| Message                          | Cause                                                              |
| :------------------------------- | :----------------------------------------------------------------- |
| `requires at least Gradle 9.8.0` | An old Gradle is used. Run `./gradlew` instead of a system Gradle. |

## Both editions at once

```bash
./scripts/build-all.sh
```

builds both and copies the jars to `dist/`.

---

**Related pages:** [[Installation]] · [[Troubleshooting]]
