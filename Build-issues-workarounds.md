### Java
**NOTE: Building Pomrandroid on ARM or on Musl isn't supported yet due to this issue unless we get it building with OpenJDK 8**

Download JDK 6 **(use the 64 bit version if you're on x86_64)** from Oracle's Java Archive Downloads or from [an mirror](https://github.com/pomrandroid/prebuilt/releases/tag/misc-stuff)

Create the "jdk" directory in your home using ```mkdir $HOME/jdk```

Now in the "jdk" directory, run the JDK 6 installer which will extract JDK 6 to ```jdk1.6.0_45```

Then in your Pomrandroid root directory run ```export PATH="$HOME/jdk/jdk1.6.0_45/bin:$PATH"``` before ```source build/envsetup.sh```

### Make
Upgrade to Make 3.81 or just build Pomrandroid on an modern distribution like Ubuntu 22.04 like we do

### Other
Refer to Android's [Get Source](https://web.archive.org/web/20100503173626/http://source.android.com/download/) page