# Zenit

__Zenit__ is a compositor for X11.

Zenit is included as the default compositor for GNU Operating System / H-Linux.

---

### FEATURES

* Code modernization
* Deprecated, redundant and orphan code cleanups
* XDG-independent configurations
* Targeted build (Openbox)

---

### DEPENDENCIES

You should already have the usual development tools installed on your system (gcc, python, meson, ninja, git, etc.), but you will still need:

* `libx11`
* `libxcb`
* `xorgproto`
* `xcb-util`
* `xcb-util-image`
* `xcb-util-renderutil`
* `pixman`
* `libconfig` (>= 1.7)
* `dbus` (optional, disable with the `-Ddbus=false` meson configure flag)
* `libglvnd` (provides libGL and libEGL) (optional, disable with the `-Dopengl=false` meson configure flag)
* `libepoxy` (optional, disable with the `-Dopengl=false` meson configure flag)
* `pcre2` (optional, disable with the `-Dregex=false` meson configure flag)
* `libev`
* `uthash`

To build the documents, you need `asciidoctor`.

### BUILD

```bash
> meson setup build

> ninja -C build
```

The newly built binary can be found in `build/src`

Note: If you have libraries and/or headers installed at non-default location (eg. `/usr/local/`), you should tell meson since it does not look for dependencies there by default.

You can do that by setting the `CPPFLAGS` and `LDFLAGS` environment variables when running `meson`. Like this:

```bash
> LDFLAGS="-L/path/to/libraries" CPPFLAGS="-I/path/to/headers" meson setup build
```

---

### INSTALL

``` bash
> ninja -C build install
```

Default install prefix is `/usr/local`, you can change it with `meson configure -Dprefix=<path> build`

---

## LICENSE

Zenit is free software, made available under the [MIT](LICENSES/MIT) and [MPL-2.0](LICENSES/MPL-2.0) software
licenses.

For more information please see the individual source files for details.

---

### MAINTAINER

Chris McGimpsey-Jones (2026)

chrisjones.unixmen@gmail.com
