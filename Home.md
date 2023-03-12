# Welcome to the TurntableToROON wiki!

This Wiki explains one way to send an audio stream from a turntable to ROON.

We will be using the Roon Entrypoints extension.

In a related [post](https://github.com/guussie/MACtoRoon/wiki) we describe in detail how to create an Entrypoint for sending audio from an Apple device to Roon using Airplay, so that the output of the turntable can be played on any Roon device in the home.

These setup instructions can also be found in other places, but while following those instructions I have encountered problems for which no solutions were provided. You will find these problems plus the relevant solutions and hints in this Wiki.

The main software used that makes all this possible is Roon Entrypoints (which includes Roon Extension Manager) that can be found [here](https://github.com/TheAppgineer/roon-entrypoints).

The hardware I have used is the [HifiBerry DAC+ADC Pro](https://www.hifiberry.com/shop/boards/hifiberry-dac-adc-pro/). I have chosen the Pro version because people in the fora reported results with good sound quality.

The Raspberry Pi I have used for this project is the Raspberry Pi 3 B+. It is preferable to use a wired ethernet connection and in these instructions I assume that that's what you are using. In case you want to use a wireless connection with your Raspberry Pi, please check the instructions for the MACtoRoon project.

Download the appropriate image for your version of Raspberry Pi from [DietPi](www.dietpi.com). Use the 32-bit version.

Transfer the image to a Micro SD card using Balena Etcher. Once the transfer is done, remove the card from your computer.

Attach the HifiBerry HAT DAC, put the Micro SD card in the RPI, connect to a router using an ethernet cable and start it up.

You need to find the IP address of your RPi. I will not cover that process here. Once you know the IP address, log into the RPI:

   `ssh root@xxx.xxx.xxx.xxx`

Password is "dietpi".

Follow all instructions and wait for the setup to finish. You will be asked to change the default passwords, and it is a good idea to do this.

First you need to configure the RPi:

   `dietpi-config`

Select `2. Audio Options`.

Press "Enter" to enable ALSA sound.

Choose the HifiBerry DAC+ADC Pro as your sound card. Select "Back", then select `6. Security Options`. Choose and appropriate "Hostname" for your device. Select "Exit".

Now select "Browse Software", locate "Roon Extension Manager" and confirm by tapping the space bar. Do the same for "Docker Compose".

Confirm. In the menu, move to "Install" and let the software install.

Once the software is installed, reboot the RPi.

   `reboot`

Now we need to setup Roon. Open Roon on any device, click the "Menu" and select "Extensions".

You should now see the "Roon Extension Manager".

Select `Settings`. Install the Entrypoint Gateway, then install the Audio Entrypoint.

In case you are running an instance of Roon Entrypoints on another Raspberry Pi and you have installed the Entrypoint Gateway there, you don't need to set it up again. Just install the Audio Entrypoint. Check the Roon Entrypoints Installation Guide in case you get lost. 

In case you have another instance of Roon Extension Manager running with Entrypoint Gateway activated, the need to enter the IP address of the Gateway in this dialog box. If this is the only instance of Roon Entrypoints, you can leave the default settings.
 
Now you can select "Save".

The last thing you need to do is to create a Radio Station through which the AirPlay audio stream will be played. The process is explained in the Roon Entrypoints Installation Guide, but here it is again:

Open Roon on any device. Select "Settings", then "Extensions", locate the "Roon Entrypoint" and click "Settings". Locate the Station URL and copy it to the clipboard. Click "Cancel".

Select "My Live Radio" in "My Library" and click on "Add station". Now click "Add station URL". Now paste the URL that you copied from the Roon Entrypoint Dialog and click "Save". In case you get an error, you may have to activate the Roon Entrypoint or actually play a stream to the HifiBerry ADC.

**Note that you need to create a separate Radio station for each Entrypoint you create.**

You can now play a vinyl record to the EntryPoint you have created. In Roon, choose the Radio station you just created and play from there.

**Special notes:**

### Connecting the HAT

The HifiBerry DAC+ADC Pro has both a DAC and an ADC (Analog to Digital Converter). The DAC has an output: the two RCA connectors on the board. The ADC has an input and this is the 3.5mm connector on the board. Connect the output of your turntable preamplifier to the ADC input of the HifiBerry board.

<img width="674" alt="image" src="https://user-images.githubusercontent.com/2110909/224563529-d2296b76-e0eb-401e-9942-e7b1307a5638.png">

### Turntable connection & possible synchronisation limitations

The turntable requires a special pre-amplifier that converts the RIAA signal with which the vinyl record has been produced.

Some turntables have this preamplifier built-in, but most will require a separate preamplifier.

You can use the preamplifier of one of the hifi systems you own. In that case, you can connect the line-out from the system to the HifiBerry DAC+ADC and you can play the sound through your system. However, in that case you cannot use that system as a Roon player. Playing the stream through other Roon players in your home is possible but there will be a synchronisation issue between your main system and the other systems caused by buffering.

If you want to play the vinyl to all your systems without synchronisation issues, you will require a separate preamplifier with RIAA correction.
 
