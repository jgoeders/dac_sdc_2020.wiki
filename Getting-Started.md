## Setup PYNQ on your Ultra96 v2 board

  * Download the board image from http://www.pynq.io/board.html
  * Follow the instructions to image the SD card at https://pynq.readthedocs.io/en/latest/getting_started/pynq_image.html.  
  * Follow the instructions to setup and connect to the board at https://ultra96-pynq.readthedocs.io/en/latest/getting_started.html.


***

**The remainder of this page has not been set up yet for the 2020 contest.**

***



## Usage
The get started, users should clone the contest repo to their Ultra96 board:

```shell
cd /home/xilinx/jupyter_notebooks
sudo git clone https://github.com/jgoeders/dac_sdc_2020.git
```
Remember the user name and password are both `xilinx` for super user.

After the above step is completed successfully, you will see a folder `dac_sdc_2020` under your 
jupyter notebook dashboard.  Open the `sample_team/dac_contest.ipynb` notebook for directions on where to begin.

## Folder Structure

1. sample_team: This folder contains files for a sample team.  This includes a <teamname>.bit and <teamname>.tcl file that defines the hardware, and a `.ipynb` jupyter notebook, and a `hw` folder that is used to create a Vivado project.

2. images: All the test images are stored in this folder.

3. result: The results includes the coordinates of the resized pictures and the frame rate of each picture.


