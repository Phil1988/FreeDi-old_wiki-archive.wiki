There is a lot of hardware variation in the X3-series, Q1 Pro and Plus4 printers.<br>
It is almost impossible to give a complete matching config for your unique hardware combination.<br>

**This is why you need to make a backup of your exact system first, so you can always get the necessary information for your system.<br>**

Here is the background information:<br>
Qidi has released multiple batches of "same but different" printers, resulting in variations that may not be immediately apparent. <br>
They are continuously improving their printers, which is fantastic! <br>
However, they do not assign new version numbers to printers with hardware updates.<br>
For instance:<br>

- The first batch had differences in mechanics, print bed and probe (and more).
- Later batches saw updates to the toolhead or stepper drivers.
- There are different mainboards labeled as "X-4 V1.0" and "X-6 V1.0".
- Even the mainboards labeled "X-6 V1.0" vary between units.
- And definetly more that I dont know yet or they might change in the future.

## Example Differences

To illustrate, here are differences between two "X-6 V1.0" mainboards.<br>
You can find more details in [this GitHub issue](https://github.com/Phil1988/FreeDi/issues/8).

<table>
  <tr>
    <td>User's Mainboard (hypdal) - labeled "X-6 V1.0"</td>
    <td>User's Mainboard (hypdal) - FAN2</td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/39a2e324-1952-414e-8569-157eab68da2a" alt="X-6 V1.0 hypdal" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/332e6c45-1245-4425-8b89-7e3d3f1d454d" alt="Fan2 controllable" width="300"/></td>
  </tr>
  <tr>
    <td>My Mainboard - labeled "X-6 V1.0"</td>
    <td>My Mainboard - "Always On" Fan at this spot</td>
  </tr>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/968618d5-bccc-44e4-9031-ac14d640b2a1" alt="X-6 V1.0 My Mainboard" width="300"/></td>
    <td><img src="https://github.com/user-attachments/assets/3d91d49a-56ab-486f-bfc2-bc72a1e40a4c" alt="Always On Fan" width="300"/></td>
  </tr>
</table>

## Next Chapter:
[Creating a backup](https://github.com/Phil1988/FreeDi/wiki/Creating-a-backup)

<br><br>