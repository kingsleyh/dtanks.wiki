# Installation & Running Instructions

## Linux (Ubuntu)

I tested these instructions with Ubuntu Linux 14.04 Desktop

    git clone https://github.com/masterthought/dtanks.git
    cd dtanks

Then point the path in the dub.json to the correct DSFML:

  "lflags" : ["-L/home/parallels/dtanks/DSFML/Linux64"],

Then run dub:

    dub


On a fresh install of ubuntu I got this:

    Linking...
    /usr/bin/ld: cannot find -ljpeg
    /usr/bin/ld: cannot find -lGL
    /usr/bin/ld: cannot find -lGLU
    /usr/bin/ld: cannot find -lfreetype
    /usr/bin/ld: cannot find -lGLEW
    /usr/bin/ld: cannot find -lX11
    /usr/bin/ld: cannot find -lXrandr

So I installed the missing dependencies like this:

    sudo apt-get install build-essential libjpeg-dev libgl1-mesa-dev libglew-dev libfreetype6-dev libxrandr-dev

Next I ran dub again and found it could not find the shared libraries. The shared libs just need to be on your path. It seemed quite relevant to put it in the games path so I did this:

    sudo cp -a DSFML/Linux64/ /usr/local/games/DSFML

Now when I run dub the tanks game pops up (although running on a VM is super slow but it works)
