# Rooms File Format

This document describes the files in which Rooms stores rooms and Things, in
enough detail to open them, understand their contents and render them.

There are two kinds of file:

* A **room file** is a ZIP archive holding one whole room: its settings, all
  the Things in it, and the voxel models, images and sounds they use.
* A **Thing file** (extension `.thing`) is a ZIP archive holding one Thing (or
  a few Things exported together), plus the files it uses.

Both are flavors of the same format. The scene description inside each is a
text file written in **RDF** (Rooms Data File), a small text format described
in [section 3](#3-rdf-syntax). Voxel models are stored as `.vox` files, a
variant of the MagicaVoxel format described in [section 8](#8-vox-files).

**Scope.** This document covers the visual content of a room: geometry,
transforms, colors, text, images, lights and frame animation. Rooms and Things
can also carry behavior (scripts). Behavior is stored in the files, and this
document tells you where, but it does not specify how to run it. A file
describes the room as it looks before any script has run.

Rooms is built with Unity. You don't need Unity to read these files, but
several conventions (coordinate system, rotation order, light parameters) are
Unity's, and this document says so where that helps.

*Unity is a trademark or registered trademark of Unity Technologies or its
affiliates in the U.S. and elsewhere. Rooms is not affiliated with, sponsored
by, or endorsed by Unity Technologies or its affiliates.*

---

## 1. Concepts

* A **room** is a tree of **nodes**. Each node is one object in the room; the
  app calls them "Things". A node has a transform, a model, and optional
  extras such as text, an image, a light or an animation.
* Nodes can have child nodes. A child's transform is relative to its parent.
* Most nodes are **voxel models**. The few exceptions are the room's walls and
  floor, plain boxes, nodes with no model at all (used only to group
  children), and special system nodes.
* Every node has a 32-bit identifier called its **hNode**, written in
  hexadecimal (for example `0x0000002A`). The root of the tree always has the
  hNode `0xBEEF0001`. The value `0x00000000` means "no node".

---

## 2. Containers

Both file kinds are standard ZIP archives. Entries are stored flat: there are
no directories. Entries may be compressed with Deflate or stored uncompressed.

Ignore any entry whose name starts with `._` (metadata added by some operating
systems).

### 2.1 Room file

| Entry | Meaning |
|---|---|
| `room.dat` | The room description, in RDF. Required. See [section 4](#4-the-room-document). |
| `project.dat` | Bookkeeping about the other files, in RDF. Optional. See below. |
| `*.vox` | Voxel models, referenced by nodes. |
| `*.png`, `*.jpg`, `*.jpeg` | Images, used as wall or floor textures or shown on a node's media canvas. |
| `*.mp3`, `*.wav` | Sounds, used by scripts. Not needed to render the room. |
| `*.mp4`, `*.mov`, `*.ogv` | Videos shown on a media canvas. Rare. |
| `thumbnail.png`, `THIRD-PARTY` | Obsolete leftovers in old rooms. Ignore them unless a node refers to `thumbnail.png` by name. |

File names are chosen by the app or by the user. Voxel models usually have
random 16-character names such as `k3Jx0aQm9ZpL2vTb.vox`. Nodes refer to files
by their exact entry name. A file may be present without being referenced by
any node.

`project.dat` is not needed to display a room. It looks like this:

```
version: 1
fileFlags: {
  "photo.png"
  1
}
```

`fileFlags` is a flat list of alternating file names and integer flags. Flag
`1` marks a file that the app added automatically and may delete when nothing
uses it any more.

### 2.2 Thing file

| Entry | Meaning |
|---|---|
| `XXXXXXXX.node` | One exported top-level node and all its descendants, in RDF. `XXXXXXXX` is the hNode the node had when it was exported, as 8 hexadecimal digits. See [section 5.9](#59-nodes-in-a-thing-file). |
| `icon.png` | A thumbnail of the Thing, present in some files. Not part of the Thing itself. |
| everything else | Files used by the nodes: `.vox` models, images, sounds. Same as in a room file. |

A Thing file normally has exactly one `.node` entry. It has several when a few
Things were exported together. There is no `room.dat` and no `project.dat`.

---

## 3. RDF syntax

RDF is a UTF-8 text format made of two things only: **scalars** and
**collections**.

```
name: "Bruno"
age: 40
tall: false
height: 1.65
address: {
  street: "Loremipsumstraße"
  city: "Loremipsumstadt"
}
cats: {
  {
    name: "First Cat"
  }
  {
    name: "Second Cat"
  }
}
```

### 3.1 Tokens

A file is a sequence of tokens separated by whitespace. Whitespace and line
breaks have no meaning other than separating tokens. There are no commas
between items.

| Token | Rule |
|---|---|
| `{` and `}` | Open and close a collection. They must balance. |
| Bare scalar | One or more characters from `a-z A-Z 0-9 _ - . :`. It ends at the first character outside that set. |
| Quoted scalar | Starts and ends with `"`. May span lines and contain any character. |
| Comment | From `#` to the end of the line. Recognized only outside quoted scalars. |

Escapes inside a quoted scalar:

| Escape | Meaning |
|---|---|
| `\"` | `"` |
| `\\` | `\` |
| `\n` | line feed |
| `\t` | tab |
| `\uXXXX` | the UTF-16 code unit with that hexadecimal value (4 digits) |
| `\` + any other character | that character |

The app writes every character outside printable ASCII as `\uXXXX`, including
line breaks (`\u000A`). Characters outside the Basic Multilingual Plane appear
as two `\uXXXX` escapes forming a surrogate pair, so combine them when you
decode.

A quoted scalar and a bare scalar with the same content are the same value.
The app quotes all strings, and writes numbers and booleans bare.

### 3.2 Structure

The whole file is one collection with no braces around it. A collection
contains scalars and nested collections, in order.

A scalar that ends in `:` is used as a **key**. A key is followed by exactly
one value, which is either a scalar or a collection. Collections are used in
two ways:

* as a **record**: a sequence of key and value pairs;
* as a **list**: a sequence of values with no keys (for example, a list of
  child nodes, each a collection of its own).

Which one applies depends on where the collection appears, and this document
says which for each one. Keys can appear in any order unless stated otherwise.

**Skip keys you don't know.** Files can contain keys that this document
doesn't list, and future versions will add more. To skip an unknown key,
discard the value that follows it: one scalar, or everything up to the
matching `}`.

### 3.3 Value types

| Type | Encoding |
|---|---|
| String | A scalar. |
| Integer | Decimal digits, with an optional leading `-`. A `0x` prefix means hexadecimal. |
| Float | Decimal with `.` as the separator, never a comma. May use exponent notation (`1E-05`). `Infinity`, `-Infinity` and `NaN` are possible but not expected. |
| Boolean | `true` or `false`. |
| Vector | A quoted scalar with three floats separated by commas: `"12.5, 0, -3"`. |
| Color | A quoted scalar `"#rrggbb"`, in sRGB. Old files may instead hold a vector of three floats from 0 to 1, in red, green, blue order. Check for a leading `#`. |
| hNode | A quoted scalar with a hexadecimal number: `"0x0000002A"`. |

---

## 4. The room document

`room.dat` is an RDF record. The `version` key comes first.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `version` | string | required | Format version, `major.minor.revision`. Currently `1.0.3`. See [section 9](#9-versions-and-old-files). |
| `bgColorOuter` | color | `#8ba4dc` | Background color at the edges of the view. |
| `bgColorInner` | color | `#b1e7f9` | Background color at the center of the view. |
| `lightingPreset` | integer | `0` | Which lighting setup the room uses. See [section 7](#7-lighting). |
| `hNodeDefaultCamera` | hNode | absent | The camera node the room is viewed from. Absent means the standard view. See [section 6.5](#65-cameras). |
| `musicId` | string | `""` | Identifier of a background music track from the app's music catalog. The track is not in the file. |
| `disableSaveWarning` | boolean | `false` | Editor setting. Ignore. |
| `root` | record | required | The root node, which contains every other node. See [section 5](#5-nodes). |

The background is a radial gradient in screen space, not part of the 3D
scene: `bgColorInner` at the center of the view, blending to `bgColorOuter`
towards the edges.

### 4.1 Coordinate system

* Coordinates follow the Unity convention: **left-handed, +Y up**.
* One unit is the edge of one voxel of a model at scale 1.
* The room is centered on the origin in X and Z. The top of the floor is at
  Y = 0.
* The usable interior of a room is 95 × 70 × 95 units: X and Z from −47.5 to
  47.5, and Y from 0 to 70. Nothing prevents a node from being outside it.
* The two walls stand on the +X side (the "east" wall) and the +Z side (the
  "north" wall). The other two sides are open, and the standard view looks in
  from the −X, −Z corner.

To convert to a right-handed system such as glTF's, negate one axis (Z is the
usual choice) in positions, and adjust rotations and triangle winding to
match.

---

## 5. Nodes

A node is an RDF record. In `room.dat` the `root` key holds the root node, and
every other node is nested inside it through `children`.

The root node carries the same keys as any other node, but only its `children`
matter. It has no model, and its transform is the identity; ignore its other
keys.

### 5.1 Node keys

| Key | Type | Default | Meaning |
|---|---|---|---|
| `hNode` | hNode | | This node's identifier. Unique within the room. Not present in Thing files. |
| `name` | string | `""` | The node's name. Not unique. |
| `modelName` | string | `""` | What the node looks like. See [section 5.3](#53-models). |
| `localPos` | vector | `0, 0, 0` | Position relative to the parent. |
| `localRot` | vector | `0, 0, 0` | Rotation relative to the parent, as Euler angles in degrees. |
| `scale` | float | `1` | Uniform scale. |
| `localSize` | vector | | Size of the node's bounding box, before `scale`. See [section 5.3](#53-models). |
| `color` | color | `#ffffff` | Tint. Multiplies the model's colors. |
| `opacity` | float | `1` | 0 is invisible, 1 is opaque. |
| `texName` | string | `""` | Name of an image file used as a texture. Only for walls, floor and boxes. See [section 5.4](#54-walls-floor-and-boxes). |
| `texTiling` | integer | `0` | How the texture repeats. See [section 5.4](#54-walls-floor-and-boxes). |
| `mediaName` | string | `""` | What the node's media canvas shows. See [section 5.6](#56-media-canvas). |
| `flags` | integer | `0` | Bit flags. See [section 5.2](#52-flags). |
| `physicsType` | integer | `0` | How the node takes part in physics. See [section 5.8](#58-behavior-and-physics). |
| `textOverlay` | record | absent | Text shown on the node. See [section 5.5](#55-text-overlay). |
| `mediaCanvas` | record | absent | Where an image or video is shown on the node. See [section 5.6](#56-media-canvas). |
| `lightSpec` | record | absent | A light emitted by the node. See [section 5.7](#57-light). |
| `renderSpec` | record | | Glow settings. See [section 6.3](#63-surfaces). |
| `animSpec` | record | | How a multi-frame model plays. See [section 6.4](#64-frame-animation). |
| `cameraSpec` | record | absent | Camera settings, when the node is a camera. See [section 6.5](#65-cameras). |
| `bubbleFontFace` | integer | `0` | Font of the speech bubbles that scripts can show. Same values as the font table in [section 5.5](#55-text-overlay). |
| `script` | string | `""` | The node's script source. See [section 5.8](#58-behavior-and-physics). |
| `sparkProgram` | record | absent | A visually-authored program. See [section 5.8](#58-behavior-and-physics). |
| `hNodeOfOriginal` | hNode | `0x00000000` | If not zero, this node was made as a linked copy of that node. Informational: every node carries all of its own data. |
| `thingLibraryId` | string | absent | Identifier of the published Thing this node was created from. |
| `creatorUname` | string | absent | User name of the Thing's author. |
| `systemSpec` | string | absent | Marks a system node. See [section 5.10](#510-system-nodes). |
| `packagedHNode` | hNode | absent | Only in Thing files. See [section 5.9](#59-nodes-in-a-thing-file). |
| `children` | list | absent | Child nodes, each a record. |

`hNode`, `name` and `modelName` are always the first three keys of a node, in
that order.

### 5.2 Flags

`flags` is a bit field. Bits not listed here are either obsolete or only used
while the app is running; ignore them.

| Bit | Name | Meaning |
|---|---|---|
| `0x00000010` | text overlay | The node shows text. `textOverlay` is present. |
| `0x00000020` | wall or floor | The node is one of the room's walls or its floor. |
| `0x00000040` | light | The node emits light. `lightSpec` is present. |
| `0x00000200` | media stretch | The image on the media canvas is stretched to fill it instead of cropped. |
| `0x00001000` | hidden wall or floor | On a wall or floor node: it is not shown. |
| `0x00002000` | locked | Editor setting: the node can't be moved. |
| `0x00004000` | bundle | Editor setting: the node and its descendants are selected as one. |
| `0x00008000` | text auto-size | The text shrinks to fit its area. |
| `0x00010000` | camera | The node is a camera. `cameraSpec` is present. |
| `0x00020000` | system | The node is a system node. `systemSpec` is present. |
| `0x00040000` | inactive | The node and all its descendants are not shown. |
| `0x00080000` | no click hint | Don't show a hint that the node can be clicked. |

### 5.3 Models

`modelName` selects what the node looks like:

| `modelName` | Meaning |
|---|---|
| ends in `.vox` | A voxel model: the file of that name in the archive. |
| starts with `PREFAB:` | A wall or the floor. See [section 5.4](#54-walls-floor-and-boxes). |
| `BLOCK` | A plain box. See [section 5.4](#54-walls-floor-and-boxes). |
| empty | No geometry. The node only groups its children, or carries a light. |

**The node's origin is the center of the bottom face of its bounding box.**
The box extends half of `localSize.x` to each side in X, half of `localSize.z`
to each side in Z, and from 0 to `localSize.y` in Y.

For a voxel model, the bounding box is the model's full grid, including empty
space around the voxels. If the model is `sx × sy × sz` voxels (in Rooms axes,
see [section 8](#8-vox-files)), the voxel at grid position `(x, y, z)` fills
this cube in the node's local space:

```
from (x − sx/2,      y,      z − sz/2)
to   (x − sx/2 + 1,  y + 1,  z − sz/2 + 1)
```

The divisions are not rounded: for an odd `sx`, voxel boundaries fall on
half units.

For a voxel node, take the size from the `.vox` file, not from `localSize`.
The app overwrites `localSize` with the model's size whenever it loads the
node, so a stale value in the file has no effect.

### 5.4 Walls, floor and boxes

A room normally has three special nodes, flagged as "wall or floor" and
identified by name:

| `name` | `modelName` | Position | Shape in local space |
|---|---|---|---|
| `FLOOR` | `PREFAB:BasicFloor` | `0, −5, 0` | X from −47.5 to 47.5, Y from 0 to 5, Z from −47.5 to 47.5 |
| `NORTH_WALL` | `PREFAB:BasicWallNorth` | `2.5, −5, 50` | X from −50 to 50, Y from 0 to 75, Z from −2.5 to 2.5 |
| `EAST_WALL` | `PREFAB:BasicWallEast` | `50, −5, 2.5` | X from −2.5 to 2.5, Y from 0 to 75, Z from −50 to 50 |

These nodes are always at the positions above with no rotation, whatever
`localPos`, `localRot` and `localSize` say in the file: the app resets them on
load. A wall or floor with the "hidden wall or floor" flag is not shown. A
room can lack any of the three.

The shapes can be treated as boxes. The floor's top face is
at Y = 0, and the walls' inner faces are at X = 47.5 and Z = 47.5. A file with
version `1.0.0` names both walls `PREFAB:BasicWall`; see
[section 9](#9-versions-and-old-files).

A `BLOCK` node is a box of size `localSize`, with the node's origin at the
center of its bottom face like any other node. It is rare. The app applies
the node's `scale` to a `BLOCK` twice; such nodes normally have a scale of 1.

**Color and texture.** Walls, floor and boxes are drawn in the node's `color`.
If `texName` is not empty, it names an image in the archive, and the image is
multiplied by `color`. Textures are sampled without filtering (nearest
neighbor) and they repeat. `texTiling` says how:

* `0`: the image is stretched once over each face.
* A positive number `n`: the image repeats. Across a face, it repeats
  `n × W / imageWidth` times horizontally and `n × H / imageHeight` times
  vertically, where `W × H` is 100 × 75 for the walls and 95 × 95 for the
  floor. With `n = 1`, one pixel of the image covers one unit.

`texName` has no effect on voxel models.

### 5.5 Text overlay

A node shows text when it has the "text overlay" flag. The text is drawn on a
flat rectangle placed in the node's local space.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `text` | string | `""` | The text. May contain line breaks. Empty means nothing is shown. |
| `align` | integer | `0` | Alignment within the rectangle. See below. |
| `fontSize` | integer | `40` | Font size. `0` or less means 40. |
| `fontFace` | integer | `0` | Font. See below. |
| `color` | color | | Text color. |
| `localPos` | vector | | Center of the rectangle, in the node's local space. |
| `localRot` | vector | | Rotation of the rectangle, as Euler angles in degrees. |
| `localScale` | vector | | `x` is the rectangle's width and `y` its height, in units. `z` is unused. |

With no rotation, the rectangle lies in the XY plane and is read by someone
looking along +Z: the text faces −Z, with +X to the reader's right and +Y up.
`localRot` is then applied, and the result follows the node's own transform.

`align` values:

| Value | Alignment | Value | Alignment | Value | Alignment |
|---|---|---|---|---|---|
| 0 | center | 3 | top center | 6 | bottom center |
| 1 | middle left | 4 | top left | 7 | bottom left |
| 2 | middle right | 5 | top right | 8 | bottom right |

`fontFace` values:

| Value | Font | Size correction |
|---|---|---|
| 0 | Silkscreen | × 1 |
| 1 | Kode Mono | × 1 |
| 2 | Jersey | × 1.5 |
| 3 | Jacquard | × 1.5 |

Any other value means Silkscreen. All four are freely available fonts; the
files don't embed them.

A font size of 10 corresponds to a text height of about 1 unit, before the
size correction in the table. Text wraps at the rectangle's width. With the
"text auto-size" flag, `fontSize` is a maximum and the text shrinks until it
fits the rectangle. The node's `opacity` applies to the text too.

The rectangle is derived from the voxel model: the app finds the marker voxels
described in [section 8.5](#85-marker-voxels) and writes the resulting
`localPos`, `localRot` and `localScale` into the file. You can use the values
in the file directly.

### 5.6 Media canvas

A node with a `mediaCanvas` record has a flat rectangle on which it shows an
image or a video. `mediaName` on the node says what is shown.

| Key | Type | Default | Meaning |
|---|---|---|---|
| `localPos` | vector | | Center of the rectangle, in the node's local space. |
| `localRot` | vector | | Rotation of the rectangle, as Euler angles in degrees. |
| `localScale` | vector | | `x` is the rectangle's width and `y` its height, in units. |
| `mediaStartTime` | integer | `0` | For videos, where playback starts, in seconds. |
| `mediaVolume` | float | `1` | For videos, the sound volume from 0 to 1. |

The rectangle is oriented like the text rectangle: with no rotation it faces
−Z.

`mediaName` takes one of these forms:

| Form | Meaning |
|---|---|
| empty | Nothing is shown. |
| a name ending in `.png`, `.jpg` or `.jpeg` | An image file in the archive. |
| a name ending in `.mp4`, `.mov` or `.ogv` | A video file in the archive. |
| `EXT:` + data | An image at an external URL. |
| `BUCKET:` + data | An image stored on the Rooms servers. Not in the file. |
| `ROOMTHUMB:` + room path | The thumbnail of another room. Not in the file. |
| `PHOTO:` + id, `CHANNEL:` + number | Images produced by scripts while the room runs. Never meaningful in a file. |

The data after `EXT:` or `BUCKET:` is the UTF-8 URL or storage path, with
every byte XORed with 42, then encoded in standard Base64. To decode, undo the
Base64 and XOR each byte with 42.

An image keeps its aspect ratio: it is scaled to cover the rectangle and
cropped evenly on the two overflowing sides. With the "media stretch" flag it
is instead stretched to fill the rectangle exactly. The node's `opacity`
applies to the image.

Like the text rectangle, the media rectangle is derived from marker voxels in
the model ([section 8.5](#85-marker-voxels)), and the values in the file can
be used directly.

### 5.7 Light

A node with the "light" flag emits a point light.

| Key | Type | Meaning |
|---|---|---|
| `enabled` | boolean | Whether the light is on. |
| `color` | color | Light color. |
| `intensity` | float | Brightness. 1 is a typical value. |
| `range` | float | How far the light reaches, in units, before scaling. |
| `localPos` | vector | Position of the light in the node's local space. |

`intensity` and `range` have the meaning they have for a Unity point light.
The effective range is `range` multiplied by the node's own `scale` (not by
the scales of its ancestors). The app shows at most 8 node lights at a time.

The light's position is derived from a marker voxel in the model
([section 8.5](#85-marker-voxels)), and the value in the file can be used
directly.

### 5.8 Behavior and physics

These keys describe what a node does, not what it looks like:

* `script` holds source code in Lua, written against the Rooms scripting API.
* `sparkProgram` holds a program made with the app's visual programming tool.
  Its contents are not specified here; skip the record.
* `physicsType` says how the node behaves physically:

| Value | Meaning |
|---|---|
| 0 | Solid and unaffected by forces. Moves only when a script moves it. |
| 1 | Falls and collides, but stays upright. |
| 2 | Falls, collides and tumbles freely. |
| 3 | Other objects pass through it. |
| 4 | Other objects pass through it, and it reports the contact to scripts. |

Scripts can move, recolor, show, hide, create and delete nodes while a room
runs, so a running room can look different from its file.

**Physics is not specified by this format.** Physics in Rooms is whatever
Unity's physics engine does with the node's bounding box (a box for static
nodes, a capsule for the falling ones). The files don't specify masses,
friction or any other physics parameter. Treat `physicsType` as a description
of intent.

### 5.9 Nodes in a Thing file

Each `.node` entry of a Thing file is an RDF document whose top level is the
node record itself: there is no `version` key and no `root` wrapper. The keys
are those of [section 5.1](#51-node-keys), with these differences:

* There is no `hNode` key, on the node or on its descendants.
* `packagedHNode` holds the hNode the node had in the room it was exported
  from. Use it as the node's identifier within the file. `hNodeOfOriginal`
  values refer to these identifiers, and so do the node references inside
  `sparkProgram`.
* The top-level node's `localPos` and `localRot` are the ones it had in its
  original room. They don't mean anything on their own. If a file has several
  `.node` entries, their positions relative to each other are meaningful. The
  app, when importing, moves the group so that the average of the top-level
  positions lands on the chosen spot.

A Thing file has no room settings. Display it with the default lighting
(preset 0) and any background.

### 5.10 System nodes

A node with the "system" flag has a `systemSpec` string and stands for
something the app supplies when the room runs. It never has children in the
file.

| `systemSpec` | Meaning |
|---|---|
| `AVATAR:` + id | A user's avatar. The avatar's appearance is not in the file. |

Draw whatever model the node itself has, or skip it.

---

## 6. Rendering

### 6.1 Transforms

A node's local transform is, in order: scale by `scale` (uniformly), rotate by
`localRot`, translate by `localPos`. As a matrix:

```
M = T(localPos) · Ry(rot.y) · Rx(rot.x) · Rz(rot.z) · S(scale)
```

This is Unity's Euler convention: the rotation about Z is applied first, then
X, then Y, each about the fixed parent axes. A node's world transform is its
parent's world transform multiplied by `M`. Scale is inherited: a child of a
node with `scale` 2 is drawn twice as large and twice as far from the parent's
origin. The children of the root are in world space.

`color` and `opacity` are not inherited. Each node has its own.

### 6.2 Visibility

Don't draw a node if any of these is true:

* it or any of its ancestors has the "inactive" flag (this hides the whole
  subtree, including text, images and lights);
* its `opacity` is 0.001 or less (this hides only the node's own model);
* it is a wall or floor with the "hidden wall or floor" flag;
* it has the "camera" flag (camera nodes are visible in the editor only).

### 6.3 Surfaces

Voxel faces are flat-colored. A face's color is the voxel's palette color
multiplied by the node's `color`, both taken as sRGB. Surfaces are lit by the
room's lighting ([section 7](#7-lighting)) and by node lights, as matte,
non-metallic surfaces. Faces are single-sided.

A node with `opacity` below 0.95 is drawn with alpha blending at that opacity.
At 0.95 or above it is fully opaque.

`renderSpec` makes bright colors glow:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `glowIntensity` | float | `0` | Strength of the glow, from 0 to 4. 0 turns it off. |
| `glowThresh` | float | `0.5` | Which colors glow. |

A voxel glows if any of its red, green or blue components, converted to
linear light, is at least `glowThresh`. A glowing voxel emits light of its own
color (times the node's `color`) with a strength of `2 × glowIntensity`, in
addition to being lit normally.

### 6.4 Frame animation

A `.vox` file can hold several frames ([section 8.3](#83-animation-frames)).
A node shows one frame at a time, chosen by `animSpec`:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `mode` | integer | `1` | Playback mode. See below. |
| `startFrame` | integer | `0` | First frame of the range, counting from 0. |
| `endFrame` | integer | `-1` | Last frame of the range. `-1` means the model's last frame. |
| `fps` | float | `4` | Frames per second. `0` or less means 1. |
| `pause` | integer | `0` | Extra time to hold the start frame on each pass, measured in frames. |

Clamp `startFrame` and `endFrame` to the frames the model has.

| `mode` | Name | Playback |
|---|---|---|
| 0 | off | Stays on `startFrame`. |
| 1 | loop | `startFrame` to `endFrame`, then back to `startFrame`. |
| 2 | ping-pong | `startFrame` up to `endFrame`, then back down, and so on. |
| 3 | shuffle | A random frame of the range each time, never the same twice in a row. |
| 4 | single | `startFrame` to `endFrame` once, then stays on `endFrame`. |

Playback starts on `startFrame`. For a still picture of a room, show
`startFrame`.

Markers for text, media and light are always read from the first frame of the
model, whichever frame is showing.

### 6.5 Cameras

With no `hNodeDefaultCamera`, a room is shown in its standard view: an
orthographic camera placed at `(−300, 319, −300)` and rotated by the Euler
angles `(33.75, 45, 0)`, which looks at the room diagonally from above. The
user can orbit and zoom from there.

If `hNodeDefaultCamera` names a node, the room is shown from that node
instead, with a perspective camera:

* The camera's rotation is the node's world rotation. It looks along the
  node's +Z axis.
* The camera sits at the center of the front face of the node's bounding box,
  moved about 2 units further forward so the node's own model is not in the
  picture.
* The vertical field of view, in degrees, is the node's `cameraSpec`:

| Key | Type | Default | Meaning |
|---|---|---|---|
| `fov` | float | `60` | Vertical field of view in degrees. |

A room can have several camera nodes. Only the default one is used unless a
script switches.

---

## 7. Lighting

A room is lit by one directional light and a constant ambient color, both
chosen by `lightingPreset`, plus any node lights
([section 5.7](#57-light)).

The directional light points along the direction you get by rotating the +Z
axis by the Euler angles `(pitch, yaw, 0)`, using the convention of
[section 6.1](#61-transforms). A pitch of 90 shines straight down.

| Value | Name | Light color | Intensity | Yaw | Pitch | Ambient |
|---|---|---|---|---|---|---|
| 0 | Bright | `#ffffff` | 1 | 84 | 50 | `#a8a8a8` |
| 1 | Dim | `#ffffff` | 0.5 | 84 | 50 | `#707070` |
| 2 | Dark | `#ffffff` | 0.1 | 84 | 50 | `#202020` |
| 3 | Midnight | `#000000` | 0 | 0 | 90 | `#000000` |
| 4 | Cream | `#fff6cc` | 1 | 84 | 50 | `#a8a8a8` |
| 5 | Warm Yellow | `#ffe880` | 1 | 84 | 50 | `#a8a8a8` |
| 6 | Amber | `#ffd060` | 0.5 | 84 | 50 | `#707070` |
| 7 | Candlelight | `#ff9940` | 0.4 | 45 | 30 | `#202020` |
| 8 | Cool Blue | `#c4d5ff` | 1 | 84 | 50 | `#a8a8a8` |
| 9 | Cold Blue | `#88aaff` | 1 | 84 | 50 | `#a8a8a8` |
| 10 | Steel | `#6088dd` | 0.5 | 84 | 50 | `#707070` |
| 11 | Dim Blue | `#4070cc` | 0.4 | 45 | 30 | `#202020` |
| 12 | Stark White | `#ffffff` | 1.2 | 84 | 75 | `#a8a8a8` |
| 13 | Moonlight | `#ffffff` | 0.4 | 84 | 80 | `#202020` |
| 14 | Golden Hour | `#ffb040` | 1.2 | 90 | 12 | `#a8a8a8` |
| 15 | Sunset Glow | `#ff8800` | 1.8 | 90 | 0 | `#a8a8a8` |
| 16 | Twilight | `#8844aa` | 0.5 | 90 | 5 | `#202020` |
| 17 | Forest | `#88cc66` | 0.8 | 45 | 55 | `#707070` |
| 18 | Fluorescent | `#e0ffe0` | 1.1 | 0 | 85 | `#a8a8a8` |
| 19 | Neon Red | `#ff0000` | 1.3 | 84 | 80 | `#707070` |
| 20 | Neon Orange | `#ff6600` | 1.3 | 84 | 80 | `#707070` |
| 21 | Neon Green | `#00ff00` | 1.3 | 84 | 80 | `#707070` |
| 22 | Neon Blue | `#0000ff` | 1.8 | 84 | 80 | `#707070` |
| 23 | Neon Violet | `#8800ff` | 1.8 | 84 | 80 | `#707070` |

Treat a value you don't recognize as 0. Intensity has the meaning it has for
a Unity directional light: at 1, a white surface facing the light is lit at
full brightness.

---

## 8. VOX files

Voxel models are stored in the MagicaVoxel `.vox` format, with restrictions
and a few conventions of Rooms' own. A `.vox` file in a room is either one the
app wrote, or one a user imported from another tool, stored unchanged. Both
kinds follow the rules below, and a reader should handle both.

All integers are little-endian.

### 8.1 Layout

```
bytes 0–3    "VOX "
bytes 4–7    version, int32: 150 or 200
then         the MAIN chunk
```

Every chunk has this shape:

```
4 bytes   chunk id (ASCII)
4 bytes   N = size of the chunk's content, int32
4 bytes   M = size of the chunk's children, int32
N bytes   content
M bytes   child chunks
```

The `MAIN` chunk has no content (`N` = 0), and its children are all the other
chunks, which take up the rest of the file. The app rejects a file whose
length is not exactly `20 + M`.

Chunks that matter:

| Chunk | Content |
|---|---|
| `SIZE` | Three int32: the model's size along X, Y and Z. 12 bytes. |
| `XYZI` | One int32 `count`, then `count` voxels of 4 bytes each: `x`, `y`, `z`, `colorIndex`. |
| `RGBA` | The palette: 256 entries of 4 bytes each (`r`, `g`, `b`, `a`). 1024 bytes. |
| `PACK` | One int32: the number of models. Optional, and only valid with the value 1. |

Skip every other chunk, using its `N` and `M` to find the next one. Files
imported from MagicaVoxel contain scene graph, layer and material chunks
(`nTRN`, `nGRP`, `nSHP`, `LAYR`, `MATL` and others). Rooms ignores them all:
transforms, layers and materials stored in a `.vox` file have no effect.

Files written by Rooms have version 200 and contain, in this order: one
`RGBA` chunk, then one `SIZE` and `XYZI` pair for each frame. They contain
nothing else. In imported files the `RGBA` chunk usually comes after the
models.

### 8.2 Axes

MagicaVoxel models are Z-up. Rooms is Y-up. The Y and Z axes are swapped on
the way in:

```
Rooms x = file x          Rooms size x = SIZE x
Rooms y = file z          Rooms size y = SIZE z
Rooms z = file y          Rooms size z = SIZE y
```

Everywhere else in this document, model sizes and voxel positions are in
Rooms axes. A model is at most 256 voxels along each axis.

### 8.3 Animation frames

**Each `SIZE` and `XYZI` pair is one frame of the same model.** A `SIZE` chunk
is always followed directly by its `XYZI` chunk. The first pair is frame 0,
the second is frame 1, and so on, in file order.

This is where Rooms departs most from MagicaVoxel, where several pairs mean
several separate models arranged by the scene graph. In Rooms:

* All frames must have the same size. A file whose `SIZE` chunks differ is
  invalid.
* All frames share the one palette.
* There is no per-frame timing in the file. Timing comes from the node's
  `animSpec` ([section 6.4](#64-frame-animation)), so the same model can play
  differently on different nodes.
* The `PACK` chunk, which old versions of the format used to announce several
  models, is not used for frames. A file with a `PACK` count other than 1 is
  rejected.

A model with one pair is a plain still model.

### 8.4 Palette

`colorIndex` in a voxel runs from 1 to 255. Index 0 means "no voxel" and never
appears in an `XYZI` chunk.

The `RGBA` chunk is shifted by one: **entry `i` of the chunk (counting from 0)
is the color of index `i + 1`.** The chunk's last entry is unused. Colors are
sRGB. **Alpha is ignored**: every voxel is opaque, and a node's transparency
comes only from its `opacity`.

If a file has no `RGBA` chunk, it uses the default Rooms palette:

| Index | Colors, in order |
|---|---|
| 1–8 | `#ec2535` `#ff9900` `#f0e600` `#258900` `#006d5a` `#085399` `#172498` `#5b00ce` |
| 9–16 | `#5a2c20` `#3f1c13` `#fa7171` `#ffbc3a` `#fff069` `#43eb49` `#17be6e` `#00aae4` |
| 17–24 | `#2637cc` `#7848dd` `#985433` `#b17500` `#ff9b8f` `#ffd572` `#fdff95` `#80f98c` |
| 25–32 | `#49ce6e` `#3cf1fe` `#565ce7` `#a95ce4` `#ce9a75` `#c8a44d` `#ffe0c9` `#ffe3ad` |
| 33–40 | `#fff8b9` `#baff99` `#9ff7b8` `#a9fde9` `#9492f2` `#d692f7` `#f2d9a9` `#ffd88d` |
| 41–47 | `#1f212a` `#424753` `#808a99` `#949fae` `#ccccdf` `#e6e6ef` `#ffffff` |
| 48–50 | `#fe01fe` `#01fe01` `#fefe01` (marker colors, see below) |

Files written by Rooms always start their palette with these 50 colors, add
any further colors the model uses after them, and use only indices 1 to 127.
Imported files can use any index up to 255 and any palette. When the app loads
such a file it remaps it to at most 127 colors, replacing the least used
colors with their nearest match if there are more. A reader that simply uses
the file's own palette gets the same picture in all but that rare case.

### 8.5 Marker voxels

Three colors are reserved. Voxels of these colors are **not drawn**. They mark
where something goes on the model:

| Color | Index in Rooms-written files | Marks |
|---|---|---|
| `#fe01fe` | 48 | the text rectangle |
| `#01fe01` | 49 | the media canvas rectangle |
| `#fefe01` | 50 | the light position |

Identify markers by exact color, not by index: in an imported file they can
sit at any index. Markers are read from frame 0 only. They are still not drawn
in the other frames.

Because marker voxels are not drawn, the faces of neighboring voxels that
touch them are visible, as if the marker voxels were empty.

The app turns markers into the `textOverlay`, `mediaCanvas` and `lightSpec`
values stored on the node, so a reader of room and Thing files does not need
to do this. For reference, this is how they are derived:

* **Rectangles (text and media).** Take the bounding box of all marker voxels
  of that color. It must be less than 2 voxels thick along exactly one axis
  and at least 2 voxels long along the other two; otherwise the markers are
  ignored. The rectangle's center is the center of that box, in the node's
  local space ([section 5.3](#53-models)), and its width and height are the
  box's two long dimensions. It faces outward from the model: away from the
  center along the thin axis, unless the voxels directly in front of it are
  all filled, in which case it faces the other way.
* **Light.** The light sits at the marker voxel. There should be only one; if
  there are several, the middle of their bounding box is used.

A node gets its "text overlay" and "light" flags, and its `mediaCanvas`
record, from the presence of these markers in its model.

### 8.6 From voxels to triangles

Rooms draws the outer faces of the voxels: a voxel's face is drawn when the
neighbor on that side is empty, is a marker voxel, or is outside the grid.
Adjacent faces of the same color that lie in the same plane can be merged into
larger rectangles; this changes nothing visually.

---

## 9. Versions and old files

The `version` of `room.dat` is `major.minor.revision`.

* A different **major** number means an incompatible format.
* A higher **minor** number than you know means a newer format that you can't
  rely on reading correctly.
* **Revision** changes are compatible in both directions. Unknown keys from a
  newer revision are skipped.

The current version is `1.0.3`. Older revisions differ as follows:

| Version | Difference |
|---|---|
| `1.0.0` | Both walls have the `modelName` `PREFAB:BasicWall`. The one whose `localPos.z` is greater than its `localPos.x` is the north wall, the other is the east wall. The floor is the node with `PREFAB:BasicFloor`. These nodes may lack the "wall or floor" flag and the names of [section 5.4](#54-walls-floor-and-boxes). |
| `1.0.1` and older | `hNodeOfOriginal` is not used. |
| `1.0.2` and older | The media name is stored as `mediaUrl` inside the `mediaCanvas` record, not as `mediaName` on the node. |

Old files of any version can also contain:

* `mediaCanvases`: a list of media canvas records, in place of `mediaCanvas`.
  Use the last one.
* `onClickLuaSnippet`: a one-line script. Behavior only; ignore.
* A node with no `scale` (use 1) or no `opacity` (use 1).
* Flag bit `0x00000008`, which means `physicsType` 2.
* Flag bit `0x00000100` with no `texTiling` key, which means `texTiling` 1.
* Colors written as vectors of floats ([section 3.3](#33-value-types)).

---

## 10. Reading a room, step by step

1. Open the ZIP. Ignore entries starting with `._`.
2. Parse `room.dat` as RDF and check `version`.
3. Read the room settings: background colors and `lightingPreset`.
4. Walk the tree from `root`, building each node's world transform from
   `localPos`, `localRot` and `scale` ([section 6.1](#61-transforms)).
5. For each node that passes the visibility rules
   ([section 6.2](#62-visibility)):
   * if `modelName` ends in `.vox`, load that entry, pick the frame to show,
     and build its geometry with the origin at the bottom center, skipping
     marker voxels;
   * if it is a wall, the floor or a box, build the box, with its texture if
     it has one;
   * tint with `color` and apply `opacity`;
   * add the text rectangle, the media rectangle and the light, if present.
6. Set up the directional and ambient light from the preset, and the camera.

For a Thing file, parse each `.node` entry as a node and do steps 4 and 5 with
that node as the top of the tree.

## 11. Example

A room with a floor, two walls and one voxel Thing that shows text:

```
version: "1.0.3"
bgColorOuter: "#8ba4dc"
bgColorInner: "#b1e7f9"
disableSaveWarning: false
lightingPreset: 0
musicId: ""
root: {
  hNode: "0xBEEF0001"
  name: ""
  modelName: ""
  children: {
    {
      hNode: "0x00000001"
      name: "FLOOR"
      modelName: "PREFAB:BasicFloor"
      localPos: "0, -5, 0"
      localRot: "0, 0, 0"
      localSize: "95, 5, 95"
      scale: 1
      color: "#e6e6ef"
      opacity: 1
      texName: ""
      texTiling: 0
      mediaName: ""
      flags: 32
      physicsType: 0
    }
    {
      hNode: "0x00000002"
      name: "NORTH_WALL"
      modelName: "PREFAB:BasicWallNorth"
      localPos: "2.5, -5, 50"
      localRot: "0, 0, 0"
      localSize: "100, 75, 5"
      scale: 1
      color: "#ffffff"
      opacity: 1
      texName: "wallpaper.png"
      texTiling: 2
      mediaName: ""
      flags: 32
      physicsType: 0
    }
    {
      hNode: "0x00000003"
      name: "EAST_WALL"
      modelName: "PREFAB:BasicWallEast"
      localPos: "50, -5, 2.5"
      localRot: "0, 0, 0"
      localSize: "100, 75, 5"
      scale: 1
      color: "#ffffff"
      opacity: 1
      texName: ""
      texTiling: 0
      mediaName: ""
      flags: 32
      physicsType: 0
    }
    {
      hNode: "0x0000002A"
      name: "Sign"
      modelName: "k3Jx0aQm9ZpL2vTb.vox"
      localPos: "-10, 0, 12.5"
      localRot: "0, 135, 0"
      localSize: "16, 12, 2"
      scale: 1.5
      color: "#ffffff"
      opacity: 1
      texName: ""
      texTiling: 0
      mediaName: ""
      flags: 32784
      physicsType: 0
      script: ""
      hNodeOfOriginal: "0x00000000"
      creatorUname: "bruno"
      textOverlay: {
        text: "Hello\u000Aworld"
        align: 0
        fontSize: 40
        localPos: "0, 6, -1"
        localRot: "0, 0, 0"
        localScale: "14, 10, 0"
        color: "#1f212a"
      }
      renderSpec: {
        glowThresh: 0.5
        glowIntensity: 0
      }
      animSpec: {
        mode: 1
        startFrame: 0
        endFrame: -1
        fps: 4
        pause: 0
      }
    }
  }
}
```

The sign's flags, 32784, are `0x8010`: text overlay and text auto-size. Its
model is 16 × 12 × 2 voxels, drawn at 1.5 times its size, standing on the
floor and turned 135 degrees about the vertical axis.
