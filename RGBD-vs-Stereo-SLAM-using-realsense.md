* RGBD SLAM with IR emitter ON (`SetParameter(name='depth_module.emitter_enabled', value=1)`) performs well in **indoor**, **textureless**, **short-range** (IR range is typically 3-5m), in **slow motion** systems. RGB camera uses a Rolling Shutter which records the image line-by-line. If your robot turns fast, bumps over rough terrain, or is mounted on a vibrating drone, the RGB image suffers from the "jello effect" (wobbly, warped lines). This spatial distortion completely breaks feature tracking. Rtabmap launch file](https://github.com/introlab/rtabmap_ros/blob/ros2/rtabmap_examples/launch/realsense_d400.launch.py)
* Stereo SLAM with IR emitter OFF performs well in outdoors, fast motion (drones), large distances. Infrared cameras use a Global Shutter, meaning they capture the entire frame at the exact same microsecond.
* Realsense camera can be launched as 
```
realsense_camera_node = Node(
        name='camera',
        namespace='',
        package='realsense2_camera',
        executable='realsense2_camera_node',
        parameters=[{
            'enable_infra1': False,
            'enable_infra2': False,
            'enable_color': True,
            'enable_depth': True,
            'align_depth.enable': True,
            'enable_sync': True,
            'depth_module.emitter_enabled': 1,  # <-- 1 = IR enabled, 0 = IR disabled
            'depth_module.depth_profile': '640,360,60',
            'rgb_camera.color_profile': '640,360,60',
            'depth_module.enable_auto_exposure': True,
            'rgb_camera.enable_auto_exposure': True,
            'enable_gyro': False,
            'enable_accel': False,
            # Disable filters that add latency
            'decimation_filter.enable': False,
            'spatial_filter.enable': False,
            'temporal_filter.enable': False,
            'hole_filling_filter.enable': False,
        }],
    )
```