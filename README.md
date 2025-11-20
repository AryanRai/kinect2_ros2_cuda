# Kinect2 ROS2 with CUDA Support

A fork of [kinect2_ros2](https://github.com/krepa098/kinect2_ros2) with critical bug fixes and CUDA acceleration support for ROS2 Jazzy.

> **Note**: This is a fork of krepa098's kinect2_ros2, which itself is a ROS2 port of the original [iai_kinect2](https://github.com/code-iai/iai_kinect2) package.

## What's Fixed in This Fork

### ✅ Critical Bug Fixes (v1.0.0)

1. **CPU Registration Fixed**
   - Added `DEPTH_REG_CPU` definition to kinect2_bridge
   - Fixes "CPU registration is not available!" error
   - Bridge now properly uses Eigen3-based CPU registration

2. **Library Linking Fixed**
   - Fixed libfreenect2 linking with proper library directories
   - Added include directories for freenect2 headers
   - Resolves "cannot find -lfreenect2" linker errors

3. **OpenGL Conflict Fixed**
   - Changed default depth_method from "default" to "cpu"
   - Fixes GLX BadAccess errors on some systems
   - More compatible across different GPU configurations

### 🚧 Planned Features

- **CUDA Acceleration**: GPU-accelerated depth registration (in progress)
- **OpenCL Support**: Alternative GPU acceleration
- **Performance Monitoring**: Built-in metrics and profiling
- **Better Calibration**: Improved calibration workflow

## Performance

### Current (CPU Mode - Working)
- **Depth Processing**: ~0.45ms (~2200Hz internal)
- **Publishing Rate**: ~15Hz depth, ~30Hz color
- **Latency**: ~20-30ms
- **Status**: ✅ Fully functional

### Target (CUDA Mode - In Development)
- **Depth Processing**: ~0.1ms (~10000Hz internal)
- **Publishing Rate**: ~30Hz depth, ~30Hz color
- **Latency**: ~10-15ms
- **Speedup**: ~4.5x faster

## Quick Start

### Prerequisites
- ROS2 Jazzy (or Humble)
- Ubuntu 24.04 (or 22.04)
- Kinect v2 sensor
- libfreenect2 installed

### Install

```bash
# Install dependencies
sudo apt install ros-jazzy-cv-bridge ros-jazzy-image-transport \
                 ros-jazzy-depth-image-proc libeigen3-dev

# Clone this fork
cd ~/ros2_ws/src
git clone https://github.com/AryanRai/kinect2_ros2_cuda.git

# Build
cd ~/ros2_ws
source /opt/ros/jazzy/setup.bash
colcon build --packages-select kinect2_registration kinect2_bridge \
  --symlink-install --cmake-args -DCMAKE_BUILD_TYPE=Release
```

### Run

```bash
# Launch bridge
ros2 launch kinect2_bridge kinect2_bridge_launch.yaml

# Check topics
ros2 topic list | grep kinect2
```

## Documentation

- **[QUICKSTART.md](QUICKSTART.md)** - Get running in 10 minutes
- **[BUILD_GUIDE.md](BUILD_GUIDE.md)** - Detailed build instructions
- **[CHANGELOG.md](CHANGELOG.md)** - All changes from original

## Topics Published

- `/kinect2/sd/*` - SD resolution (512x424)
- `/kinect2/qhd/*` - QHD resolution (960x540) ⭐ Recommended for SLAM
- `/kinect2/hd/*` - HD resolution (1920x1080)
- `/kinect2/qhd/points` - Point cloud

## Changes from Original

See [CHANGELOG.md](CHANGELOG.md) for detailed changes.

**Summary**:
- Fixed CPU registration (added DEPTH_REG_CPU definition)
- Fixed libfreenect2 linking
- Changed to CPU mode by default (avoids GLX errors)
- Added comprehensive documentation
- Tested on ROS2 Jazzy

## Comparison

| Feature | Original kinect2_ros2 | This Fork |
|---------|----------------------|-----------|
| CPU Registration | ❌ Broken | ✅ Working |
| GLX Errors | ❌ Present | ✅ Fixed |
| Documentation | ⚠️ Basic | ✅ Comprehensive |
| CUDA Support | ❌ Disabled | 🚧 In Progress |
| Tested on Jazzy | ⚠️ Unknown | ✅ Yes |

## Contributing

Contributions welcome! This fork aims to:
1. Fix critical bugs in the original
2. Add CUDA acceleration
3. Improve documentation
4. Maintain compatibility with upstream

## Credits

- **Original iai_kinect2**: Thiemo Wiedemeyer
- **ROS2 Port**: krepa098
- **This Fork**: AryanRai (bug fixes, CUDA support, documentation)

## License

Apache-2.0 (same as original)

## Links

- **This Fork**: https://github.com/AryanRai/kinect2_ros2_cuda
- **Upstream**: https://github.com/krepa098/kinect2_ros2
- **Original**: https://github.com/code-iai/iai_kinect2
- **libfreenect2**: https://github.com/OpenKinect/libfreenect2
