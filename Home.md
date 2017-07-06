Welcome to the duo_unix_psc wiki!

## Example application of duo_unix-1.10.0-psc.patch to duo_unix-1.10.0 source

The following example illustrates application of the duo_unix-1.10.0-psc.patch file to the duo_unix-1.10.0 source on a CentOS 7.x host. You will need to adapt the commands, paths to files, and configuration options to suit your needs and environment.

1. Make a directory in which to patch and build the source:

    `$ mkdir -p /opt/duo/src`  

2. Retrieve the `duo_unix-1.10.0.tar.gz` source code tarball and verify its SHA1 checksum (listed at https://duo.com/docs/checksums#duounix):

    `$ cd /opt/duo/src`  
    `$ wget -q https://dl.duosecurity.com/duo_unix-1.10.0.tar.gz`  
    `$ sha1sum duo_unix-1.10.0.tar.gz`  
    `8041290cfc445fa68a430f6d80832bcf9e4e05b6  duo_unix-1.10.0.tar.gz`  

3. Retrieve the `duo_unix-1.10.0-psc.patch` file and verify its GnuPG signature:

