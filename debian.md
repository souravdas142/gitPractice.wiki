<pre>
pw-project-root/    ----------------- LEVEL0
│										
├── pipewire_0.3.26.orig.tar.gz	      (AT THIS LEVEL,All out comes after building
├── pipewire_0.3.26-3.debian.tar.xz      Will be saved)
│										
└── pipewire-0.3.26    ---------------- LEVEL1
    │
    ├── pipewire_source_files-3      (YOUR BUILDING HOME DIR, FROM HERE ALL BUILDING
    ├── pipewire_source_files-2      RELATED COMMANDS WILL BE RUN)
    ├── pipewire_source_files-1		
    │
    └── debian    ------------------- LEVEL2
        │   
        ├── upstream
        │   └── y
        ├── trigger
        ├── test
        │   └── x
        ├── *.symbols
        ├── source
        │   └── z
        ├── shilibs.local, *.shilibs.local, *.shilibs
        ├── rules
        ├── ${subpakcageName}.{pre,post}{rm,inst}
        ├── patches
        │   ├── *.series
        │   └── *.patch
        ├── *.maintscript, *.links, *.install
        ├── copyright
        ├── control
        └── changelog
</pre>
download a release of PW with tar.xz and rename to pipewire\_0.3.26.orig.tar.gz and place it properly.
extract this file rename the dir projectName-version-[Arch]
copy `debian` dir from github and place under prev mention dir.




######################## SNAPSHOT OF LEVEL0 AFTER debuild command #################
<pre>
pw-project-root/    ------------------> LEVEL0
│										
├── *.{ddeb,deb} --------------------->	1) NEW After *dpkg-buildpackage* command + ---|
├── *.{dsc,changes,buildinfo} --------> 2) NEW After *debuild* command. < ------------|
│										
├── pipewire_0.3.26.orig.tar.gz			
├── pipewire_0.3.26-3.debian.tar.xz		  
│										
</pre>

		TO OBTAIN LEVEL0's 1) && 2) ALL COMMANDS (`debuild`,`buildpakcage`) HAVE TO RUN UNDER LEVEL1

1) && 2) these files will generate if you want local build with (`dpkg-buildpackage -b -rfakeroot -uc -us -nc -k"YourMailId        	
why this opn '-k' and "YOurMailId" - this is your gpg signature, will be searched by your mail,that you created while generating gpg key.
[-uc,-us] - don't sign; -nc - don't compile again you previously compiled.


TO OBTAIN THIS DON'T DO PREV. INSTRUCTION. THIS INSTRUCTION FOR LAUNCHPAD PPA TO BE UPLOADED. `dput` should run at LEVEL0.
2) ( "changes" file have all file's shachecksums that will be uploaded with `dput`)
	( to upload to launchpad, at this level you have to run to generate 2) related files (`debuild -S -sa` with orig.tar.xz or 
	without orig.tar.xz `dput -S sd`) this will generate all files need to be uploaded.
	for this under `~/.devscripts` file you have to write a variable "DEBSIGN_KEYID=${YOUR_16CHAR_GPG_KEY_ID}"

WHAT IS GPG_KEY_ID - a short key 8 or 16 char long hexadecimal value of 40 char long gpg private key
How to find that key? - `gpg --list-signatures` - run this, you will find it on last line before date.
THIS SIGNATURE SHOULD MATCH WITH YOUR LAUNCHAPD SIGNATURE.



######################### DESCRIBE LEVEL2 ####################


rules - Its a makefile syntax file containing how the main ${project_name} compiled, you can find all debhelper(package) based dh_automake or dh_${strings} commands.		after compiling, compiling test has been done, making all shlibs, find missing files and all etc. are done.

copyright - Not that much of important

changelog - your project changelog. from here actual project versioning done. will define how your package is important to a system and for which distro_code_name. list of changes since last released. your Full Name with '<'EmailId'>' and 'date' obtained from `date -R`. sign 'changelog file'  against your written mail id in changelog file's top. This email id should your gpg mail id.

EXAMPLE - 

pipewire (0.3.26-3) focal; urgency=medium

  * New upstream release
  * New pw-link tool added, I18n support, Add logind support.
  * Many Bluetooth improvements, support for hardware volumes
  * Support for 64 channel devices.

 -- Sourav Das <souravdas@gmail.com>  Sat, 24 Apr 2021 20:46:29 +0100

control - This is huge to understand. Its better to find online I will link a best website for it. The important term is listed.
			Depends: ${misc:Depends},${shilibs:Depends} will find at buildtime and substitue this variable.


\*.install - 

If there are files that need to be installed into your package but your standard make install won't do it, put the filenames and destinations into this install file. They are installed by dh_install(1).[56] You should first check that there is not a more specific tool to use. For example, documents should be in the docs file and not in this one.

This install file has one line per file installed, with the name of the file (relative to the top build directory) then a space then the installation directory (relative to the install directory). One example of where this is used is if a binary src/bar is left uninstalled; the install file might look like:

src/bar usr/bin
This means when this package is installed, there will be an executable command /usr/bin/bar.

Alternatively, this install can have the name of the file only without the installation directory when the relative directory path does not change. This format is usually used for a large package that splits the output of its build into multiple binary packages using package-1.install, package-2.install, etc.

The dh_install command will fall back to looking in debian/tmp for files, if it doesn't find them in the current directory (or wherever you've told it to look using --sourcedir).

\*.links - symlinks

{pre,post}{inst,rm} - files are simple bash scripts. 

					  `set -e` should be maintaioned. positional parameters has been set.
						$1 : configure,purge,remove,abort-upgrade,abort-remove,abort-deconfigure
						$2 : may exist don't know.
EXAMPLE
```
#!/bin/sh
# pipewire-audio-client-libraries.postinst, runs ldconfig
set -e

case "$1" in
       configure)
               ldconfig
               ;;
       #abort-upgrade|abort-remove|abort-deconfigure)
               *)
               ;;
esac
```
trigger - trigger some action at a instance.

\*.maintscritp - maintainer script


################### Snapshot of level 2 after building ################


<pre>

    └── debian    ------------------- LEVEL2
        │   
        ├── pipewire-bin
        │	├── DEBIAN/
        │	│	├── conffiles   _____
        │	│	├── control         |
        │	│	├── md5sums         |
        │	│	├── postinst        |------- All files, Rests are directory
        │	│	├── postrm          |
        │	│	├── preinst         |
        │	│	└── prerm       -----
        │	├── etc
        │	│   └── pipewire
        │	│       └── media-session.d
        │	├── lib
        │	│   └── udev
        │	│       └── rules.d
        │	└── usr
        │	    ├── bin
        │	    └── share
        │	
        ├── pipewire-locales
        ├── libspa-0.2-bluetooth
        ├── .
        ├── .
        ├── .
        ├── .
        ├── .
        ├── etc
        ├── tmp (DESTDIR)



Under debian directory, directories will be created named sub packages mentioned under every "Package" section under control file. 
Under each directory a DEBIAN dir is created, containing control,md5sums is created commonly.
control - the whole subsection control file related package.
md5sums - md5checksums of files
debian-binary - only contains project version number
{post,pre}{inst,rm} - releated package's file
conffiles - don't know.

other dirs under a subpackage_name dir are files to be insalled on a real root system.
</pre>
