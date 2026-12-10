# Yart Client — Minecraft 26.3 port

This is an isolated porting workspace. The original uploaded JAR on `main`
is the reference and must remain unchanged.

## Preservation requirements

- Keep all 70 original module registrations and their order.
- Keep module names and package paths unchanged.
- Preserve BaseFinder-related classes and behavior.
- Preserve StorageESP's original package placement and behavior.
- Limit changes to compatibility and build integration.
- Do not replace the original JAR.

## Current stage

1. Original JAR integrity and class inventory verified.
2. Separate `mc-26.3-port` branch created.
3. Initial Java 25 / Fabric 26.3 Gradle configuration added.
4. Next: decompile and map the original 1.21.11 bytecode, then migrate references
   to Minecraft 26.3 names and APIs.
5. Compile, inspect module registration parity, and test before calling the JAR ready.

A successful Gradle build alone is not proof of in-game compatibility.
