## Compiling

fwupd uses the [Meson build system](http://mesonbuild.com/) for compilation.
All building is done in a temporary directory, and autotools is not required.

### Install build dependencies
Build dependencies are documented in `./contrib/ci/dependencies.xml`.  A helper script to list them for distros is available in `./contrib/ci/generate_dependencies.py`.  You can pass that into various package managers for installation then.

Fox example you can install dependencies using something like this:
```
./contrib/ci/generate_dependencies.py -o ubuntu | sudo xargs apt install -y
```

### Generate the build script
Any missing build time dependencies will be mentioned while running:

`# meson`.

On Debian and Ubuntu distributions you may find that a majority of the dependencies can be resolved by using the command 

`# apt build-dep fwupd`

#### project requires >=0.47.0 of meson
No additional options are needed.

 `# meson build`

#### Compilation options
The default compilation options are documented in `meson_options.txt` in the root of the build tree.
If you would like to override any option. you can do so when generating the build rules.
For example to disable the *DELL* plugin on meson 0.44.0+ you would run meson like this:
        
`# meson build -Dplugin_dell=false`

#### Linker options
It is known that using `-Wl,-Bsymbolic-functions` will cause runtime failures.  Be sure to remove this from your `LDFLAGS` before compiling.  See https://github.com/hughsie/fwupd/issues/1077 for an example.

### Compile using ninja
Compilation is executed by one command:
        
`# ninja -C build`
        
### Install using `ninja`
        
`# sudo ninja -C build install`

### Refresh linker cache

` # sudo ldconfig`

### Configure dbus to let daemon start

By default everything is placed into `/usr/local` and most systems won't know how to manage dbus services from `/usr/local`.

Create `/etc/dbus-1/system-local.conf` with following contents:
```
<busconfig>
    <includedir>/usr/local/etc/dbus-1/system.d</includedir>
</busconfig>
```
Reload dbus daemon
```
# systemctl reload dbus.service
```

## Runtime dependencies
Some plugins have additional runtime dependencies.  Notable:
* UEFI plugin requires `udisks2` for some disk configurations
* Modem manager plugin requires `modemmanager` to be useful

## Distribution packages
Scripts for generating distribution packages are available in the [contrib](https://github.com/hughsie/fwupd/tree/master/contrib) for popular distributions.