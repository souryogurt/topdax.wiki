# Building in docker
Run fedora container
```sh
$ sudo docker run -ti --rm --cap-add=SYS_ADMIN fedora /bin/bash
```

Then update packets in container
```sh
$ dnf update
```

Then install required tools for building SRPM and RPM
```sh
$ dnf install rpm-build rpmlint rpmdevtools mock
```

Create packager user and add it to `mock` group:
```sh
$ adduser packager
$ usermod -a -G mock packager
```
Initialize rpm build tree:
```sh
$ su - packager
$ rpmdev-setuptree
```

# Steps
Install required tools:
```sh
sudo dnf install fedora-packager fedora-review
```
If you have no special user for building packages on your system, then create one:
```sh
sudo adduser packager
sudo usermod -a -G mock packager
```

Use this .spec file
```spec
Name:           topdax
Version:        0.1
Release:        1%{?dist}
Summary:        Simple Linux application that renders triangle using Vulkan API

License:        WTFPL
URL:            https://github.com/souryogurt/%{name}
Source0:        https://github.com/souryogurt/%{name}-%{version}.tar.gz

BuildRequires:  gcc
BuildRequires:  make
BuildRequires:  check-devel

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
rm -rf $RPM_BUILD_ROOT
%make_install

%files
%license LICENSE
%doc README.md
%{_bindir}/%{name}

%changelog
* Sun Feb 11 2018 Egor Artemov <egor.artemov@gmail.com> -               0.1 -1
- First topdax package
```

# Documents
* [How to create a GNU Hello RPM package](https://fedoraproject.org/wiki/How_to_create_a_GNU_Hello_RPM_package)
* [Creating RPM Packages with Fedora](https://fedoraproject.org/wiki/How_to_create_an_RPM_package)
* [Fedora Packaging Guidelines](https://fedoraproject.org/wiki/Packaging:Guidelines) or [Draft](https://fedoraproject.org/wiki/User:Vondruch/Draft_RawhideGuidelines)
* [Guidelines for Naming Fedora Packages](https://fedoraproject.org/wiki/Packaging:Naming)
* [Guidelines for Versioning Fedora Packages](https://fedoraproject.org/wiki/Packaging:Versioning)
* [Packaging:C and C++](https://fedoraproject.org/wiki/Packaging:C_and_C%2B%2B)
* [Packaging:Debuginfo](https://fedoraproject.org/wiki/Packaging:Debuginfo)
* [Fedora Packaging Guidelines for AppData files](https://fedoraproject.org/wiki/Packaging:AppData)
* [Packaging:SourceURL](https://fedoraproject.org/wiki/Packaging:SourceURL)
* [Packaging:WeakDepedencies](https://fedoraproject.org/wiki/Packaging:WeakDependencies)
* [Packaging:PkgConfigBuild](https://fedoraproject.org/wiki/Packaging:PkgConfigBuildRequires)
* [Hoq to check for ABI changes in a package](https://fedoraproject.org/wiki/How_to_check_for_ABI_changes_in_a_package)
* [Package Review Guidelines](https://fedoraproject.org/wiki/Packaging:ReviewGuidelines)
* [openSUSE:Build Service cross distribution howto](https://en.opensuse.org/openSUSE:Build_Service_cross_distribution_howto)
# Tools
* [RPM Package Manager](http://rpm.org/index.html)
* [mock](https://github.com/rpm-software-management/mock/wiki)
* rpmbuild
* rpmlint
* fedpkg
* check-rpaths
* [koji](https://fedoraproject.org/wiki/Koji)

# Services
* [Fedora Copr](https://copr.fedorainfracloud.org/)

> Must support:

> ARM-hfp (32-bit, little-endian, hfp for ARMv7->) (as of Fedora 20)

> x86 (32-bit for i686->) (until Fedora 25)

> x86_64 (64-bit)

> Need INSTALL and CHANGELOG

> Need manpages. The package should contain them for all executables.

> If a package contains a GUI application, then it needs also include a properly installed .desktop file.

> .desktop file requires icon

>Packages which generate log files should write out their log files in a package-specific (and package owned) directory under %{_localstatedir}/log. Unless the software being packaged rotates its own logs, it must also ship a logrotate config file to rotate its log file(s).

> If the source code of the package provides a test suite, it should be executed in the %check section, whenever it is practical to do so.

> Packages in the Fedora buildsystem are built in a mock chroot with no access to the internet. Packages must not depend or or use any network resources that they do not themselves create (i.e., for tests). In no cases should source code be downloaded from any external sources, only from the lookaside cache and/or the Fedora git repository.

```
Marking packages as installed by the group:
 @Buildsystem building group      make          shadow-utils          tar           
                                  rpm-build     findutils             bash          
                                  cpio          gzip                  sed           
                                  unzip         xz                    diffutils     
                                  gawk          which                 info          
                                  patch         coreutils             fedora-release
                                  bzip2         redhat-rpm-config     grep          
                                  gcc-c++       util-linux            gcc           
```