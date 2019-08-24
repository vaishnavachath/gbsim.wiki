This is a Google Summer of Code 2019 project under BeagleBoard.org Foundation aimed at :  

1. setting up Greybus Simulator and bringing support for [MikroElektronika Clickboards](https://www.mikroe.com/click) through [Greybus](https://lwn.net/Articles/715955/)
2. writing Greybus manifests for different Mikroelektronika Clickboards and provide a straightforward way for adding support for new Click boards

## Project Details 

**Code** : [GBSIM](https://github.com/vaishnav98/gbsim) , [manfiesto & insclick/rmclick Utilities](https://github.com/vaishnav98/manifesto) , [Mikrobus Kernel Driver](https://github.com/vaishnav98/mikrobus_device)<br>
**Mentors** : Jason Kridner,  Ravi Kumar Prasad <br>
**GSoC Project Page** : https://summerofcode.withgoogle.com/projects/#5996499987595264 <br>
**Project Blog** : https://vaishnav98.github.io/GSoC19/ <br>
**Project Final Video** : TBA <br>
**Project Intro Video** : https://www.youtube.com/watch?v=QtzHhAFE0SE <br>


## Introduction

![click-boards-mikroe-x-9e3](https://user-images.githubusercontent.com/37137606/63642335-5ce28f80-c6db-11e9-8e86-08fee8ba398b.jpg)

Click boards are a flagship hardware product line of MikroElektronika with over 600 add-on boards ranging from wireless connectivity clicks to Human Machine Interface clicks for interfacing with peripheral sensors or transceivers. Most of the Click boards use the common protocols like SPI, I2C or UART to communicate with the Beaglebone and thus the support for them now is accomplished via device tree overlays via the bb.org-overlays repository. This requires /boot/uEnv.txt to be modified to load the drivers at boot, requiring at least one reboot to enable the support in a potentially error-prone way.

This project aims to bring in partial hotplug support for click boards through the [Greybus](https://lwn.net/Articles/715955/) Subsytem. Click Board support through Greybus uses the [Greybus Simulator](https://github.com/projectara/gbsim) to simulate the AP(Application Processor) bridge and other endpoints required for greybus, once the Greybus Simulator(gbsim) is setup then simply copying a conformant manifest blob to the hotplug-module directory of the gbsim will create virtual interfaces/buses(SPI/I2C/UART/GPIO) corresponding to the manifest with the required device drivers loaded. The Greybus Simulator also takes care of the routing of the transfers from the greybus virtual interfaces/buses to the corresponding physical interfaces on the beaglebone thus enabling support for a Click board connected to a [mikrobus](https://www.mikroe.com/mikrobus) socket on the board.

The ```insclick```/```rmclick``` command line utilities help in loading/unloading clicks by handling things like copying the correct manifest blob, setting the pinmux and device instantiation.Thus insclick/rmclick utilities along with a Greybus Simulator(gbsim) instance makes click board support as easy as : 
```
sudo insclick oledc(clickname) p1(portname) : for loading the OLED C click on the mikrobus port 1
sudo rmsclick oledc(clickname) p1(portname) : for unloading the OLED C click from the mikrobus port 1
```

**Project Status**

| GBSIM Features  | Supported Clicks | User Experience |
| -------------  | -------------  | ------------- |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Fix Issues with GBSIM  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) OLED C Click  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) insclick/rmclick utilities |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) GBSIM Install and Start Scripts  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) MPU9DOF Click | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Examples for each supported click, Techlab Cape Examples |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) GBSIM Instance for each mikrobus port  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Weather Click | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Makecode Integration |
|  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) OLEDB Click | |
|  | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) MicroSD Click | |
|  | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) ETH Click | |
|  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) RTC6 Click | |
|  | ![#00ff00](https://placehold.it/15/00ff00/000000?text=+) Temp&Humidity  Click | |
|  | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) Waveform Click | |
|  | ![#f7ff28](https://placehold.it/15/f7ff28/000000?text=+) GNSS Click | |
|  | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+) Ultrasonic 2 Click | |
|  |  |  |
| ![#00ff00](https://placehold.it/15/00ff00/000000?text=+)  **Completed** | ![#f7ff28](https://placehold.it/15/f7ff28/000000?text=+) **Hardware Not available** | ![#7f8287](https://placehold.it/15/7f8287/000000?text=+)  **Not Completed**|

<br>

## Trying Out the Project

### Greybus Simulator(GBSIM)
### Manifesto and insclick/rmclick utilities
### Mikrobus Kernel Module
### Running GBSIM and Trying out different clicks

## How it works
## Adding Support for new Clicks

## Makecode and Bonescript Integration


## Known Issues

* GBSIM Exit Issue : The Greybus Simulator when interrupted does not exit cleanly ([GBSIM ISSUE #3](https://github.com/vaishnav98/gbsim/issues/3))
* Two Clicks both of the display category or platform category will not work together, currently separate kernel modules like [fbtft_device](https://github.com/beagleboard/linux/blob/4.14/drivers/staging/fbtft/fbtft_device.c) and [mikrobus_device](https://github.com/vaishnav98/mikrobus_device) are used to instantiate the devices with additional platform data which can handle only a single device at a time
* Beaglebone Black Mikrobus Cape Port 3 and 4 does not work for SPI Clicks, these ports has GPIOs as SPI_CS and thus requires a separate device tree overlay for the corresponding spidev entries to appear.

## Conclusion

I would like to thank all the Mentors and Org Admins under BeagleBoard.org Foundation, specially Jason Kridner for the continued support and guidance to improve the project.I would also like to thank Matt Porter(mdp), Christopher Friedt(cfriedt) and Greg KH from the community for their suggestions and support.This project has been a wonderful learning experience for me, some of the goals of the project has not been achieved completely and I hope to contribute to achieve those goals after GSoC.Also would like to thank Google for putting up such a wonderful opportunity for students. 

## Additional Details

* [**Project Proposal**](https://elinux.org/BeagleBoard/GSoC/2019Proposal/clickboard-support-under-greybus)
* [**Weekly Project Report Thread**](https://groups.google.com/forum/m/#!topic/beagleboard-gsoc/G2j5KlvcHso)
* [**Greybus Dev Mailing List Thread**](https://lists.linaro.org/pipermail/greybus-dev/2019-July/000789.html)
* [**GBSIM Techlab Cape Examples**](https://github.com/vaishnav98/gbsim-techlab-examples)
* [**Beaglebone Makecode**](https://github.com/vaishnav98/pxt-beaglebone)
* [**Beaglebone Makecode Clickboards +Techlab Cape Examples Demonstration Video**](https://www.youtube.com/watch?v=mq6KB4CttNE)
* [**GBSIM Techlab Cape Examples Demonstration Video**](https://www.youtube.com/watch?v=f8NztEJGuHE)
* [**PocketBeagle I2C Click Demonstration Video**](https://www.youtube.com/watch?v=whIGYdYAMmk)
* [**Beaglebone Black I2C Click Demonstration Video**](https://www.youtube.com/watch?v=YVLsSoRXCZQ)
* **IRC nickname**: vaishnav98_ (#beagle-gsoc, #beagle)
               

