## Installing Perl

Chloro is written in Perl, and the current implementation requires that you have a Perl compiled with thread support. You can test this with the following command:

    perl -Mthreads -e 1

If it prints nothing, then you can proceed with downloading and building Chloro. However, I recommend using the following approach regardless (it's what I do). If you need/want to install your own Perl, this is quite easy to set up using [perlbrew](http://perlbrew.pl/). Just copy the commands below in a terminal window.

    \curl -L http://install.perlbrew.pl | bash
    echo "source ~/perl5/perlbrew/etc/bashrc" >> ~/.bashrc
    source ~/.bashrc
    perlbrew install perl-5.20.1 -Dusethreads
    perlbrew switch perl-5.20.1
    perlbrew install-cpanm

This will set up Perl in your home directory under the "perl5" directory and will ensure that you don't use the system Perl. The last command installs [cpanminus](https://metacpan.org/pod/distribution/App-cpanminus/bin/cpanm), a friendly package manager for Perl. In order to sucessfully build all of the Perl dependencies we need to install a couple of C libraries. These are very common, and likely already installed. Therefore, it won't hurt to skip this if you are impatient and want to download and work with Chloro right away. 

## Installing core dependencies

The required libraries can be installed with MacPorts or Homebrew for Mac, or with your package manager on Linux. Below assumes Ubuntu:

    sudo apt-get install -qq blast2 libdb-dev libdb++-dev libxml2-dev zlib1g-dev

The first package installs the legacy BLAST package, the next two install Berkeley DB (required by BioPerl, a dependency of VelvetOptimiser), and the last two are required to build the Perl module XML::LibXML, which is used by Chloro for parsing XML.
