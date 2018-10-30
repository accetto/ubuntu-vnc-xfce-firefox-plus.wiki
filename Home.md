# Headless Ubuntu/Xfce containers with VNC/noVNC and configurable Firefox

## accetto/ubuntu-vnc-xfce-firefox-plus

[Docker Hub][this-docker] - [Git Hub][this-github] - [Changelog][this-changelog]

***

This repository contains resources for building Docker images based on [Ubuntu][docker-ubuntu], with [Xfce][xfce] desktops, headless **VNC**/[noVNC][novnc] environments and the current [Firefox][firefox] web browser with pre-configuration support.

These images can be successfully built and used on Linux, NAS devices and Windows.

They have been tested with [Docker CE][docker-ce] on [Ubuntu flavours][ubuntu-flavours], with [Container Station][container-station] on a NAS from [QNAP][qnap] and with [Docker for Windows][docker-for-windows] on Windows 10.

The pre-built and regularly maintained images are contained in the [Docker repository][accetto-docker].

For the basic description check the project's [README][this-readme] and [CHANGELOG][this-changelog] files.

If you have a problem or a question, please check the repository [Issues][this-issues] and the [Troubleshooting](troubleshooting), [FAQ](frequently-asked-questions) and [HOWTO](how-to) pages first. Please do not overlook the closed issues.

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

[docker-for-windows]: https://docs.docker.com/docker-for-windows/
[docker-ce]: https://docs.docker.com/install/

[ubuntu-flavours]: https://www.ubuntu.com/download/flavours

[qnap]: https://www.qnap.com/en/
[container-station]: https://www.qnap.com/solution/container_station/en/

[firefox]: https://www.mozilla.org
[novnc]: https://github.com/kanaka/noVNC
[xfce]: http://www.xfce.org
