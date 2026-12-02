# Contribution guidelines

Thank you for considering contributing to the GNOME user documentation!

These guidelines are meant for new contributors, regardless of their level
of proficiency; following them allows the GNOME documentation team to more
effectively evaluate your contribution, and provide prompt feedback to you.
Additionally, by following these guidelines you clearly communicate that you
respect the time and effort that the people writing documentation put into
managing the project.

Please, do not use the project's issue tracker for support questions. If you
have questions on the user documentation, you can use:

- [Docs room on Matrix](https://matrix.to/#/#docs:gnome.org)
- [`documentation` tag on GNOME's Discourse](https://discourse.gnome.org/tags/documentation)

The [issue tracker](https://gitlab.gnome.org/GNOME/gnome-user-docs/-/work_items)
is meant to be used for actionable issues only.

## Prerequisites

In order to contribute to the GNOME user documentation project, you should
follow the same rules as with every other GNOME project, as presented on
the [GNOME Handbook](https://handbook.gnome.org):

- [Code of Conduct](https://conduct.gnome.org/)
- [Issue tracking](https://handbook.gnome.org/issues.html)
- [Development](https://handbook.gnome.org/development.html)

## Documentation format & tools

The gnome-user-docs guides are written in the
[Mallard](https://teams.pages.gitlab.gnome.org/documentation/projectmallard.org/index.html)
format.

They can be previewed using the [yelp](https://teams.pages.gitlab.gnome.org/documentation/yelp.io/index.html)
help viewer:

```bash
yelp --editor-mode gnome-help/C/index.page
yelp --editor-mode system-admin-guide/C/index.page
```

Use [yelp-tools](https://teams.pages.gitlab.gnome.org/documentation/yelp.io/tools/index.html)
to create, manage, check and build Mallard documentation.

For more information, see the following Documentation Team's resources:

- [Documentation Team: Contributing](https://gitlab.gnome.org/Teams/documentation/general/-/wikis/home/Contributing)
- [Documentation Team: Writing in Mallard](https://gitlab.gnome.org/Teams/documentation/general/-/wikis/home/Contributing/Writing-in-Mallard)

### Validation

Before submitting your changes to Mallard XML pages, make sure you validate
them. To do so, you need to have the RELAX NG schemas for Mallard installed on
your system. For validation, run `yelp-check validate`, for example:

```bash
yelp-check validate gnome-help/C
```

Note that `yelp-check` reads a guide-specific configuration (`.yelp-tools.cfg`)
from the guide directory. Pass the guide directory, not a file glob, so that
`yelp-check` finds the configuration.

To run the additional style checks, use `meson test -C _build --suite style`, or
run a single check with `yelp-check`, for example:

```bash
yelp-check gnome-desc gnome-help/C
```

Or:

```bash
yelp-check sysadmin-desc system-admin-guide/C
```

To download and register all available Mallard schemas for your local user in
case you do not have them already installed, you can use the helper script:

```bash
./build-aux/install-mallard-schemas.sh
```

To download and register a specific schema which may not be packaged for your
distribution, for example, `ui-1.0.rng`, run:

```bash
./build-aux/install-mallard-schemas.sh ui/1.0
```

For more options, run:

```bash
./build-aux/install-mallard-schemas.sh --help
```

To install the schema manually:

```bash
mkdir -p ~/.local/share/xml/mallard/ui/1.0
mkdir -p ~/.local/share/xml/catalogs
wget -O ~/.local/share/xml/mallard/ui/1.0/ui-1.0.rng \
  https://teams.pages.gitlab.gnome.org/documentation/projectmallard.org/ui/1.0/ui-1.0.rng
xmlcatalog --noout --create ~/.local/share/xml/catalogs/user-catalog.xml
xmlcatalog --noout --add "rewriteURI" \
  "http://projectmallard.org/ui/1.0/" \
  "file://$HOME/.local/share/xml/mallard/ui/1.0/" \
  ~/.local/share/xml/catalogs/user-catalog.xml
xmlcatalog --noout --add "nextCatalog" "/etc/xml/catalog" "" ~/.local/share/xml/catalogs/user-catalog.xml
export XML_CATALOG_FILES="$HOME/.local/share/xml/catalogs/user-catalog.xml"
# Alternatively, set the environment variable permanently:
echo 'export XML_CATALOG_FILES="$HOME/.local/share/xml/catalogs/user-catalog.xml"' >> ~/.bashrc
```

To install the schema system-wide:

```bash
wget https://teams.pages.gitlab.gnome.org/documentation/projectmallard.org/ui/1.0/ui-1.0.rng
sudo mkdir -p /usr/share/xml/mallard/ui/1.0/
cp ui-1.0.rng /usr/share/xml/mallard/ui/1.0/
sudo xmlcatalog --noout --add "rewriteURI" \
  "http://projectmallard.org/ui/1.0/" \
  "/usr/share/xml/mallard/ui/1.0/" /etc/xml/catalog
```

## Directory structure

Please respect the directory structure:

- `<guidename>/<locale>/<pagename>.page`
- `<guidename>/<locale>/figures/`

`C` is the default locale with the US English content.

In some cases, it may make sense to nest things one level deeper. However,
do not nest things less deep.

## Translations

You can contribute translations by submitting them through the
[Damned Lies translation platform](https://l10n.gnome.org/module/gnome-user-docs/).
