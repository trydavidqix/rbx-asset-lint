# rbx-asset-lint

Check your meshes and textures against Roblox's documented limits before you import them.

Studio tells you about a problem one import at a time. This tool reads `.fbx`, `.glb` and image files directly,
without Blender or Studio, so it can check a whole folder on your machine, in a pre-commit hook or in CI.

```console
$ rbx-asset-lint assets/
assets/crate.fbx: error RBX103 [Crate] uses 2 materials, only 1 is allowed
assets/rock_roughness.png: warning RBX402 [rock_roughness] has 3 channels, a single grayscale channel is expected
assets/sign.glb: warning RBX106 [Sign] 4 open edges, the mesh has holes
4 files checked: 1 error, 2 warnings
```

It is plain Python 3.9 or later, with no dependencies.

## Install

```console
pip install rbx-asset-lint
```

## Use

```console
rbx-asset-lint PATH...                 # files, or folders to search
rbx-asset-lint --strict PATH...        # fail on warnings too
rbx-asset-lint --format sarif PATH...  # text, json, github or sarif
rbx-asset-lint --list-rules
```

Exit codes: `0` no error found, `1` errors found (or warnings, with `--strict`), `2` wrong usage or configuration.

### GitHub Actions

```yaml
- uses: actions/checkout@v7
  with:
    lfs: true  # if your assets are stored with Git LFS
- uses: JeuneBlavan/rbx-asset-lint@v0.3.0
  with:
    paths: assets
```

Findings appear as annotations on the pull request.

### pre-commit

```yaml
repos:
  - repo: https://github.com/JeuneBlavan/rbx-asset-lint
    rev: v0.3.0
    hooks:
      - id: rbx-asset-lint
```

## Rules

Each rule comes from the Roblox documentation for [models][spec] and [textures][tex].

| Rule | Default | Checks that |
|---|---|---|
| RBX001 unreadable-file | error | the file can be read, and is not a Git LFS pointer |
| RBX101 too-many-triangles | warning | a mesh has at most 20,000 triangles |
| RBX102 ngon | warning | faces have 3 or 4 sides |
| RBX103 multiple-materials | error | an FBX mesh uses one material |
| [RBX104 multiple-uv-sets](docs/rules/RBX104.md) | error | a mesh has one UV set |
| RBX105 uv-out-of-range | warning | UVs stay between 0 and 1 |
| RBX106 open-edges | warning | a mesh is watertight |
| RBX107 zero-thickness | warning | a mesh is not flat |
| RBX201 too-many-influences | error | a vertex follows at most 4 bones |
| RBX202 root-influence | warning | the root bone does not deform vertices |
| RBX301 multiple-animations | warning | a file holds one animation |
| RBX401 texture-too-large | warning | a texture is at most 4096 x 4096 pixels |
| RBX402 pbr-map-channels | warning | `*_roughness` and `*_metalness` images are grayscale |

RBX101 and RBX301 are warnings because the Studio Importer accepts these files. It keeps the full mesh, and reduces it
to 20,000 triangles when rendering. In a GLB, each primitive becomes [its own MeshPart][importer], so RBX101 counts the
triangles of each primitive, and several materials are fine.

Texture rules also apply to images embedded in models. RBX401 is a warning because Roblox imports images up to 8k, and
[renders them at 4096 x 4096 at most][4k]. The texture page also gives 1024 x 1024 as a maximum in one place; RBX401
does not use it.

[spec]: https://create.roblox.com/docs/art/modeling/specifications
[importer]: https://create.roblox.com/docs/studio/importer
[tex]: https://create.roblox.com/docs/art/modeling/texture-specifications
[4k]: https://devforum.roblox.com/t/4k-texture-rendering/4316229

## Configure

Put a `rbx-asset-lint.json` where you run the command, or pass `--config`:

```json
{
  "max_triangles": 4000,
  "rules": { "RBX101": "error", "RBX105": "off" },
  "exclude": ["backup/*", "*/source/*"]
}
```

- `max_triangles`: a lower budget, such as 4,000 for accessories. Set RBX101 to `error` to enforce it.
- `rules`: `error`, `warning` or `off` for each rule.
- `exclude`: patterns relative to the configuration file. `*` also matches `/`.

An unknown key or rule is an error, so a typo never disables a check.

## Limits

- ASCII FBX, `.gltf`, `.obj` and compressed glTF (Draco, meshopt) are not supported.
- RBX107 only finds meshes that are flat along the X, Y or Z axis.
- Avatar bodies and layered clothing have more requirements than this tool checks. Use Roblox's own validation for
  them.
- A clean report does not guarantee that Roblox accepts the asset. Moderation and account limits are separate.

## Contributing

See [CONTRIBUTING.md](https://github.com/JeuneBlavan/rbx-asset-lint/blob/main/CONTRIBUTING.md).
Adding a rule takes one function and one test.

This project is not affiliated with or endorsed by Roblox Corporation. MIT license.
