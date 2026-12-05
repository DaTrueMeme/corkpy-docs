---
icon: lucide/shield
---

# Collision

The collision system has three layers: **colliders** attached to nodes, the **`CollisionWorld`** that finds overlaps,
and higher-level movers built on it ([`CharacterController`](character-controller.md), [`RigidBody`](rigidbody.md),
[ray casting](raycasting.md)).

```python
from corkpy.collision import Collider, CollisionWorld

crate = Node("crate", Transform(position=(0, 0.5, 0)), parts=parts,
             collider=Collider.box((1, 1, 1)))
scene.add(crate)                      # attaches to root AND registers with scene.collision
```

!!! warning "A collider does nothing until it is registered"

    `scene.add(node)` registers it for you. If you used `scene.root.add(node)`, call `scene.collision.add(node)`.
    **Static colliders are baked at registration**, so position the node first.

## Colliders

```python
Collider(shape, layer=1, mask=ALL_LAYERS, static=True, enabled=True)
```

Use the shortcut constructors:

| Constructor | Shape |
| --- | --- |
| `Collider.sphere(radius=0.5)` | Sphere |
| `Collider.box(size=(1, 1, 1))` | Box with full extents `(x, y, z)` (or a number for a cube) |
| `Collider.capsule(radius=0.5, height=2.0)` | Capsule along local **Y**; `height` is the **total** height including both caps |
| `Collider.mesh(parts)` | Exact triangles of a model or primitive |

All accept `layer`, `mask`, `static` and `enabled` as keywords.

Primitive shapes are **centred on their node's origin** and follow its transform, including scale. To offset or rotate a
collider relative to an object, put it on an **invisible child node**:

```python
car.add(Node("hitbox", Transform(position=(0, 0.7, 0)), collider=Collider.box((2, 1.4, 4.4))))
```

Non-uniform scale: a sphere grows by its largest axis scale; a capsule's radius uses the larger of X/Z scale and its
length uses Y scale; a box scales per axis.

### `static`

| Value | Meaning |
| --- | --- |
| `static=True` (default) | Never moves after being added. Baked into the broadphase grid: fastest. To move one, call `scene.collision.refresh(node)` |
| `static=False` | Re-read every frame by `collision.update()`. Use for anything that moves |

### Layers and masks

Both are bitfields. `A` and `B` can collide only if `(A.layer & B.mask) and (B.layer & A.mask)`.

```python
PLAYER, ENEMY, WORLD, TRIGGER = 1, 2, 4, 8

player.collider = Collider.capsule(0.4, 1.8, layer=PLAYER, mask=WORLD | ENEMY, static=False)
```

`enabled = False` switches a collider off at runtime without removing it. `ALL_LAYERS` is `0xFFFFFFFF`.

### Mesh

`Collider.mesh(parts)` builds a **bounding-volume hierarchy** over the triangles once per model; 100 trees share one BVH,
and each instance only contributes its world matrix. Queries are vectorised numpy.

!!! note "Mesh colliders are static targets"

    Other shapes can hit a mesh collider, but a mesh is never the thing being moved or resolved: there is **no
    mesh-vs-mesh**. Queries (`world.query(node)`) must come from a sphere, box or capsule. Degenerate triangles are dropped.

## CollisionWorld

```python
world = scene.collision                       # a Scene creates one for you
world = CollisionWorld(cell_size=8.0)         # or make your own
```

`cell_size` is the broadphase grid cell edge: about **2 to 4×** the size of a typical object works well.

| Method | Description |
| --- | --- |
| `add(node, recursive=True)` | Register a node and every descendant that has a collider |
| `remove(node, recursive=True)` | Unregister |
| `refresh(node)` | Re-bake after moving a static collider or flipping `static` |
| `update()` | Refresh every non-static collider from its node. **Call once per frame after moving things** |
| `sync(node)` | Re-read one node's pose now (cheaper than `update()` when only a few things moved) |
| `query(node)` | `list[Contact]` for everything the node's collider overlaps, deepest first |
| `overlaps(node)` | `True` if `query` finds anything |
| `resolve(node, move=None, iterations=8, skin=1e-4)` | Push `move` (default: the node) out of what it overlaps; returns the contacts found before pushing |

### Contacts

```python
@dataclass
class Contact:
    node      # the node that was queried
    other     # what it touches
    normal    # unit vector pointing from `other` toward `node`
    depth     # move `node` along `normal` by this much to separate
    push      # property: normal * depth
```

```python
for c in world.query(player):
    if c.other.name == "lava":
        hurt(player)
```

Nodes that are an ancestor or descendant of each other never collide (an object ignores its own hitbox).

### Simple push-out

```python
player.transform.position += velocity * dt
scene.collision.resolve(player)               # slides along walls
scene.collision.resolve(hitbox, move=car)     # hitbox is a child; move the whole car
```

`resolve` is a **raw push-out**: no gravity, ground, slopes or stairs. For a walking character use
[`CharacterController`](character-controller.md).

## Cost model

- Static colliders live in a uniform 3D hash grid and are never touched per frame. Huge colliders (spanning more than
  512 cells) skip the grid and are tested every query.
- Non-static colliders are rows in two numpy arrays (their AABBs): one vectorised test per query finds the few that
  overlap before any exact test. With 8 or fewer, a plain loop is used.
- The exact narrow phase is analytic for sphere, capsule and box, and vectorised over candidate triangles for meshes.

!!! tip "Performance"

    Keep moving colliders few and simple (capsules and boxes), put detail in static mesh colliders, and set
    `layer` / `mask` so things only test what they need to.
