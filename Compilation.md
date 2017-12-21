## Compiling

fwupd uses the [Meson build system](http://mesonbuild.com/) for compilation.
All building is done in a temporary directory, and autotools is not required.

### Create the build directory
`# mkdir -p build; pushd build`
### Generate the build script
This is done relative to the location of `meson.build`.  Any missing dependencies will be mentioned while running `meson`.

By default meson places `/etc` and `/var` under the prefix, which works incorrectly with fwupd.
Unless you have a version of meson with the fix for https://github.com/mesonbuild/meson/issues/1637 you will need to build setting *sysconfdir* and *localstatedir* manually.

`# meson --sysconfdir=/etc --localstatedir=/var ..`

The default compilation options are documented in `meson_options.txt` in the root of the build tree.
If you would like to override any option. you can do so when generating the build rules.
For example to disable the *DELL* plugin you would run meson like this:
        
`# meson --sysconfdir=/etc --localstatedir=/var -Dplugin_dell=false ..`
        
### Compile using ninja
Compilation is executed by one command:
        
`# ninja `
        
### Install using `ninja`
        
`# sudo ninja install`

## Distribution packages
Scripts for generating distribution packages are available in the [contrib](https://github.com/hughsie/fwupd/tree/master/contrib) for popular distributions.