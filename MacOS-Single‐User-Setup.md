On my MacBook, I want to run ScarletDME but I don't want the installation to touch anything outside of my home directory, I don't want to create special users and groups for ScarletDME, etc.

This is how I build and install a "single-user" instance for my user. I will have everything under my home directory at `/Users/mwilson/qm`, so qmsys will be `/Users/mwilson/qm/qmsys`, my config file will be at `/Users/mwilson/qm/scarlet.conf`, and if I want to create additional accounts, I will create them as directories under `/Users/mwilson/qm`. I'll keep the source repository at `/Users/mwilson/qm/src`. In the commands below, we'll use `${HOME}` for your home directory.

```
$ mkdir -p ${HOME}/qm
$ cd ${HOME}/qm
$ git clone https://github.com/racingmars/ScarletDME.git src
$ cd src
$ make
```

ScarletDME is now built. We will manually install, *not* use the make install rule.

(we're still in the `${HOME}/qm/src` directory)

```
$ cp -r qmsys ..
$ cp -r bin ../qmsys
$ cd ..
$ cat > scarlet.conf << __EOF__
[qm]
QMSYS=${HOME}/qm/qmsys
GRPSIZE=4
NUMUSERS=10
SORTMEM=4096
__EOF__
$ cd qmsys
$ export SCARLET_CONFIG=${HOME}/qm/scarlet.conf
$ ./bin/qm -start
$ ./bin/qm "UPDATE.RECORD ACCOUNTS QMSYS PATH,\"${HOME}/qm/qmsys\""
```

That should be it! Now, to run it:

1. `SCARLET_CONFIG` environment variable is set and exported
2. `cd ${HOME}/qm/qmsys`
3. `./bin/qm`

(From the qmsys directory, you can also run `./bin/qm -start` and `./bin/qm -stop` as needed)

Always make sure you're in a valid account directory (e.g. the qmsys) directory and use `./bin/qm`; don't go into the bin directory itself to run it. When you start qm, it assumes the directory you're currently in is the account you want to use.

You can create new accounts, for example, `CREATE-ACCOUNT LEARNING /Users/mwilson/qm/learning`. I keep them all under my ${HOME}/qm directory.