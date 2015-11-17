1)  Use RetroPie-Setup to build pcsx-rearmed from source.  
Edit `/home/pi/RetroPie-Setup/scriptmodules/libretrocores/lr-pcsx-rearmed.sh`  
and change the git URL to use this repo: `https://github.com/phaseIV/pcsx_rearmed.git`  
  
***

2)  Use these settings to remap the neGcon button values.  
(here the neGcon is connected to the raspberry with a Twin USB converter)  

`/opt/retropie/configs/all/retroarch-joypads/TwinUSBJoystick.cfg`

> input_device = "Twin USB Joystick"  
> input_driver = "udev"  
> input_r_y_plus_axis = "-1"  
> input_r_x_minus_axis = "-0"  
> input_l1_axis = "-2"  
> input_l2_axis = "-2"  
> input_start_btn = "9"  
> input_exit_emulator_btn = "9"  
> input_up_btn = "h0up"  
> input_r_y_minus_axis = "+1"  
> input_a_btn = "1"  
> input_b_btn = "0"  
> input_x_btn = "0"  
> input_y_btn = "1"  
> input_reset_btn = "0"  
> input_down_btn = "h0down"  
> input_r1_btn = "7"  
> input_r2_btn = "7"  
> input_r_btn = "7"  
> input_right_btn = "h0right"  
> input_state_slot_increase_btn = "h0right"  
> input_left_btn = "h0left"  
> input_state_slot_decrease_btn = "h0left"  
> input_r_x_plus_axis = "+0"  
  
***

3)  Set pcsx-rearmed to emulate a neGcon device.

Activate RetroArch RGui during emulation and select:  
Quick Menu -> Core Options -> Pad 1 Type -> negcon
  
  
***

Tested with a clean RetroPie image. (retropie-v3.2.1-rpi2.img)  
Confirmed working games:  
Wipeout  
Wipeout 2097  

