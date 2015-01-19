## Options

For developing RIOT, basically all you need is a working C/C++ (cross-)compiler and `make`. Depending on you target platform you eventually need additional tools for interfacing with your board, as for example `OpenOCD` or similar.

To create this environment there are many options, the most easy ones are discussed below.

## Installing the tools directly on your machine
The most straight-forward way to develop RIOT is to install the tool-chain. Have a look [here](https://github.com/RIOT-OS/RIOT/wiki/RIOT-Platforms) and follow the link to the family of your targeted platform for more information on the tool-chain needed and instructions for installation.

## Using a virtual machine
Option two is to install and configure an Ubuntu Linux to use as a virtual machine. Have a look [here](https://github.com/RIOT-OS/RIOT/wiki/Howto%3A-Create-a-VirtualBox-Image-for-RIOT-development) for more information on how to create and configure a VirtualBox VM.

## Using a docker file
RIOT comes with a ready-to-use docker file to set up a docker container ready for RIOT development. Have a look [here](https://github.com/RIOT-OS/RIOT/wiki/Use-Docker-to-build-RIOT) for more information.