Welcome to the ntp-rpm-8 wiki!

https://linuxconfig.org/install-development-tools-on-redhat-8

https://stackoverflow.com/questions/58497037/error-with-failed-to-set-locale-defaulting-to-c-on-centos-at-the-docker-envir

https://unix.stackexchange.com/questions/551312/console-browser-for-centos-8

The INSTALL file of the ntp source code directory describes how to install the package with bootstrap, configure, make,and make install commands as listed in the spec file.

./configure --enable-shared : https://stackoverflow.com/questions/13812185/how-to-recompile-with-fpic

Added --prefix=$RPM_BUILD_ROOT to the ./configure line of the spec file to put the configuration and build files in the $RPM_BUILD_ROOT folder because later steps will be looking for files to be in this folder. I read how to do this in the INSTALL file of the ntp source code directory. 

QA_SKIP_BUILD_ROOT=1 rpmbuild -ba ~/rpmbuild/SPECS/ntp.spec : https://adam.younglogic.com/2010/05/found-buildroot-in-installed-files-aborting/