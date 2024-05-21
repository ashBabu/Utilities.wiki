The link that explains is available [here](https://github.com/tomas789/kitti2bag/issues/44#issuecomment-506881481)


[Docker](https://github.com/tomas789/kitti2bag?tab=readme-ov-file#prefer-docker)


* `docker run -it --entrypoint "/bin/bash" -v `pwd`:/data -it tomas789/kitti2bag`
* `pip install numpy==1.12`
* `source /opt/ros/$ROS_DISTRO/setup.bash`
* `kitti2bag -t 2011_09_26 -r 0002 raw_synced` where `2011_09_26` is the name of the folder as explained in the docker link above, 