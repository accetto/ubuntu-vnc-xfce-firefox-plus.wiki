<!-- markdownlint-disable MD002 -->
<!-- markdownlint-disable MD026 -->
<!-- markdownlint-disable MD041 -->

Updated: 2018-10-29

#### Table of content

- [What ports are exposed?](#what-ports-are-exposed)
- [What volumes can be be used?](#what-volumes-can-be-be-used)
- [What Ubuntu version is installed?](#what-ubuntu-version-is-installed)
- [What Firefox version is installed?](#what-firefox-version-is-installed)
- [Is running in foreground supported?](#is-running-in-foreground-supported)

## What ports are exposed?

Containers created from the images expose the following **TCP** ports:

- port **5901** is used for access via a VNC viewer (e.g. [TigerVNC](http://tigervnc.org/) or [TightVNC](http://www.tightvnc.com))
- port **6901** is used for access via a web browser with HTML5 support (noVNC)

[TOC](#table-of-content)

## What volumes can be be used?

The images do not create or use any external volumes by default. However, the following folders make good mounting points:

- /home/headless/Documents/
- /home/headless/Downloads/
- /home/headless/Music/
- /home/headless/Pictures/
- /home/headless/Public/
- /home/headless/Templates/
- /home/headless/Videos/

The following mounting point is specific to Firefox:

- /home/headless/.mozilla

Both *named volumes* and *bind mounts* can be used. More about volumes can be found in [Docker documentation][docker-doc-managing-data].

[TOC](#table-of-content)

## What Ubuntu version is installed?

You can check the actual Ubuntu version installed in the container by typing the following command into the terminal window:

```bash
lsb_release -a
```

The output will look similar to this:

```text
No LSB modules are available.
Distributor ID: Ubuntu
Description: Ubuntu 18.04 LTS
Release: 18.04
Codename: bionic
```

[TOC](#table-of-content)

## What Firefox version is installed?

You can check the Firefox version installed in the container by typing the following command into the terminal window:

```bash
firefox -v
```

The output will look similar to this:

```text
Mozilla Firefox 60.0.1
```

[TOC](#table-of-content)

## Is running in foreground supported?

Yes, containers created from this image can be used running in foreground (interactively). They even support several start-up options. Check the [HOWTO](how-to) page for more information.

[TOC](#table-of-content)

<!-- References -->
<!-- spell-checker:disable -->

[docker-doc-managing-data]: https://docs.docker.com/storage/
