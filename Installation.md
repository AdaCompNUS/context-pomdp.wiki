The current repository is in progress of migrating from the Unity pedestrian simulator to SUMMIT. Some modules like the neural networks learner package are still for the old Unity simulator. For now, one can use the [existing pedestrian datasets](https://www.dropbox.com/s/bl093sneceu40fe/ped_datasets.zip?dl=0) to test imitation learning. This repository implements the full LeTS-Drive pipeline, you can easily downgrade it to perform stand-alone imitation learning or POMDP planning.

### 1 Pre-requisites
Install [CUDA 10.0](https://developer.nvidia.com/cuda-10.0-download-archive) (Note: you need to follow the [official guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) for a successful installation.)

### 2 Setup Dependencies
Download all bash scripts in the [setup](https://github.com/AdaCompNUS/Crowd-Driving/tree/mix_data/setup) folder (note: not the full repo). Then, go through the following steps to set up the dependencies:
#### 2.0 Check your apt-get
Make sure that your apt-get functions properly. Run:
```
sudo apt-get update
```
If you see an error like "The following signatures couldn't be verified because the public key is not available: NO_PUBKEY 6ED91CA3AC1160CD". It is the Nvidia-docker2 apt-key expired. You will need to run the following line to reactivate the key:
```
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | \
  sudo apt-key add -
```
#### 2.1 Install ros-melodic
To install ROS Melodic, run
```
sudo bash install_ros_melodic.sh
```
Then add the following line to the end of `~/.bashrc`:
```
source /opt/ros/melodic/setup.bash
```
Logout and login again into your account. Then type `roscd` to validate the installation. The command should navigate you to `/opt/ros/melodic/`.

#### 2.2 Prepare the catkin workspace
Run
```
cd && mkdir -p catkin_ws/src
cd catkin_ws
catkin config --merge-devel
catkin build
```
#### 2.5 Fetch the full repository
Run
```
cd ~/catkin_ws/src
git clone https://github.com/AdaCompNUS/Context-POMDP.git
cd Context-POMDP 
cd ..
mv Context-POMDP/* .
mv Context-POMDP/.git .
rm -r Context-POMDP
```
Now all ROS packages should be in `~/catkin_ws/src`.

#### <a name="fetchrepo"></a>2.6 Compile the repository
Compile packages in the workspace:
```
cd ~/catkin_ws
catkin config --merge-devel
catkin build --cmake-args -DCMAKE_BUILD_TYPE=Release
```
Then, add the following line to the end of `~/.bashrc`:
```
source ~/catkin_ws/devel/setup.bash
```
### 3 Setup the SUMMIT simulator
Download the [SUMMIT simultator](https://github.com/AdaCompNUS/summit.git). Compile from source or download a statble release. Install the simulator to `~/summit`. 
For now, the code explicitly uses this `~/summit` to find the simulator. So stick to the path for SUMMIT installation.


