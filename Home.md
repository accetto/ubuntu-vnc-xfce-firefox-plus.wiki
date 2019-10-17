# Headless Ubuntu/Xfce container with VNC/noVNC and configurable Firefox

Updated: 2019-04-29

## accetto/ubuntu-vnc-xfce-firefox-plus

[Docker Hub][this-docker] - [Git Hub][this-github] - [Changelog][this-changelog]

***

This repository contains resources for building a Docker image based on [Ubuntu][docker-ubuntu] with [Xfce][xfce] desktop environment, **VNC**/[noVNC][novnc] servers for headless use and the current [Firefox][firefox] web browser with pre-configuration support.

The image can be successfully built and used on Linux, Windows, Mac and NAS devices. It has been tested with [Docker Desktop][docker-desktop] on [Ubuntu flavours][ubuntu-flavours], [Windows 10][docker-for-windows] and [Container Station][container-station] from [QNAP][qnap].

The pre-built and regularly maintained images are contained in the [Docker repository][accetto-docker].

For the basic description check the project's [README][this-readme] and [CHANGELOG][this-changelog] files.

If you have found a problem or you just have a question, please check the [Issues][this-issues] and the [Troubleshooting](troubleshooting), [FAQ](frequently-asked-questions) and [HOWTO](how-to) sections first. Please do not overlook the closed issues.

If you do not find a solution, you can file a new issue. The better you describe the problem, the bigger the chance it'll be solved soon.

*Remark:* The resources for building images with default [Firefox][firefox] installation have been moved to the separate GitHub repository [accetto/ubuntu-vnc-xfce-firefox][accetto-github-ubuntu-vnc-xfce-firefox]. The resources for building base images are in the GitHub repository [accetto/ubuntu-vnc-xfce][accetto-github-ubuntu-vnc-xfce]. Each repository has also its own Wiki.

<!-- References -->
<!-- spell-checker:disable -->

[this-docker]: https://hub.docker.com/r/accetto/ubuntu-vnc-xfce-firefox-plus/
[this-github]: https://github.com/accetto/ubuntu-vnc-xfce-firefox-plus
[this-changelog]: https://github.com/accetto/ubuntu-vnc-xfce-firefox-plus/blob/master/CHANGELOG.md
[this-readme]: https://github.com/accetto/ubuntu-vnc-xfce-firefox-plus/blob/master/README.md
[this-issues]: https://github.com/accetto/ubuntu-vnc-xfce-firefox-plus/issues

[accetto-github]: https://github.com/accetto/
[accetto-docker]: https://hub.docker.com/u/accetto/

[accetto-github-ubuntu-vnc-xfce]: https://github.com/accetto/ubuntu-vnc-xfce
[accetto-github-ubuntu-vnc-xfce-firefox]: https://github.com/accetto/ubuntu-vnc-xfce-firefox

[docker-ubuntu]: https://hub.docker.com/_/ubuntu/

[docker-for-windows]: https://hub.docker.com/editions/community/docker-ce-desktop-windows
[docker-desktop]: https://www.docker.com/products/docker-desktop

[ubuntu-flavours]: https://www.ubuntu.com/download/flavours

[qnap]: https://www.qnap.com/en/
[container-station]: https://www.qnap.com/solution/container_station/en/

[firefox]: https://www.mozilla.org
[novnc]: https://github.com/kanaka/noVNC
[xfce]: http://www.xfce.org
