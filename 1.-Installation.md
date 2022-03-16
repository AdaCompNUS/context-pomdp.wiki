**NOTE** The software has only been tested on Ubuntu.

### 1 Pre-requisites
Install [CUDA 10.0](https://developer.nvidia.com/cuda-10.0-download-archive) (Note: you need to follow the [official guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html) for a successful installation.)

### 2 Setup Dependencies
#### 2.0 Check your apt-get and Python version
Make sure that your apt-get functions properly. Run:
```
sudo apt-get update
```

**NOTE** If you have directly downloaded the release package of SUMMIT, you will need to check the supported Python versions by checking the `.egg` files under `~/summit/PythonAPI/carla/dist`. Then you need to ensure that your system is using the same versions.

#### 2.1 Install ROS-Melodic
This repo is developed with ROS-Melodic and Ubuntu 18.04. You can install ROS Melodic following the [official guide](http://wiki.ros.org/melodic/Installation/Ubuntu) or using this [script](https://github.com/AdaCompNUS/context-pomdp/blob/master/setup/install_ros_melodic.sh).

#### 2.2 Install catkin_tools
catkin_tools is used for code building in this package instead of the default catkin_make that comes with ROS. Follow the [official instructions](https://catkin-tools.readthedocs.io/en/latest/installing.html) to install it.

#### 2.3 Install Python dependencies
Fetch the requirements for [Python2](https://github.com/AdaCompNUS/context-pomdp/blob/master/setup/requirements_python2.txt) and [Python3](https://github.com/AdaCompNUS/context-pomdp/blob/master/setup/requirements_python3.txt) and install them using
```
pip/pip3 install -r requirements_python2/3.txt
```
#### 2.4 Prepare the catkin workspace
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
mv Context-POMDP/* .
mv Context-POMDP/.git .
mv Context-POMDP/.gitignore .
rm -r Context-POMDP
```
Now all ROS packages should be in `~/catkin_ws/src`.

#### <a name="fetchrepo"></a>2.4 Compile the repository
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

---

**NOTE**
For now, the current implementation explicitly uses this `~/summit` to find the simulator. So stick to the path for SUMMIT installation.

---

### 4 Customize the Motion Prediction Model
The motion model used by Context-POMDP is specified in the step function:
https://github.com/AdaCompNUS/context-pomdp/blob/6e4552c72cac3fe7b4c9f45e4bfa69a550379456/car_hyp_despot/src/planner/context_pomdp.cpp#L375-L389

Our code uses [GAMMA](https://github.com/AdaCompNUS/gamma) as the motion model (code integrated [here](context-pomdp/car_hyp_despot/src/gamma/)). However, you can freely modify the step function to use another motion model. The code should look like:
```cpp
bool ContextPomdp::Step(State &state_, double rNum, int action, double &reward,
		uint64_t &obs) const {
    ...
    \\ update the state of exo-agents 
    for (int i = 0; i < state.num; i++) 
        YourMotionModel(state.agents[i], rNum); \\ update state of each exo-vehicle
    ...
}
```
where your `YourMotionModel` should be implemented as a function with the following interface:
```cpp
    bool YourMotionModel(AgentStruct& agent_state, double rNum);
```
The function should update the agent state in place and return a boolean to indicate the success status. 
If the model is stochastic, use `rNum` as the random seed.


