```sh
#!/bin/sh

set -xe
./rosfed.py  -c "Initial package" geographic_msgs
SPEC=specs/ros-geographic_msgs.spec

spectool -g  $SPEC  -C ~/rpmbuild/SOURCES
rpmbuild -ba $SPEC

RPM_ROOT=/home/dyens/rpmbuild/RPMS/noarch
sudo rpm -i $RPM_ROOT/ros-geographic_msgs-devel-noetic.0.5.6-1.fc35.noarch.rpm
```