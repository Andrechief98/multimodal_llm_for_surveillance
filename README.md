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
- `data_analysis/`: Data analysis components.
- `gazebo_plugins/`: Additional ROS package containing custom Gazebo-related services.
- `llm_interface/`: LLM interfaces and application code.
- `matlab_workspace/`: MATLAB workspace containing scripts, models, and related files.
- `utilities/`: Utilities for ROS simulation, robot, and sensor operations.
- `Dockerfile`: Instructions for building the development environment image.
- `compose.yaml`: Configuration for orchestrating the application and its services using Docker Compose.
- `requirements.txt`: Python dependencies used by the application.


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
docker compose run --rm llm_surveillance_container 
```
The container is automatically removed when you exit the shell.

## Data visualization
### Preliminary experiments:
Navigate to data_analysis folder and run Streamlit dashboard on web browser (enable GUI access before)
```bash
cd /home/ros_ws/src/mutltimodal_llm_for_surveillance/data_analysis/spatial_reasoning && streamlit run plot_data.py 
```
Open a new page in the browser to the link:

[http://localhost:8501](http://localhost:8501)

### Intruder detection experiments:
Navigate to data_analysis folder and run Streamlit dashboard on web browser (enable GUI access before)
```bash
cd /home/ros_ws/src/mutltimodal_llm_for_surveillance/data_analysis/intruder_detection && streamlit run plot_data.py 
```
Open a new page in the browser to the link:

[http://localhost:8501](http://localhost:8501)



## Simulation

### 1. Launching Gazebo
Inside the container, run:
```bash
roslaunch utilities demo_multi_robot.launch
```

### 2. Start the Chainlit application (LLM interface)
Open a new terminal in the container:
```bash
cd /llm_for_surveillance/llm_interface/src
chainlit run surveillance_supervisor_app.py --host 0.0.0.0 --port 8000
```
Once the application starts, open the following address in your browser:

[http://localhost:8000](http://localhost:8000)
