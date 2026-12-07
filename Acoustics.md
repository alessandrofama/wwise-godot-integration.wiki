The Wwise integration uses three building blocks to simulate how sound moves through your level:

| Concept | Godot Node | What it represents |
| --- | --- | --- |
| **Room** | `AkRoom3D` | An enclosed space (bedroom, hallway, warehouse) with its own reverb and ambience. |
| **Portal** | `AkPortal3D` | An opening (doorway, window) that lets sound travel between rooms or outdoors. |
| **Geometry** | `AkGeometry3D` | Physical surfaces that block, absorb, or reflect sound. |
| **Acoustic Volume** | `AkAcousticVolume3D` | A helper volume that creates a matched `AkRoom3D` and `AkGeometry3D` for you. |

For deeper detail on how Wwise's Rooms and Portals work under the hood, see the [Rooms and Portals documentation](https://www.audiokinetic.com/en/public-library/2026.1.5_9357/?source=SDK&id=using_rooms_and_portals.html).

> **Before you start (Wwise Authoring checklist)**
> * **For portals and walls:** Enable **Diffraction and Transmission** in your sound's Positioning settings.
> * **For room reverb:** Enable **Use game-defined auxiliary sends** on every sound that should pick up room reverb.

## 1. Create a room

For any box-shaped space, `AkAcousticVolume3D` is the fastest way to start.

1. Add an `AkAcousticVolume3D` to your scene and move it into your room.
2. Drag the face handles in the 3D viewport to fit the inside of the space.
3. Godot automatically creates two children and links them together:
   ```text
   LivingRoom (AkAcousticVolume3D)
   ├── LivingRoom_AkGeometry (AkGeometry3D)  # Defines the room's walls and shape
   └── LivingRoom_AkRoom (AkRoom3D)          # Controls reverb and ambience
   ```
4. Select `AkRoom3D` to set up reverb and room tone, or `AkGeometry3D` to configure wall materials.

<img width="2976" alt="akacousticvolume3d" src="https://github.com/user-attachments/assets/55af49c7-d5d6-48a3-9c81-911c37fa788e" vspace="20" />

Wwise uses the room's geometry to automatically track which room a listener or sound source is in, you do not need to write area-entry or exit signals. For non-box shapes, see [Use custom geometry for a room](#use-custom-geometry-for-a-room).

## 2. Add reverb to a room

Rooms apply reverb by routing sounds inside them to a Wwise Auxiliary Bus.

1. In Wwise Authoring, create an Auxiliary Bus and add a reverb effect (such as **Wwise RoomVerb** or **AK Convolution Reverb**). Enable **Listener Relative Routing** on the bus and set **3D Spatialization** to **Position And Orientation** (the room's rotation will affect the reverb).
2. Confirm that your sounds have **Use game-defined auxiliary sends** enabled in Wwise.
3. In Godot, select the `AkRoom3D` node, assign your bus to **Aux Bus**, and leave **Reverb Level** at `1.0`.
4. Play a sound (for example, using an `AkEvent3D`) inside the room and listen to the reverb tail. Tune the effect in Wwise and adjust **Reverb Level** to taste.

<img width="353" alt="akroom3d_inspector" src="https://github.com/user-attachments/assets/a3586cfd-aafc-4d2a-b299-f5e282c41bbc" vspace="20" />

**Tip:** You can share one reverb bus across several rooms with different **Reverb Level** values, or give each room its own bus. To quickly A/B test what a room contributes, set **Reverb Level** to `0`.

## 3. Connect rooms with a portal

Use `AkPortal3D` for doorways, windows, or openings between two rooms (or between a room and Outdoors).

1. Add an `AkPortal3D` and place it in the opening.
2. Align it so local **X** and **Y** span the doorway and local **Z** points through the wall. Rotate around Y if needed.
   * Keep the node's **Scale** at `(1, 1, 1)` and resize it using **Box Size** instead.
   * **Front** is `-Z` and **Back** is `+Z`.
3. Make the box deep enough that each Z end sits cleanly inside its target room (or Outdoors on one side).
4. Check the viewport labels and any Godot configuration warnings. If both ends resolve to the same room (or both to Outdoors), adjust the portal's position, depth, or the overlapping rooms' **Room Priority**.
5. Set **Initial State** to **Enabled** (open) or **Disabled** (closed), then run the scene and listen from both sides.

<img width="3838" alt="akportal3d" src="https://github.com/user-attachments/assets/bb195b72-aaab-4b9f-8db5-346e7b4543ac" vspace="20" />

### Open and close a door from code

Toggle the portal whenever a door opens or closes:

```gdscript
@onready var portal: AkPortal3D = $Doorway

func set_door_open(is_open: bool) -> void:
    if is_open:
        portal.enable_portal()
    else:
        portal.disable_portal()
```

You can also check the state with `get_current_state()` or restore **Initial State** with `reset_portal_state()`.

> **Note:** Closing a portal does not always make a sound completely silent, sound can still pass through walls (transmission) or travel through other open doorways.

## 4. Set up a reverb zone

A **reverb zone** gives part of a larger space its own acoustic character without needing a doorway or portal, for example, an alcove inside a hall or a covered porch open to Outdoors.

1. Add an `AkAcousticVolume3D` and size it around the sub-area.
2. On its `AkRoom3D`, assign an **Aux Bus** and **Reverb Level**. If it overlaps a parent room, give the zone a higher **Room Priority** so objects inside it pick the zone.
3. Enable **Enable Reverb Zone** and set **Parent Room** to the containing `AkRoom3D` (or leave it empty for Outdoors).
   * A parent room can have multiple zones, but each zone can only have one parent (and cannot reference itself or form a loop).
4. On the zone's `AkGeometry3D`, set **TL** (Transmission Loss) to `0` on the open boundary faces where you want a smooth transition.
5. Start with **Transition Region Width** at `1.0` and adjust it while moving the listener across the boundary.

Because Wwise links a reverb zone directly to its parent, no portal is needed between them. Still use portals to connect to separate rooms.

## 5. Set up acoustic surfaces

Surfaces tell Wwise how sound behaves when it hits or passes through a wall:
* **Acoustic Texture:** Controls which frequencies bounce back as early reflections (used by **Wwise Reflect**).
* **Transmission Loss (TL):** Controls how much sound is attenuated when passing *through* a wall (`0` = passes straight through, `1` = maximum attenuation).

1. Select the `AkGeometry3D` node on your volume, mesh, or collision source.
2. In **Surfaces**, use the **All Surfaces** row to set a baseline **Texture** and **TL** for the entire shape.
3. Override individual rows where materials differ, for example, carpet on the floor and concrete on the walls. On an upright volume, `-Y` is the floor and `+Y` is the ceiling.

<img width="3838" alt="akgeometry-surfaces" src="https://github.com/user-attachments/assets/bde0e51c-e5e0-46ec-9776-12f91de2ff6d" vspace="20" />

> **Two common gotchas**
> * **Textures do not change room reverb:** Assigning an Acoustic Texture only affects early reflections (Wwise Reflect), not your room's late reverb bus or its transmission loss.
> * **TL `0` disables reflections:** Any surface with a Transmission Loss of `0` is ignored by reflection and diffraction rays. If a surface should bounce sound, set TL above `0`.

## 6. Advanced geometry setups

### Use custom geometry for a room

For irregular rooms, use a simplified, watertight shell instead of a detailed level mesh full of furniture.

1. Add a `MeshInstance3D` with a closed room shell.
2. Add an `AkGeometry3D` as a direct child of the mesh (it inherits the mesh's triangles and transform).
3. Add an `AkRoom3D` and assign the `AkGeometry3D` to **Associated Geometry**.
4. Keep the shell closed across doorways, portals will cut the acoustic openings for you.

```text
CustomAcoustics (Node3D)
├── RoomShell (MeshInstance3D)
│   └── AkGeometry3D
└── CustomRoom (AkRoom3D)
```

* **Mesh surfaces:** Each row in **Surfaces** maps to a mesh surface (using its material name if available). Split floor and wall materials if they need different settings.
* **Collision shapes:** You can also place `AkGeometry3D` under a `CollisionShape3D`, or under a `CollisionObject3D` (like `StaticBody3D`) to collect its direct `CollisionShape3D` children. Supported shapes: boxes, spheres, capsules, cylinders, convex polygons, and concave polygons.

### Standalone walls and obstacles

You can use `AkGeometry3D` without an `AkRoom3D`, for example, on a freestanding wall or pillar that blocks or reflects sound. Open meshes work fine for propagation. Only room containment requires a closed shape.

If you use a simple `AkAcousticVolume3D` for room containment *plus* detailed meshes for walls, turn off **Use for Reflections and Diffraction** on the volume's `AkGeometry3D` so Wwise does not calculate the same walls twice.

### Early reflections (Wwise Reflect)

To hear sound bouncing off nearby walls:
1. Create a separate Auxiliary Bus in Wwise Authoring with the **Wwise Reflect** plug-in.
2. Enable **Listener Relative Routing** and set **3D Spatialization** to **None** (see the [Reflect documentation](https://www.audiokinetic.com/en/public-library/2026.1.5_9357/?source=Help&id=wwise_reflect_plug_in_effect)).
3. Ensure the Reflect plug-in is included on your target platform and that reflecting surfaces have **TL** above `0`.

To test your Acoustic Textures, play a short, sharp sound (like a clap) and listen for changes in the early reflections.

## 7. Verify your setup in Wwise

1. Run your game with a profiling-capable build.
2. In Wwise Authoring, connect via **Remote Connections** and start a capture.
3. Open the **Game Object 3D Viewer**.

<img width="3838" alt="go3d-viewer" src="https://github.com/user-attachments/assets/5c2b3150-7c03-4add-8a14-1849f57ce0da" vspace="20" />

Check that:
* The listener and emitters appear inside the expected rooms.
* Toggling a portal visually opens and closes the sound path.
* Auxiliary sends are active and the reverb effect is loaded.
* Reflection rays hit the surfaces you expect.

## Inspector Reference

### `AkRoom3D`

### Room properties

#### Room

| Property | What it does |
| --- | --- |
| **Transmission Loss** | A representative loss value for the whole room, from `0` to `1`. Wwise uses it for room tone heard from another room, room output spatialization, and direct transmission when both rooms lack geometry enabled for reflection and diffraction. Geometry surface values provide more detailed direct transmission and override the room value. Set a representative room value even when using surface values. |
| **Distance Behavior** | Controls how this room affects distance calculations for parent and lower-priority overlapping rooms. **Substract** (the Inspector's spelling) treats it as a distinct space and subtracts it from those rooms. **Exclude** leaves it out of their distance calculation; this option is experimental in Wwise. See [Room Distance Behavior](https://www.audiokinetic.com/en/public-library/2026.1.5_9357/?source=SDK&id=spatial_audio_roomsportals_distance.html). |
| **Room Priority** | Decides which room wins when rooms overlap: a higher value takes priority. The default is `100`. If priorities tie, Wwise selects the inner room. |
| **Associated Geometry** | Points to the `AkGeometry3D` that defines the room's shape. A volume sets this up for you. For a custom room, assign it yourself. |
| **Keep Registered** | Keeps the room's Wwise game object registered, which is useful for calls such as RTPC updates or manually posted ambience. An assigned **Room Tone Event** already keeps it registered. |

#### Room Reverb

| Property | What it does |
| --- | --- |
| **Aux Bus** | The Wwise Auxiliary Bus used for the room's reverb. |
| **Reverb Level** | Scales the send from emitters to the room's bus, from `0` to `1`. The default is `1`. |

#### Room Tone

| Property | What it does |
| --- | --- |
| **Room Tone Event** | An Event posted on the room game object for diffuse ambience. The integration stops it when the room leaves the tree. Use a separate positioned emitter for a source such as a fan. |
| **Aux Send Level to Self** | Adds reverb to sounds posted on the room game object, including room tone. `0` disables this send. It is separate from **Reverb Level**, which controls sends from emitters. |

#### Reverb Zone

| Property | What it does |
| --- | --- |
| **Enable Reverb Zone** | Makes this room a reverb zone. |
| **Parent Room** | The room containing the zone. Leave it empty to use Outdoors. A parent can have several zones; each zone has one parent. |
| **Transition Region Width** | The width of the transition centered on the zone's geometry. Wwise applies it at triangles with `0` transmission loss. A wider region gives you more space over which to transition. |

### `AkPortal3D`
| Property | What it does |
| --- | --- |
| **Initial State** | Whether the portal starts **Enabled** (open) or **Disabled** (closed). |
| **Adjacent Room Bleed** | Scales how much reverb bleeds into adjacent rooms through this portal (default: `1`). Below `1` reduces bleed, above `1` increases it, and `0` disables it. |

### `AkGeometry3D`
| Property | What it does |
| --- | --- |
| **Is Static** | Turn off if the mesh or its parent moves during gameplay so Wwise updates its transform. |
| **Use for Reflections and Diffraction** | Includes this geometry in ray calculations. Turn off for containment-only room volumes. |
| **Enable Diffraction** | Lets sound bend around eligible edges (requires diffraction enabled on the sound in Wwise). |
| **Enable Diffraction on Boundary Edges** | Includes open edges (like the edge of a freestanding wall). Keep off for closed room shells unless needed. |
| **Is Solid** | Treats the geometry as a solid block for transmission, applying the highest surface loss on entry and exit. (Ignored when Wwise uses the **Max** transmission operation.) |
| **Bypass Portal Subtraction** | *(Experimental)* Stops portals from cutting acoustic openings through this geometry. Leave off for standard room shells. |
| **Surfaces** | Assigns **Texture**, **TL** (`0`–`1`), and **Enabled** per face, mesh surface, or collision shape. Unchecking **Enabled** keeps the face for room containment, but removes its texture/TL and hides it from reflection and diffraction rays. **All Surfaces** edits every row at once (**Mixed** means rows differ). |