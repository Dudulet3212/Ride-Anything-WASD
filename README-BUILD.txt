RideAnything 26.1.2 WASD NETWORKED

This version fixes the previous WASD implementation by sending client keyboard
input to the integrated/dedicated server through Fabric custom payload networking.
The server-side mob movement no longer reads player.zza/player.xxa.

Controls:
W/S = forward/back
A/D = strafe/turn relative to player facing
Space = jump
Sprint = speed boost
Any item can be held while mounting.

Build:
    gradle.bat build

Minecraft 26.1.2
Fabric Loader 0.19.3
Fabric API 0.155.2+26.1.2
Java 25

Fabric 26.1 renamed PayloadTypeRegistry playC2S -> serverboundPlay.
