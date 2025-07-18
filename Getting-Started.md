### ONBOARDING 
Welcome to the Space Station OS (SSOS) onboarding guide. This page walks you through installing SSOS using either Docker (recommended) or building from source.

##  Quick Start with Docker (Recommended)

Skip setup and run a fully pre-configured ROS 2 environment in seconds using Docker.

---

###  Install Docker (if not already installed)

Follow these steps on Ubuntu 22.04:

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
````

Add your user to the `docker` group to run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker
```

Verify installation:

```bash
docker --version
```

---

### 1. Pull the Docker image

```bash
docker pull ghcr.io/space-station-os/space_station_os:latest
```

> This uses our prebuilt image with ROS 2 Humble and all SSOS packages ready to run.

---

### 2. Run the container

```bash
docker run -it --rm ghcr.io/space-station-os/space_station_os:latest
```

---

###  Troubleshooting: Image not found or authentication required?

If you encounter an error like:

* `unauthorised: authentication required`
* `manifest unknown`
* Or the image cannot be pulled for any reason

You can **build the Docker image locally** as a fallback:

```bash
git clone https://github.com/space-station-os/space_station_os.git
cd space_station_os
docker build -t space_station_os:latest .
```

Then run it:

```bash
docker run -it --rm space_station_os:latest
```

This gives you the same fully working environment without needing credentials.

---

> No ROS 2 installation required. Once inside the container, you're ready to explore Space Station OS.
---

##  Build from Source (Developer Setup)

Use this method if you want to modify or contribute to the codebase.

### Prerequisites

* **OS:** Ubuntu 22.04
* **ROS 2:** Humble Hawksbill (Desktop)
* **Tools:** `colcon`, `rosdep`, `vcstool`, and optionally Docker

Refer to the [[ROS 2 Humble installation guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html)](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) if ROS 2 is not already installed.

---

### 1. Create a ROS 2 workspace

```bash
mkdir -p ~/ssos_ws/src
cd ~/ssos_ws/src
```

### 2. Clone the repository

```bash
git clone https://github.com/space-station-os/space_station_os.git
cd space_station_os
```

### 3. Build the workspace

```bash
cd ~/ssos_ws
colcon build --symlink-install
source install/setup.bash
```

> Remember to source the workspace each time you open a new terminal ( or just add the workspace to your .bashrc)

```bash
source ~/ssos_ws/install/setup.bash
```


