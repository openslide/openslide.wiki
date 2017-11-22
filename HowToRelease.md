## OpenSlide
1. Check [Buildbot](https://buildbot.openslide.org/waterfall) for build and test failures.  Check all mosaics.
1. Update `CHANGELOG.txt`, version in `configure.ac` and libtool `-version-info` in `Makefile.am`
1. Create and push signed tag
1. `git clean -dxf && autoreconf -i && ./configure && make distcheck`
1. Attach release notes to [GitHub release](https://github.com/openslide/openslide/releases) and upload tarballs
1. Update openslide-winbuild
1. Update website: `_data/releases.yaml`, `_includes/news.markdown`, `api/`
1. [Start a build of the demo site](https://buildbot.openslide.org/builders/retile)
1. Send mail to -announce and -users
1. Update Fedora package
1. Update MacPorts package

## OpenSlide Java
1. Run test build and `make distcheck`
1. Update `CHANGELOG.txt` and version in `configure.ac`
1. Create and push signed tag
1. `git clean -dxf && autoreconf -i && ./configure && make distcheck`
1. Attach release notes to [GitHub release](https://github.com/openslide/openslide-java/releases), set pre-release flag, and upload tarballs
1. Update openslide-winbuild
1. Update website: `_data/releases.yaml`, `_includes/news.markdown`
1. Send mail to -announce and -users

## OpenSlide Python
1. Update `CHANGELOG.txt` and version in `openslide/_version.py`
1. Create and push signed tag
1. [Launch AppVeyor build](https://ci.appveyor.com/project/OpenSlide/openslide-python)
1. `git clean -dxf && mkdir dist`
1. Download wheels from each build job into `dist` directory
1. `python setup.py register sdist`
1. `twine upload dist/*`
1. Recompress tarball with `xz`
1. Attach release notes to [GitHub release](https://github.com/openslide/openslide-python/releases); upload tarballs and wheels
1. `python setup.py build_sphinx` and copy `build/sphinx/html/` to website `api/python/`
1. Update website: `_data/releases.yaml`, `_includes/news.markdown`
1. Send mail to -announce and -users
1. Update Fedora package
1. Update MacPorts package

## openslide-winbuild
1. Update software versions and push
1. If releasing updated Windows binaries for an *existing* OpenSlide release, start [wintest](https://buildbot.openslide.org/waterfall?tag=wintest) builds against the corresponding OpenSlide tag and wait for them to finish
1. [Start a winbuild-release build](https://buildbot.openslide.org/builders/winbuild-release) and wait for it to finish
1. Download release artifacts from the `zip` links on the build's status page
1. Test binaries with Wine
1. Create and push signed tag
1. Attach OpenSlide and OpenSlide Java versions to [GitHub release](https://github.com/openslide/openslide-winbuild/releases); upload release artifacts
1. Update website: `_data/releases.yaml`, maybe `_includes/news.markdown`
1. Possibly send mail to -announce and -users

## After a Python major release
1. [Add two new build matrix groups](https://ci.appveyor.com/project/OpenSlide/openslide-python/settings/environment) to AppVeyor job with appropriate PYTHON variables
1. [Select the original OpenSlide Python release build](https://ci.appveyor.com/project/OpenSlide/openslide-python/history) in AppVeyor, then click "Rebuild Commit"
1. In OpenSlide Python checkout, `git checkout v<version> && git clean -dxf && mkdir dist`
1. Download wheels _from new build jobs only_ into `dist` directory
1. `twine upload dist/*`
1. Upload new wheels to [GitHub release](https://github.com/openslide/openslide-python/releases)
1. [Download new AppVeyor YAML](https://ci.appveyor.com/project/OpenSlide/openslide-python/settings/yaml) and commit it to `openslide-automation/appveyor/openslide-python.yml`
1. Update MacPorts package
1. Update website: Python 3 versions in `download/index.markdown`