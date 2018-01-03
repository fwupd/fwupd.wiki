## Compiling

fwupd uses the [Meson build system](http://mesonbuild.com/) for compilation.
All building is done in a temporary directory, and autotools is not required.

### Create the build directory
`# mkdir -p build; pushd build`
### Generate the build script
This is done relative to the location of `meson.build`.  Any missing dependencies will be mentioned while running `meson`.

#### Meson 0.43.0 and less
By default meson < 0.44.0 places `/etc` and `/var` under the prefix, which works incorrectly with fwupd.
You will need to build setting *sysconfdir* and *localstatedir* manually.

`# meson --sysconfdir=/etc --localstatedir=/var ..`

#### Meson 0.44.0 and later
No additional options are needed.

 `# meson ..`

#### Compilation options
The default compilation options are documented in `meson_options.txt` in the root of the build tree.
If you would like to override any option. you can do so when generating the build rules.
For example to disable the *DELL* plugin on meson 0.44.0+ you would run meson like this:
        
`# meson -Dplugin_dell=false ..`
        
### Compile using ninja
Compilation is executed by one command:
        
`# ninja `
        
### Install using `ninja`
        
`# sudo ninja install`

## Distribution packages
Scripts for generating distribution packages are available in the [contrib](https://github.com/hughsie/fwupd/tree/master/contrib) for popular distributions.