
Its a meson project so, meson, ninja must be installed.

meson hands over ninja to further compile process and ninja hands over make to further process

download pipewire-version.tar.xz from release or clone from git.

In case of clone 

`git clone --depth 1 --branch master https://gitlab.com/pipwire/pipwire.git` for fast cloning

untar the file and cd into that directory

first check before building, whether all dependencies are installed.
to check that give `meson setup build`, it warns all missing dependencies and create a building environment for the project.

Now change Project build related options, 
installation dirctory, udevdir, systemd dir,
enabling,disabling some options...

to do that, from current directory, give

`meson configure build -D attribute=value`

repeate above to change options, multiple times.

for example goto pipewire/debian/rules [we will link it mentioning line number] file of this repo, see section dh_autobuilds
it will be save under meson_options on working dir


after setting all options, we need to build it now.

give `meson compile -C build`  - this version may not support. generally it is may be(>= 0.57) of meson
in this version `meson compile` pass all arguments after `compile` option to ninja for further build, we can manually do it,

`ninja -C build`

Its time to check if everything is ok, to test ninja build process give

`ninja test -C build` or `meson test -C build`

If Everything goes well upto now, its time to install the project into a fake root dir.

you may set `DESTDIR` Environment variable to tell meson where to initially install the program.
If you build it for any distribution,or any research purpose, set this Env. Variable is important as you need to package for redestribute it.
If you build it for your own system you may go direct install in this case `DESTDIR` variable no need to set.

though If you build for your own system, If you know how to package for your system, I recommend you make a package, because If we Install with our
package manager, Our PM will be monitor and maintain whole system's consistency.

to install, give
`DESTDIR="/YOUR/FULLPATH" meson install -C build` if you are directly installing,
`meson install -C build` is enough for that purpose.




If you are building use to  release, for a 15 days span, you may usually know what binaryies,files made after a building.

But for a new relase, After building, may generate other new binaries,files. may delete binaris files, may change location. So 
the question is how to figure it out, Its not simple manually because the initial install destination  generally `DISTDIR` tree is huge,
may have thousands of file right?

The easiest way you can go with `git` local repo. Git is a varsatile VCS system to handle this situation. How ? trust me I am going to 
walking throught some steps to do it.


1. first build the same way as i mentioned above a just old release. After isntalling to `DESTDIR` stop here.
2. build the current release and install it to another `DESTDIR`
3. create a empty local  git repo.
4. copy old release's `DESTDIR` to that git repo,cd into repo, and make them stage and commit initally.
5. Now delete the Old release's `DESTDIR` from the repo with `rm -rf $DESTDIR`
6. Copy New release's `DESTDIR` to the git repo, and rename the `DESTDIR` as the same as the Old release's `DESTDIR`
7. VOILLA...!! We have done. No need to stage or commit. Just observe what is changed, deleted, New files Everything you can determine from `git status`.
8. Now determine for New files(New release), at where they should go
9. How to handle files If one are deleted,modified,their dirs has been changed.

that's it.















