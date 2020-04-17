# 1. Regular Usage

To launch the Context-POMDP planner, simply use the following commands:
```
cd ~/catkin_ws/src/scripts
./experiment_summit.sh [arguments]
```

The `experiment_summit.sh` script supports the following arguments:
```bash
mode=$1 # driving mode: joint_pomdp (default), rollout, or gamma                                                                                                                                                                                                                                       
gpu=$2 # GPU to be used by the simulator and the planner. Default: 0                                                                       
launch_sim=$3 # whether to launch the summit simulator with the planner. Default: 1                                                                                                                                                                                         
record_bags=$4 # whether to record ros bags for the episodes. Default: 0                                                                                                                                              
s=$5 # start episode. Default:0                                                                                                                                                   
e=$6 # end episode (inclusive). Default: 0                                                                                                                                                                                                                                                                                                                                 
port=$7 # SUMMIT port. Default: 2000                                                           
```
An example usage could be:
```bash
bash experiment_summit.sh joint_pomdp 0 1 0 0 0 2000
```
Note:

By setting `launch_sim` to `0`, `experiment_summit.sh` will not launch SUMMIT. This requires SUMMIT to be running separately.

By setting `record_bags` to 1, `experiment_summit.sh` will record a ROS bag for each trials it executes. 

# 2. Usage in a Server
We have provided dockers images to conveniently launch Context-POMDP in servers for batch experiments without the need to setup independencies in the actual system.

## 2.1. Get the Setup Docker Image
Pull this docker image with the full environment setup for LeTS-Drive:
```
docker pull cppmayo/melodic_cuda10_1_cudnn7_libtorch_opencv4_ws_noentry
```

## 2.2. Build code in the Setup Docker
```
cd ~/catkin_ws/src/scripts
python launch_docker.py --image cppmayo/melodic_cuda10_1_cudnn7_libtorch_opencv4_ws_noentry
```
Inside the docker, run:
```
catkin config --merge-devel
catkin clean
catkin build
```
After successfully building your caktin workspace exit the Setup Docker with ctrl-d.

## 2.3. Get the Execution Docker Image
Now, pull the following docker image to execute Context-POMDP:
```
docker pull cppmayo/melodic_cuda10_1_cudnn7_libtorch_opencv4_ws
```

## 2.4. Launch the Driving Pipeline
The [server_pipline.py](../scripts/server_pipline.py) script supports using the system with Docker. 

The script will first launch the Execution docker container then mount three folders to this container:
* `~/catkin_ws`: for accessing your catkin workspace inside the docker container.
* `~/driving_data`: for outputting driving data (txt records and ros bag files) to the external system. (This directory should exist before mounting).
* `~/summit`: to access the PythonAPI of the SUMMIT simulator.

To achieve this run:
```
cd ~/catkin_ws/src/scripts
python server_pipline.py --gpu <gpu_id> --trials <total number of trials to run>
```
The script repeats the following process for `--trials` times: 
* launch SUMMIT on your server (outside the docker);
* instantiate a docker container. Upon launching the container, it automatically runs the `experiment_summit.sh` script to execute one round of driving and record the data in `~/driving_data` on your server. The container will be removed once the episode is finished. 

## 2.5. Get Statistics
Run:
```
cd ~/catkin_ws/src/scripts/
python statistics.py --folder ~/driving_data/result/joint_pomdp_baseline/ --flag "" --ignore "nothing"
```
to get statistics like:
```
400 filtered files found in ~/driving_data/result/joint_pomdp_baseline/
('col rate :', 0.08108108108108109)
('ave speed :', 4.530414871826855)
('dec_count:', 0.15777174703746097)
('acc_count:', 0.7209665341603037)
('mat_count:', 0.13601239876959303)
('travelled dist:', 127.19826356388717)
('travelled dist total:', 47063.35751863825)
('col rate per meter:', 0.0006374385845319102)
('col rate per step:', 0.0006871592835219204)
```
## 2.6. Visualize Driving Trajectories
Copy the search log file corresponding to a trial (e.g. pomdp_search_log-0_0_pid-56_r-2960753.txt) to your local machine with a proper display. Then run:
```
cd ~/catkin_ws/src/scripts/
python visualize_txt_data.py --file <path/to/search/log>
```
This script will animate the record using `matplotlib`.





