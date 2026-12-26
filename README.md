# horus-reserved-names

Placeholder packages that reserve PyPI names for [Horus](https://pypi.org/project/horus-runtime/) plugins that
are not published yet. They implement nothing and warn when imported.

- `horus-resource-monitor` (older releases of other Horus packages mentioned
  this name in an optional extra)
- `horus-ssh`
- `horus-terraform`

In the meantime, use [horus-runtime](https://pypi.org/project/horus-runtime/).

## Publishing

Run the `Publish` workflow by hand. It uses PyPI trusted publishing, with one
GitHub environment per package (`pypi-<package>`), because PyPI does not accept
two pending publishers with the same repository, workflow and environment.

When a real plugin is ready to publish, add its own repository as a trusted
publisher of the PyPI project, release a version above `0.0.1`, and remove the
package from this repository.
