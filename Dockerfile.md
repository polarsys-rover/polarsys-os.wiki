This is a Dockerfile that can be used to generate a container in which you can build the Yocto image.

```
FROM ubuntu:trusty

RUN rm /bin/sh && ln -s /bin/bash /bin/sh

RUN apt-get -y update && apt-get -y install \
	git \
	build-essential \
	python \
	texinfo \
	diffstat \
	gawk \
	chrpath \
	wget \
	cpio

RUN useradd -m user

USER user
WORKDIR /home/user
```

Start with:

    docker run -it -v /path/to/polarsys-os:/home/user/polarsys-os poky-build

where `/path/to/polarsys-os` is the path to the git repository on your host.  Then use the usual steps:

    $ cd polarsys-os
    $ source poky/oe-init-build-env
    $ bitbake polarsys-img