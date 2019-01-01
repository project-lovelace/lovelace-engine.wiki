Instructions assume you're on Ubuntu 18.10.
* `lxd init`
* `lxc launch ubuntu:18.10 tmp-container`
* `lxc exec tmp-container -- /bin/bash`
* `sudo apt update`
* `sudo apt dist-upgrade`
* `sudo apt install python3-pip`
* `pip3 install numpy`
* `sudo apt install julia`
* `sudo apt install nodejs curl`
* `curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`
* `sudo apt install -y nodejs`
* `lxc publish tmp-container --alias lovelace-image`
* `lxc image edit lovelace-image`
    * Add `description: Project Lovelace Image (20181230)` under `Properties`
* `lxc image export lovelace-image lovelace-image-20181230`
* `scp lovelace-image-20181230.tar.gz root@projectlovelace.net:/root/`
* `ssh root@projectlovelace.net`
* `lxc image import /root/lovelace-image-20181230.tar.gz`
* `lxc image alias delete lovelace-container`
* `lxc image list`
* `lxc image alias create lovelace-image <new-image-fingerprint>`
* `lxc image delete <old-image-fingerprint>`
* `lxc launch lovelace-image tmp-container`
* `lxc exec test-container -- /bin/bash`
* `python3 --version`
* `node --version`
* `julia --version`
* `python3 -c 'import numpy'`
* `ping google.com`

Addendum:
Install Python and Miniconda from https://conda.io/miniconda.html

TODO: Figure out how to get a Python installation that is dynamically linked to libpython so PyJulia works without having to use python-jl.