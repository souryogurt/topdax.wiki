# Packaging for Fedora
## Set up SRPM build environment
Install required tools for building SRPM and RPM:
```sh
$ dnf install rpm-build rpmlint rpmdevtools mock
```

If you have no separate user for building packages on your system, then create one and add it to `mock` group:
```sh
$ adduser packager
$ usermod -a -G mock packager
```

Now log as your new user and initialise RPM build tree:
```sh
$ su --login packager
$ rpmdev-setuptree
```
The last command creates `~/rpmbuild` directory that contains `BUILD`, `RPMS`, `SOURCES`, `SPECS` and `SRPMS` folders, where you are storing all required files for building SRPM and RPM. 

You are starting to build binary package, by creating `*.spec` file that defines how to compile software, what the build and runtime dependencies, and what data to include in the final RPM.

The `* .spec` file for the released version of software and version for testing is different in few details. Usually, you are building the RPM for the released source tarball attached to the tag on GitHub or stored on the project's server.
However, a testing version of RPM usually made from a particular point in software development history, by grabbing a snapshot of source code by yourself. So for testing, you should make source tarball yourself too and [define this difference](https://fedoraproject.org/wiki/Packaging:SourceURL) in `Source0:` field of `*.spec` file.

Another difference between testing version and released version of RPM is a value of `Version:` field that you [must fill according to guideline](https://fedoraproject.org/wiki/Packaging:Versioning).

A result of processing `*.spec` file is a source RPM package (or SRPM). An SRPM package contains source code of software and `*.spec` file you created before. Then, you can transform SRPM to RPM package that contains executable binaries for particular CPU architecture, by compiling the SRPM on your computer, or by sending it to package building service such as [Fedora Copr](https://copr.fedorainfracloud.org/) or [Open Build System](http://openbuildservice.org/).

Let's make `*.spec` file and build SRPM package for released source tarball first.

## Build SRPM for released source tarball
Create `*.spec` file, for the released source tarball in `~/rpmbuild/SPECS/` folder and name it same as a source tarball without version. For example, if source tarball called `topdax-0.1.0.tar.gz` then you must name the `*.spec` file as `topdax.spec`.

Use this `*.spec` file as a template:
```spec
Name:           topdax
Version:        0.3.1
Release:        1%{?dist}
Summary:        Simple Linux application that renders triangle using Vulkan API

License:        WTFPL
URL:            https://github.com/souryogurt/%{name}
Source0:        https://github.com/souryogurt/%{name}/releases/download/v%{version}/%{name}-%{version}.tar.gz

BuildRequires:  gcc
BuildRequires:  make
# gl.h required to use glfw
BuildRequires:  libGL-devel
BuildRequires:  glfw-devel
BuildRequires:  vulkan-devel

%description
Simple Linux application that renders triangle using Vulkan API.

%prep
%autosetup

%build
%configure
%make_build

%check
make check

%install
%make_install

%files
%license LICENSE
%doc README.md
%{_bindir}/%{name}

%changelog
* Tue Dec 25 2018 Egor Artemov <egor.artemov@gmail.com> - 0.3.1-1
- LICENSE file now not installed as documentation


* Mon Dec 24 2018 Egor Artemov <egor.artemov@gmail.com> - 0.3.0-1
- Clearing window using Vulkan
- Added SonarCube tests
- Adding debug messages from Vulkan validation layers
- Replaced libcheck by cgreen
- Removed dependency on pkg-config. Using autoconf tests instead.


* Fri Feb 23 2018 Egor Artemov <egor.artemov@gmail.com> - 0.1.0-2
- Changed libcheck version

* Sun Feb 11 2018 Egor Artemov <egor.artemov@gmail.com> - 0.1.0-1
- First topdax package
```

You can find what all these fields mean in [the official documentation](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html-single/rpm_packaging_guide/index#preamble-items) but right now, just check:
* `Name:` field must contain the name of the package, that is `topdax`.
* `Version: ` field must contain version as specified in the name of source tarball, that is `0.1.0`.
* You need to add a changelog after `%changelog` line but before the last log line (e.g., using `\c` in VIM) that shows what changed since the last release.

Now, when you have correct `*.spec` file in `~/rpmbuild/SPECS`, you need to package it with a software source code to get SRPM. So next step is to download a source tarball and store in `~/rpmbuild/SOURCES`. You can do this using standard `wget` or `curl` tool, but there is a better script for this job that included in `rpmdevtools` package called `spectool`. 
```sh
$ spectool -g -A -R ~/rpmbuild/SPECS/topdax.spec
``` 
It reads `*.spec` file, downloads source code specified in `Source0` field and stores it in `~/rpmbuild/SOURCES/`.

All files in place, let's create source RPM! To do this, use [rpmbuild](https://linux.die.net/man/8/rpmbuild) command with the flag `-bs` to build SRPM and specify your `*.spec` file as an argument.
```sh
$ rpmbuild -bs ~/rpmbuild/SPECS/topdax.spec
```
`rpmbuild` stores source RPM in `~/rpmbuild/SRPMS/` folder, and adds the distro suffix to version: `topdax-0.1.0-1.fc27.src.rpm` package.

## Build RPM for released source tarball
To build binary RPM:
```sh
$ rpmbuild -rb ~/rpmbuild/SRPMS/topdax-0.1.0-1.fc27.src.rpm
```

This command compiles the application, runs unit tests, extracts debug information into a separate file and creates three packages in `~/rpmbuild/RPMS/x86_64/`:
* `topdax-0.1.0-1.fc27.x86_64.rpm` that contains application binaries
* `topdax-debuginfo-0.1.0-1.fc27.x86_64.rpm` that contains debug information required for generating crashdumps
* `topdax-debugsource-0.1.0-1.fc27.x86_64.rpm` source code for tracing crashdump in debugger. 

You might find that the last command removes the `*.spec` file and corresponding source tarball. Do not worry! We can recover them using `rpm` command:
```sh
$ rpm -Uvh ~/rpmbuild/SRPMS/topdax-0.1.0-1.fc27.src.rpm
```
## Build RPM for released source tarball using Mock
The `mock` tool can be used to build RPM in chroot for specific distributive, distributive version, and architecture. For example, let's build RPM for Fedora rawhide on x86_64:
```sh
$ mock -r fedora-rawhide-x86_64 --resultdir=~/rpmbuild/MOCK ~/rpmbuild/SRPMS/topdax-0.1.0-1.fc27.src.rpm
```
You can specify target using `-r` parameter. To list all supported targets just list `/etc/mock` folder. For example:
```sh
$ ls /etc/mock
custom-1-aarch64.cfg   fedora-25-ppc64.cfg    fedora-28-ppc64.cfg
custom-1-armhfp.cfg    fedora-25-ppc64le.cfg  fedora-28-ppc64le.cfg
custom-1-i386.cfg      fedora-25-s390x.cfg    fedora-28-s390x.cfg
custom-1-ppc64.cfg     fedora-25-x86_64.cfg   fedora-28-x86_64.cfg
custom-1-ppc64le.cfg   fedora-26-aarch64.cfg  fedora-rawhide-aarch64.cfg
custom-1-s390.cfg      fedora-26-armhfp.cfg   fedora-rawhide-armhfp.cfg
custom-1-s390x.cfg     fedora-26-i386.cfg     fedora-rawhide-i386.cfg
custom-1-x86_64.cfg    fedora-26-ppc64.cfg    fedora-rawhide-ppc64.cfg
default.cfg            fedora-26-ppc64le.cfg  fedora-rawhide-ppc64le.cfg
default.cfg.rpmnew     fedora-26-s390x.cfg    fedora-rawhide-s390x.cfg
epel-5-i386.cfg        fedora-26-x86_64.cfg   fedora-rawhide-x86_64.cfg
epel-5-x86_64.cfg      fedora-27-aarch64.cfg  logging.ini
epel-6-i386.cfg        fedora-27-armhfp.cfg   mageia-6-armv5tl.cfg
epel-6-ppc64.cfg       fedora-27-i386.cfg     mageia-6-armv7hl.cfg
epel-6-x86_64.cfg      fedora-27-ppc64.cfg    mageia-6-i586.cfg
epel-7-aarch64.cfg     fedora-27-ppc64le.cfg  mageia-6-x86_64.cfg
epel-7-ppc64le.cfg     fedora-27-s390x.cfg    mageia-cauldron-armv5tl.cfg
epel-7-x86_64.cfg      fedora-27-x86_64.cfg   mageia-cauldron-armv7hl.cfg
fedora-25-aarch64.cfg  fedora-28-aarch64.cfg  mageia-cauldron-i586.cfg
fedora-25-armhfp.cfg   fedora-28-armhfp.cfg   mageia-cauldron-x86_64.cfg
fedora-25-i386.cfg     fedora-28-i386.cfg     site-defaults.cfg