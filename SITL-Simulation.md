### Clone PX4

```
git clone https://github.com/CUHK-UAS-FUNDAMENTAL/PX4-Autopilot.git
git checkout -b mav.sitl
git submodule update --init --recursive
bash ./PX4-Autopilot/Tools/setup/ubuntu.sh
```

### Build PX4
```
make px4_sitl gazebo-classic
```