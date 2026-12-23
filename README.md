[README.md](https://github.com/user-attachments/files/36744205/README.md)
# Ragdoll Arms (Fabric, Minecraft Java 1.21.1)

Status: first version, not yet compiled or played.

## Build
Online: put this folder in a GitHub repository (include `.github`). Open Actions,
wait for "build", and download the `ragdoll-arms` artifact.

On your computer: install JDK 21 and Gradle 8.12, then run `gradle build` here.
The jar is in `build/libs/` (use the one without `-sources`).

## Install
Install Fabric Loader for 1.21.1, then put this jar and Fabric API in `mods`.
On a server, both the server and each player need them.

## Controls
| Input | Action |
|---|---|
| R | Ragdoll arms on/off |
| Hold left / right mouse | Reach with left / right arm |
| Touch a wall or ledge | Grip it |
| Look down / up while gripping | Pull up / lower yourself |
| Jump while gripping | Let go and hop |
| Touch a mob | Grab and drag it; flick and release to throw |
| Hold button, then flick into something | Punch a mob or block |
| Hold V + mouse button | Fists: every touch hits (easier mining) |
| Block in hand, touch a surface | Place it (sneak to grip instead) |

Right arm uses your main hand, left arm your off hand.

## Limits
- Other players do not see your floppy arms yet.
- On multiplayer servers set `allow-flight=true`, or hanging may get you kicked.
- Large mobs are too heavy to drag or throw.
