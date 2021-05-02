
Its a meson project so, [meson](https://github.com/mesonbuild/meson), [ninja](https://github.com/ninja-build/ninja) must be installed. To install these consult with your distro's package manager. `meson` creates build files for ninja that to be processed further. 

download pipewire-version.tar.xz from [release](https://gitlab.freedesktop.org/pipewire/pipewire/-/releases) or clone from git to use `master` branch.

If you want to use `master` branch of PW, **(Remember `master` branch may have full of bugs, I don't recommend it)** 

`git clone --depth 1 --branch master https://gitlab.com/pipwire/pipwire.git` for fast cloning  

untar the file and cd into that directory  

before building check first, whether all dependencies are installed.  
to check that give `meson setup build`, it warns all missing dependencies and create a building environment for the project by creating `build/`.  

Now change Project build related options,   
installation dirctory, udevdir, systemd dir,  
enabling,disabling some options...

to do that, from current directory, give

`meson configure build -D attribute1=value1 -D attribute2=value2 ....`

**For more details on configuration Options and building instruection see [here](https://www.linuxfromscratch.org/blfs/view/svn/multimedia/pipewire.html)**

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




#### If you are building use to  release, for a 15 days span, you may usually know what binaryies,files made after a building.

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
7. VOILLA...!! We have done. No need to stage or commit. Just observe what is changed, deleted, New files Everything
    you can determine from `git status && git status | grep deleted` and inspect all output thorowlly.
8. Now determine for New files(New release), at where they should go (some goes to *.install, *.links and etc).
9. How to handle files If one are deleted,modified,their dirs has been changed.

that's it.

#### What Configuration of the main PW project has been removed/modified/new from the previous release ?

There are lots of options to configure pipewire default behaviour of building, ie. enable/disable support of a feature, changing installation dirs,
some compilation option, some project test option and etc. You may manually find it out what is changed and what are the new options, but it takes
lot of time. You can do the followings to view quickly what has been changed since last update.

1. from the old release's woking dir, do, `meson setup build` and then do `meson configure -C build 2>&1 >> OldRelease.config` and stop here.
2. for the new release do the same, your redirect file name should be *NewRelease.config*   
3. Now diff `diff /path/to/{OldRelease.config,NewRelease.config}`
4. You can clearly find out what has been changed since last release.





### Now come to some debian Project Related Guides.



While building you may find at the very last moment An error occured and building failed due to some `symbols` mismatch.

**What is it ?**

If there is a file, named ${subPackageNameUnderControl}.symbols, Its content will be matched with another `symbol` file under `DEBIAN/` which
is under related **subProject** directory **After building the project**. If `diff` of both file not `null` then there is a mismatch
(deleted/modified/New). And finally building process terminate with error generating a `patch` to `STDOUT`.

**How to solve it?**

Generally you need to `diff` of both file, Inspect what has been modifed. If you thinks you can figure it out from where extra symbols comes,
deleted symbols or modified symbols, you can manually correct that file. Or ** Just copy the file from `DEBIAN` dir under related subProject to
the parent's parent dir ie. the same location where original ${subPackageNameUnderControl}.symbols is located with the same name.

thats it.

**For more information Read - [here](https://wiki.kubuntu.org/stefanlsd/dpkg-gensymbols).**

### There is another error If you are building the whole project with preinstalled pipewire.

If you find the following error at the very last moment of building.

<pre>
dpkg-shlibdeps: error: no dependency information found for /usr/lib/x86_64-linux-gnu/pipewire-0.3/jack/libjack.so.0 (used by debian/pipewire-tests/usr/libexec/installed-tests/pipewire-0.3/examples/jack/video-dsp-play)
</pre>


then backup `/usr/lib/x86_64-linux-gnu/pipewire-0.3/jack/libjack.so.0` this file and delete it. then rebuild again but with `-nc` option with `dpkg-buildpackage` to not to compile the main project again.

**don't forget to replace your backuped file at the same location and do a `# ldconfig`**














