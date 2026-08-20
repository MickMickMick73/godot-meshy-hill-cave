# Meshy hill cave with door (Godot)

Small hill with a hollow cave and a **separate door piece** that opens into the cave. Meshy AI exports for Godot 4.

**Repo:** https://github.com/MickMickMick73/godot-meshy-hill-cave
**Visibility:** public

Meshy-licensed exports — not Mix-owned original meshes. Use under Meshy’s licence for the account that generated them.

Meshy wrote very long filenames (over Windows MAX_PATH). Copied via 8.3 short names; both files kept because they are not the same hash.

## Files

| Repo file | What | Notes |
|-----------|------|--------|
| hill-cave-door.glb | Hill + hollow cave + separate door (~13 MB) | MESHY_~2.GLB |
| hill-cave-door-alt.glb | Second export (~13 MB, different SHA-256) | MESHY_~1.GLB / Windows (1) name |

Related mine mouth (braced timber shaft): https://github.com/MickMickMick73/godot-meshy-mine-entrance

## Clone

`ash
git clone https://github.com/MickMickMick73/godot-meshy-hill-cave.git
`

## Godot 4

1. Copy the GLBs into the project (e.g. 
es://env/cave/).
2. Open hill-cave-door.glb as a scene. The door should be a separate node from the hill/cave.
3. If it looks unlit: Import dock → enable materials → Reimport.
4. Collision: add a StaticBody3D on the hill; use the door node for open/close.
