# math3d

Dependency-free 3D math and a smooth orbit camera for Blood 0.0.24.

## Quick start

For a Git dependency, use the repository URL and a commit hash in your
application's `package.blood` dependency list.

```blood
Dep { name: "math3d", source: .Git { url: "<repository-url>", rev: "<commit>" } }
```

For local development with sibling folders `example` and `blood-math3d`,
move the library's `toolchain` field to the shared root's `workspace.blood`.
Blood only accepts this field at the root.

```blood
Workspace { toolchain: "0.0.24", members: ["example", "blood-math3d"] }
```

Use this entry in the application's `deps` list for that workspace.

```blood
Dep { name: "math3d", source: .Path { path: "../blood-math3d" } }
```

This example frames a 6 × 4 rectangle and casts a ray through the viewport center.

```blood
namespace example

test "center_ray" {
    let camera = math3d.Rig.new(math3d.CameraConfig {
        fov_deg: 45.0
        home_width: 6.0
        home_height: 4.0
    })
    camera.resize(1200.0, 800.0)
    camera.arrive()
    let ray = camera.ray(600.0, 400.0)
    assert(ray.dir.z < -0.999)
}
```

## Camera controls

- Use `CameraConfig {}` for defaults. Set `home_target`, `home_yaw` and
  `home_pitch` to orient the home rectangle parallel to the image plane.
  Resizing or changing top and bottom pixel insets refits the rectangle while
  at home. The maximum distance can limit how much fits.
- Supply finite values, positive home dimensions and a vertical FOV between
  0 and 180 degrees, exclusive. The constructor checks that the home pose
  lies within bounds, pitch stays strictly between ±π/2, and
  `0 < near <= min_distance <= max_distance <= far` with distinct clip planes.
- Call `orbit(yaw, pitch)` with radian deltas, `pan(dx, dy)` with pixel drag
  deltas, or `zoom(factor, x, y)` with a positive distance multiplier. A factor
  below one moves closer. Zoom anchors the cursor on the target plane until
  the target reaches a bound. Screen coordinates start at the top left.
- Use `focus(state)` for an absolute destination or `home()` to resume fitting.
  Call `update(dt)` each frame with elapsed seconds. It returns true when the
  matrices change or refresh. Use `arrive()` for an immediate transition.
- Read `view_proj_zo` or `view_proj_no` after updating. Use `project(point)`
  for points in front of the camera and `ray(x, y)` for picking.

## Math conventions

Coordinates are right-handed with +Y up. The camera looks along local −Z.
Matrices are column-major and act on column vectors. `mat4_mul(a, b)` applies
`b` first. Perspective and orthographic builders use positive near and far
distances. The `_zo` suffix selects [0, 1] clip-space depth after division
by w (Metal and WebGPU), while `_no` selects [−1, 1] (OpenGL).

`Vec3`, `Vec4` and `Mat4` use C layout and occupy 12, 16 and 64 bytes.
Match alignment and stride when uploading buffers. For arrays of packed
triples use Metal `packed_float3` or pad to 16 bytes for Metal `float3`
and WGSL `vec3<f32>` arrays.

`ray_hit_aabb` and `ray_hit_local_aabb` return the first nonnegative ray
parameter, zero inside the box and −1 on a miss. With a unit direction the
parameter is world distance. Local boxes support translation, yaw and
positive uniform scale.

## Verification

```sh
blood check
blood test
blood lint
```

Released under the [MIT license](LICENSE).
