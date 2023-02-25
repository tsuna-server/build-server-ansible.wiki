# How to update python dependencies

```
$ cd /path/to/build-server-ansible
$ docker run --rm --volume ${PWD}:/opt/ansible --entrypoint /bin/bash -ti tsutomu/tsuna-ansible-runner
docker # cd /opt/ansible
docker # rm -rf ./venv
docker # python -m venv venv/
docker # . ./venv/bin/activate
(venv) docker # pip install --upgrade pip
(venv) docker # pip install pip-upgrader
(venv) docker # pip-upgrade ./requirements.txt
```