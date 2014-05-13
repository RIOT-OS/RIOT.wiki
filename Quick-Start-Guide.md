# 1. Download RIOT

```
git clone git://github.com/RIOT-OS/RIOT
```

# 2. Get a Toolchain

Go to [RIOT-Platforms](https://github.com/RIOT-OS/RIOT/wiki/RIOT-Platforms), follow the links for your board/platform and install the toolchain you need. The easiest path is to use the virtual `native` board ([build dependencies](https://github.com/RIOT-OS/RIOT/wiki/Family:-native#dependencies)).

# 3. Build an example application

RIOT is like a set of libraries for your application, therefore you can't build RIOT on its own. RIOT comes with some example applications. Build and run [hello-world](https://github.com/RIOT-OS/RIOT/tree/master/examples/hello-world) to see if everything works:
```
cd RIOT/examples/hello-world
make -B clean all
make flash
make term
```
Press `ctrl+c` to exit.

# 4. Explore RIOT
* [Learn about RIOT](https://github.com/RIOT-OS/RIOT/wiki/Introduction)
* [Create a project](https://github.com/RIOT-OS/RIOT/wiki/Creating-your-first-RIOT-project)
* [Contribute to RIOT](https://github.com/RIOT-OS/RIOT/wiki/Contributing-to-RIOT)