# SMOKE INSTALLATION INSTRUCTIONS

Required pre-installation packages:
- IOAPI
- Netcdf-C and Netcdf-Fortran
- HDF5

## Installations instructions for required packages
* The following instructions presumes all software will be installed under a parent directory with environmental name **$MASTERDIR** 
* Create C-shell script `$MASTERDIR/config_support_softwares.csh` with the following content

```
#!/bin/csh -f

switch ( $#argv )
   case 0:
      echo "SCRIPT ERROR: compiler argument must be set: <intel/gcc>"
      exit( 1 )
breaksw
   case 1:
breaksw
   case 2:
      echo "SCRIPT ERROR: too many input arguments. Abort!"
      exit( 1 )
breaksw
endsw

setenv compiler    "$argv[1]"

#Load necessary modules
source /etc/profile.d/modulex.csh
module --force purge
 if ($compiler == 'gcc') then
#    module load gcc/9.1.0
     setenv CC gcc
     setenv CXX g++
     setenv FC gfortran
     #setenv CFLAGS "-ffixed-line-length-132  -fno-backslash -fcheck=all -Wall -march=native -ffast-math -funroll-loops"
 else if ($compiler == 'intel') then
#    module load intel
     setenv CC icc
     setenv CXX icpc
     setenv FC ifort
 else
     echo "SCRIPT ERROR: compiler parameter is not recognized. Abort!"
     exit( 1 )
 endif


#> Critical Folder Locations for Installed Software
 setenv AUXILIARY $MASTERDIR/ioapi-3.2/dependencies 
 setenv HDF5      $AUXILIARY/hdf5.1.14.3_$compiler
 setenv NETCDFF   $AUXILIARY/netcdff.4.6.1_$compiler
 setenv NETCDFC   $AUXILIARY/netcdfc.4.9.2_$compiler
 setenv ZLIB      $AUXILIARY/zlib.1.3_$compiler
 setenv SZIP      $AUXILIARY/szip.2.1.1_$compiler
 setenv CURL      $AUXILIARY/curl.$compiler
```

### Compile curl library
* Download curl source package 
`git clone https://github.com/curl/curl.git $MASTERDIR/curl`
* Change into `$MASTERDIR/curl`
`cd $MASTERDIR/curl`
* Create 

```
#!/bin/tcsh

#Load necessary modules
setenv compiler gcc
#setenv compiler intel
source /proj/ie/proj/SMOKE/htran/external_software/config_support_softwares.csh $compiler

mkdir -p $CURL

switch ( $#argv )
   case 0:
      echo "SCRIPT ERROR: compile script must have a valid option from the following:"
      echo "     <configure>        : generate configuration for compilation"
      echo "     <make_clean>       : uninstall previous build"
      echo "     <make_check>       : build and run check, not install yet"
      echo "     <make_install>     : finall installation; must be run after make_check"
      exit( 1 )
endsw

setenv RUN_TYPE    "$argv[1]"

## Run ./buildconf one time to generate configure script
if ( $RUN_TYPE == "buildconf" ) then
#./buildconf
autoreconf -fi
endif

if ( $RUN_TYPE == "configure" ) then
 if ( $compiler == "gcc" ) then
 #setenv CFLAGS '-march=native -ffast-math -funroll-loopsi -mdynamic-no-pic -flto'
 #./configure CFLAGS='-ffixed-line-length-132 -march=native -ffast-math -funroll-loopsi -mdynamic-no-pic -flto' \
 ./configure CFLAGS='-ffast-math -funroll-loops -m64 -static-libgcc -static-libgfortran' \
             --prefix=$CURL \
             --disable-shared \
             --with-openssl \
             --with-zlib=$ZLIB
             #--without-zlib
             #--without-ssl \
             #--disable-alt-svc --disable-ares --disable-cookies \
             #--disable-basic-auth --disable-bearer-auth --disable-digest-auth --disable-kerberos-auth \
             #--disable-negotiate-auth --disable-aws --disable-dateparse --disable-dnsshuffle \
             #--disable-doh --disable-get-easy-options --disable-hsts --disable-http-auth \
             #--disable-ipv6 --disable-manual --disable-netrc --disable-ntlm-wb --disable-progress-meter \
             #--disable-proxy --disable-pthreads --disable-socketpair --disable-threaded-resolver \
             #--disable-tls-srp --disable-unix-sockets --disable-verbose --disable-versioned-symbols \
             #--enable-symbol-hiding --without-brotli --without-libpsl --without-nghttp2 \
             #--without-ngtcp2 --without-zstd --without-libidn2 --without-librtmp \
             # --disable-libcurl-option
 endif
 if ( $compiler == "intel" ) then
 ./configure CFLAGS='-O3 -traceback -xHost -static -static-intel' \
             --prefix=$CURL \
             --disable-shared \
             --without-ssl \
             --disable-threaded-resolver \
             --with-zlib=$ZLIB
             #--with-openssl \ #openSSL was not detected with intel
 endif             
endif

if ( $RUN_TYPE == "make_clean" ) then
make clean
make uninstall
endif

if ( $RUN_TYPE == "make" ) then
make >& log.$RUN_TYPE
endif

if ( $RUN_TYPE == "make_check" ) then
make test >& log.$RUN_TYPE
endif

if ( $RUN_TYPE == "make_install" ) then
make install >& log.$RUN_TYPE
endif

```