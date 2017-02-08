The IoT Camera is a iot hardware platform for RT-Thread, therefore, many of RT-Thread RTOS evolution is involved.

## Software

0. Put most of source codes under github.

1. Use KConfig for any settings, not only in RT-Thread, but also for IoT Camera BSP.

2. Make packages management system for iot camera, such as cJSON, mqtt, lua etc.

## Hardware

0. Think about the none-sensor version.

## Progress

### IoT camera 

   - [x] IoT camera code.
   - [ ] wlan driver
   - [ ] KConfig for IoT camera
   - [ ] micropython porting.

### RT-Thread Next Generation

   - [x] select/poll API.
   - [x] Better compatibility definition for libc (between different compiler). 
   - [ ] termios API.
   - [ ] Packages System based on buildroot.
