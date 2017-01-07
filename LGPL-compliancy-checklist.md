# Introduction

This page is supposed to help you complying with RIOT's license (LPGLv2.1).

# General remarks

This guide assumes you want to distribute (sell, rent, ..., make available for download) RIOT.

Obviously we encourage releasing all of your code as LGPLv2.1.

# What if I ...

## ... change any of RIOT's source files

You have to release those changes under LGPLv2.1.

## ... add drivers, modules, application code

As above, changes to existing RIOT source code must be released under LGPLv2.1.

Everything else you link must be released either as compiled objects or as source code, allowing users to (re-compile and) re-link your code with a changed version of RIOT.

If RIOT code includes headers that are used when compiling, those need to be published.

If you're using RIOT's build system, publishing the resulting .a files of your application/driver/module is sufficient.