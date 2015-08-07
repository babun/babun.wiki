Babun [officially lacks](https://github.com/babun/babun/issues/405) 64-bit support.

Cygwin itself only [recently stabilized](https://www.cygwin.com/ml/cygwin-announce/2013-07/msg00030.html) 64-bit support – a self-sacrificial act of superheroic volunteerism that should have happened sooner but, for all the standard reasons, didn't. **[Read:** _no money; no time._**]**

## I Wants My 64-bit and I Wants It Now

An official 64-bit Babun release is only in the [gestational planning stages](https://github.com/babun/babun/issues/405), which means several months to years (_not kidding_) away. Until that utopic Elysium of unicycle-riding unicorns arrives, users requiring 64-bit support are recommended to either:

* **(Recommended.)** Manually install a new 64-bit Cygwin environment _not_ supporting Babun via the [official 64-bit Cygwin installer](https://www.cygwin.com/setup-x86_64.exe). Babun won't be available, of course, but Cygwin itself will be. This approach has the benefit of actually working in all other respects. (Which, you know, is kinda nice.)
* **(_Not recommended_.)** Manually install a new 64-bit Cygwin environment supporting Babun via the [[unofficial instructions below|#i-choose-the-hard-way]]. Babun will remain available in an unsupported manner liable to catastrophically fail and take all of your hard-earned data with it in a blazing fireball of glory. This approach is recommended _only_ for seasoned CLI veterans. (You know who you are. If the surnames Stallman and Torvalds mean nothing to you, this ain't you, babe.)

## I Choose the Hard Way

While _not_ recommended, manually installing Babun into new or existing 64-bit Cygwin environments is feasible.

The following instructions assume Babun to have been installed by the Administrator user to `C:\Documents and Settings\Administrator\.babun`. That's usually the case. If that's _not_ the case on your machine, modify the instructions below accordingly.

The following instructions also apply to users manually installing Babun into existing 32-bit Cygwin environments. With only minor and hopefully obvious changes (e.g., ignore the "Instruct Babun to use the current 64-bit version of Cygwin" instruction), the steps are functionally the same.

**Let's begin.**

1. If Babun has _not_ been installed:
   1. Download and run the [official 32-bit Babun installer](http://projects.reficio.org/babun/download).
   1. Install Babun to the default location `C:\Documents and Settings\Administrator\.babun`.
1. Else (i.e., if Babun has already been installed):
   1. Close all Babun processes, including all open shells and terminals.
   1. Open the Windows Task Manager (e.g., via the traditional three-finger \<_Ctrl-Alt-Delete_\> salute).
   1. Kill all running Babun daemons, typically identifiable by the telltale suffix `" *32"` (e.g., `"ssh-agent.exe *32"`, a common Babun daemon for SSH users).
   1. Close the Windows Task Manager.
1. Open the Windows Explorer.
1. Move `C:\Documents and Settings\Administrator\.babun\cygwin` to `C:\Documents and Settings\Administrator\.babun\cygwin-32`, thus preserving your existing 32-bit Babun environment in the probable event of failure. You may continue to use this environment by manually running the `C:\Documents and Settings\Administrator\.babun\cygwin\bin\mintty.exe` executable from the Windows Explorer.
1. If 64-bit Cygwin has _not_ been installed:
   1. Download and run the [official 64-bit Cygwin installer](https://www.cygwin.com/setup-x86_64.exe).
   1. Choose "Install from Internet."
   1. Under "Root Location," enter `C:\Documents and Settings\Administrator\.babun\cygwin`.
   1. Click "Next."
   1. Click "Yes."
   1. Click "Next" twice.
   1. Choose the closest mirror.
   1. Click "Next."
   1. Mark the following packages for installation by expanding the subtree containing each such package and clicking the "Skip" label adjacent to that package's name:
      1. Under the "Editors" subtree:
         * The CLI editor of your choice (e.g., `vim`).
      1. Under the "Net" subtree:
         * `curl`.
      1. Under the "Shells" subtree:
         * `zsh`.
      1. Under the "Utils" subtree:
         * `dos2unix`.
      1. Under the "Web" subtree:
         * `wget`.
   1. Click "Next" twice.
   1. Click "Finish."
1. Else (i.e., if 64-bit Cygwin has already been installed):
   1. Install all requisite packages listed above by re-running the previously downloaded 64-bit Cygwin installer and following the same instructions as above.
1. Open a 64-bit Cygwin terminal (e.g., by double-clicking the new `Cygwin64 Terminal` icon installed to the desktop).
1. Copy all user-specific dotfiles and dot directories from the 32- to 64-bit Cygwin environment in a manner preserving both symbolic links and file metadata:

        $ cp -a /cygdrive/c/Documents\ and\ Settings/Administrator/.babun/cygwin/home/Administrator/.* ~/

1. Copy all system-wide configuration files required by Babun in the same manner:

        $ cp -a /cygdrive/c/Documents\ and\ Settings/Administrator/.babun/cygwin-32/etc/{group,minttyrc,nanorc,passwd,vimrc} /etc
		
1. Copy the Babun codebase in the same manner:

        $ cp -a /cygdrive/c/Documents\ and\ Settings/Administrator/.babun/cygwin-32/usr/local/bin/* /usr/local/bin/
        $ cp -a /cygdrive/c/Documents\ and\ Settings/Administrator/.babun/cygwin-32/usr/local/etc/* /usr/local/etc/

1. Create empty files required by the Babun installer:

        $ touch /etc/postinstall/symlinks_repair.sh
		
1. Remove all cached Babun metadata:

        $ rm -rf /usr/local/etc/babun/{external,home,installed,stamps}

1. Reinstall Babun:

        $ bash -l /usr/local/etc/babun/source/babun-core/tools/init.sh
        $ bash -l /usr/local/etc/babun/source/babun-core/plugins/install.sh

1. Instruct Babun to use the current 64-bit version of Cygwin:

		$ echo 'export CYGWIN_VERSION=x86_64' >> ~/.babunrc

1. Close the 64-bit Cygwin terminal.
1. Open a 64-bit Babun terminal (e.g., by double-clicking the existing `babun` icon previously installed to the desktop).		
1. Install all remaining core Babun packages. This includes `gcc`, whose package name has changed from simply `gcc` to `gcc-core` in newer Cygwin versions and hence _must_ be explicitly passed as a separate argument:

        $ pact install --force gcc-core $(cat /usr/local/etc/babun/source/babun-packages/conf/cygwin.x86.packages | tr '\n' ' ')		
		
**Congratulations.** Your sanity may be spent, but you now sport an insane 64-bit Babun environment.

## What Could Possibly Go Wrong?

While the above process _does_ suffice to install a mildly working 64-bit version of Babun, the following permanent caveats apply:

### `pact install --force`

**The `--force` option _must_ be passed to every `pact install` command,** as demonstrated above. Failing to do so will result in the following fatal error:

```
# Never do this.
$ pact install
-------------------------------------------------------------------------------
CRITICAL: The underlying Cygwin version is outdated!
It's forbidden to install new packages as they may fail to work.
Execute 'babun update' and follow the instructions to update Cygwin.
If you know what you are doing add '--force' flag to proceed.
-------------------------------------------------------------------------------

# Instead, do this.
$ pact install --force                                                                   ~
CRITICAL: The underlying Cygwin version is outdated! Force option enabled - continuing!
Nothing to do, exiting
```

For stability, `pact` enforces a version of Cygwin known to work with Babun. Unfortunately, `pact` misidentifies _any_ version of Cygwin other than its enforced version as "outdated" – even if the former is substantially newer than the latter. For our purposes, this error is safely ignorable.