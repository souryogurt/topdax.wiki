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