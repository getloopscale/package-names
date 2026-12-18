# package-names

Placeholder versions for LoopScale package names whose real package is not published yet.
Each version says what the name will hold and points to the package you can install today.

| Directory | Registry | Package |
| --- | --- | --- |
| `npm/loopcontext` | npm | `loopcontext` |
| `npm/loopmcp` | npm | `loopmcp` |
| `npm/loopstore` | npm | `loopstore` |
| `npm/looptrace` | npm | `looptrace` |
| `pypi/loopcontext` | PyPI | `loopcontext` |
| `pypi/loopmem` | PyPI | `loopmem` |
| `pypi/looprag` | PyPI | `looprag` |
| `pypi/loopscale` | PyPI | `loopscale` |
| `crates/loopscale` | crates.io | `loopscale` |

When the real package ships from its own repository, its directory is removed from here.

## Publishing

`.github/workflows/publish.yml` runs on every push to `main` and publishes each version the
registry does not have yet. It uses trusted publishing (OIDC) on all three registries, so the
repository holds no registry token. Nothing is published from a developer machine.

To change a placeholder, bump its version, merge to `develop`, and release `develop` to `main`.
