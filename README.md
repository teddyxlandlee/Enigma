# Enigma

> **This is an independent, community-maintained fork of
> [FabricMC/Enigma](https://github.com/FabricMC/Enigma).** It is not affiliated
> with or endorsed by FabricMC.

Enigma is a tool for deobfuscation of Java bytecode. It was originally forked
from [cuchaz's Enigma](https://bitbucket.org/cuchaz/enigma) by FabricMC;
copyright Jeff Martin.

## Why this fork

Upstream has had no commits since February 2026, while Fabric's
tooling focus has shifted to the unobfuscated Minecraft era (for example,
[Annotater](https://github.com/FabricMC/annotater) and
[mcsrc.dev](https://mcsrc.dev/)). This fork continues to maintain Enigma for
the remaining legacy, obfuscated Minecraft versions and for general Java
bytecode.

It keeps the `cuchaz.enigma` packages and the `cuchaz` Maven group for drop-in
compatibility.

## Fork changes

Compared with upstream `master`:

- Gradle 9.9.4 and ASM 9.11.1 — build on JDK 27 and read through Java 28 class
  files.
- Vineflower 1.12.0 — fixes type-annotation decompilation
  ([#580](https://github.com/FabricMC/Enigma/issues/580)).
- FlatLaf 3.8 — includes macOS arm64/x86_64 and Linux arm64 natives.
- Shadow 9.6.1 with explicit native-artifact handling.
- `Enable-Native-Access: ALL-UNNAMED` for Java 24+ native-access warnings.
- CI uploads the built jars as artifacts.

## License

Enigma is distributed under the [LGPL-3.0](LICENSE).

Enigma includes the following open-source libraries:

- [Vineflower](https://github.com/Vineflower/vineflower) (Apache-2.0)
- A [modified version](https://github.com/FabricMC/cfr) of [CFR](https://github.com/leibnitz27/cfr) (MIT)
- A [modified version](https://github.com/FabricMC/procyon) of [Procyon](https://bitbucket.org/mstrobel/procyon) (Apache-2.0)
- [SyntaxPane](https://github.com/Sciss/SyntaxPane) (Apache-2.0)
- [FlatLaf](https://github.com/JFormDesigner/FlatLaf) (Apache-2.0)
- [jopt-simple](https://github.com/jopt-simple/jopt-simple) (MIT)
- [ASM](https://asm.ow2.io/) (BSD-3-Clause)

## Usage

Upstream releases are available from the
[Fabric Maven](https://maven.fabricmc.net/cuchaz/enigma-swing/), but they do
not include the changes in this fork. This fork does not currently publish its
own Maven artifacts.

Build from source:

```bash
./gradlew build
```

The standalone GUI and CLI jars are written to `enigma-swing/build/libs/` and
`enigma-cli/build/libs/`. CI also uploads them from the Actions tab.

### Launching the GUI

```bash
java -jar enigma-swing/build/libs/enigma-swing-<version>-all.jar
```

### On the command line

```bash
java -jar enigma-cli/build/libs/enigma-cli-<version>-all.jar
```

## Upstream

- [FabricMC/Enigma](https://github.com/FabricMC/Enigma)
- [FabricMC/annotater](https://github.com/FabricMC/annotater)
- [mcsrc.dev](https://mcsrc.dev/)
