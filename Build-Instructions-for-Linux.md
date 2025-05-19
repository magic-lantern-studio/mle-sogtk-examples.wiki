This page describes how to build SoGtk examples for the Ubuntu 22.04 LTS platform. These instructions use the CMake build environment.

# Build Dependencies

Install the required tools and development libraries for SoGtk:

* The Coin 3D library can be found on Github in the [coin project](https://github.com/magic-lantern-studio/coin)
* The Coin SoGtk library is also located on Github under the [sogtk project](https://github.com/magic-lantern-studio/sogtk).

# Download the Source

The source code resides on Github (https://github.com/magic-lantern-studio/mle-sogtk-examples). It is in a Git repository and the following command can be used to retrieve the source:

~~~~~
git clone --recurse-submodules https://github.com/magic-lantern-studio/mle-sogtk-examples mle-sogtk-examples
~~~~~

The source tree will be cloned into the _mle-sogtk-examples_ directory. Also, the branch will be set to _main_, bringing in all the modifications made to support the Magic Lantern projects.

# Run CMake

Use cmake to generate a build environment with UNIX Makefiles.

~~~~~
cmake -Hmle-sogtk-examples -Bmle_sogtk_examples_build -G "Unix Makefiles" -DCMAKE_BUILD_DEBUG=Release -DCMAKE_INSTALL_PREFIX=/opt/MagicLantern -DCMAKE_PREFIX_PATH="/opt/MagicLantern"
~~~~~

This will create a _mle_sogtk_examples_build_ directory containing the build Makefile hierarchy.

>[!Note]
> To make a Debug version of the build, use -DCMAKE_BUILD_TYPE=Debug

# Build Examples

Build the example applications, HelloCone:

~~~~~
cd mle_sogtk_examples_build
make
~~~~~

# Install Examples

To install the example applications and documentation, do the following:

~~~~~
make install
~~~~~

The examples will be installed in _/opt/MagicLantern/bin_. HTML pages are populated in the _/opt/MagicLantern/doc/mle_sogtk_examples_build/html_ directory. The manual pages are installed into /opt/MagicLantern/doc/mle_sogtk_examples_build/man.