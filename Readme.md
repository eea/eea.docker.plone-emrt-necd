# EMRT NECD Plone Image

[![Docker]( https://dockerbuildbadges.quelltext.eu/status.svg?organization=eeacms&repository=plone-emrt-necd)](https://hub.docker.com/r/eeacms/plone-emrt-necd/builds)

## Installation and usage

This image extends [`plone/plone-backend`](https://6.docs.plone.org/install/containers/images/backend.html#extending-from-this-image) (version set by `PLONE_VERSION` in the `Dockerfile`) and installs during the build:

- the packages in `requirements.txt`, at the versions pinned in `constraints.txt`:
  `emrt.necd.content`, `emrt.necd.theme` and `collective.deletepermission`;
- `plone.formwidget.multifile` from the fork at https://github.com/david-batranu/plone.formwidget.multifile, pinned to a commit in `requirements.txt`.

Each build also applies Debian security updates.

See [EMRT NECD Orchestration](https://github.com/eea/eea.docker.www-emrt-necd) for deployment usage.
