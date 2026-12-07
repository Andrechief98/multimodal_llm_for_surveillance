# LLM for Surveillance

This repository contains the software for an LLM-driven indoor surveillance system integrated with ROS, Gazebo, and TurtleBot3 robots. It includes the ROS packages, LLM interfaces, and supporting utilities used by the surveillance application.

**Prerequisites:** 
To run the application, Docker must be installed and running on your system, and a valid OpenAI API key is required to enable communication with the LLM services.

## Repository structure

```text
multimodal_llm_for_surveillance/
├── data_analysis/
├── gazebo_plugins/
├── llm_interface/
├── matlab_workspace/
├── utilities/
├── Dockerfile
├── compose.yaml
└── requirements.txt/
```
- `data_analysis/`: raw data, evalaution and computed metrics for the considered experiments.
- `gazebo_plugins/`: Additional ROS package containing custom Gazebo plugins necessary for the simulated cameras and doors in the environment.
- `llm_interface/`: LLM interfaces and application code.
- `matlab_workspace/`: script for the implemented ILP.
- `utilities/`: Utilities for ROS simulation, robot, and sensor operations.
- `Dockerfile`: Instructions for building the Docker image.
- `compose.yaml`: Configuration for orchestrating the Docker container and its services using Docker Compose.
- `requirements.txt`: Python dependencies for application.


## Run with Docker
### 1. Clone the repository

Clone the repo:

```bash
git clone https://github.com/Andrechief98/multimodal_llm_for_surveillance.git
cd multimodal_llm_for_surveillance
```

### 2. Build the image
Build the Docker image from the included `Dockerfile`:

```bash
docker build --no-cache -t llm-surveillance:latest .
```

### 3. Enable GUI access
Allow Docker containers to access the host's X11 display:
```bash
xhost +local:docker
``` 

### 4. Run the container
Start a new container and open an interactive Bash shell:
```bash
docker compose run --rm --name llm_surveillance llm_surveillance_container
```

To open additional terminals inside the **same** running container (e.g., to launch other ROS nodes):
```bash
docker exec -it llm_surveillance bash
```

> **Note:** The container is automatically removed when you exit the main shell.


## Dashboard Data Visualization

> **Note:** The Streamlit dashboard is tested and officially supported on **Google Chrome**. Using **Mozilla Firefox** may cause compatibility or rendering issues.

### Preliminary experiments:
Navigate to the `data_analysis` folder and run the Streamlit dashboard (make sure GUI access is enabled beforehand):
```bash
cd /home/ros_ws/src/multimodal_llm_for_surveillance/data_analysis/spatial_reasoning && streamlit run plot_data.py 
```
Open a new tab in **Google Chrome** and go to:

[http://localhost:8501](http://localhost:8501)

### Intruder detection experiments:
Navigate to the `data_analysis` folder and run the Streamlit dashboard (make sure GUI access is enabled beforehand):
```bash
cd /home/ros_ws/src/multimodal_llm_for_surveillance/data_analysis/intruder_detection && streamlit run plot_data.py 
```
Open a new tab in **Google Chrome** and go to:

[http://localhost:8501](http://localhost:8501)


## Simulation

### 1. Launching Gazebo
Inside the container, run:
```bash
roslaunch utilities demo_multi_robot.launch  world_id:="1"  modality:="HITL"  teleport_robots:="false"  print_rag_search:="false" llm_model:="gpt-6-luna"
```

#### Launch Parameters
You can customize the simulation by modifying the following arguments:

| Parameter | Default | Options / Description |
| :--- | :--- | :--- |
| `world_id` | `"1"` | ID of the Gazebo simulation environment (e.g., `"1"`, `"2"`). |
| `teleport_robots` | `"false"` | Set to `"true"` to instantly teleport robots instead of navigating. |
| `print_rag_search` | `"false"` | Set to `"true"` to print RAG retrieval logs in the terminal. |
| `llm_model` | `"gpt-6-luna"` | OpenAI model name to use (e.g., `"gpt-6-luna"`, `"gpt-4o"`). |


### 2. Start the Chainlit application (LLM interface)
Open a new terminal in the container:
```bash
cd /multimodal_llm_for_surveillance/llm_interface/src
chainlit run llm_ros_interface.py --host 0.0.0.0 --port 8000
```
Once the application starts, open the following address in your browser:

[http://localhost:8000](http://localhost:8000)
