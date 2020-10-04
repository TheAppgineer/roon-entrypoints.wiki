# Roon Entrypoints

Entrypoints is a collection of Roon extensions that act as an input to your Roon system. Music from input devices like turntables, cd players and phones can be streamed to Roon zones and can use the Roon specific features like DSP.

> ℹ️ Entrypoints are Docker based extensions. They require the [Extension Manager](https://github.com/TheAppgineer/roon-extension-manager/wiki) and Docker, both running on a Linux host.

> 💡 The easiest (and cheapest) way to set this up is by using a Raspberry Pi with an input HAT, running [DietPi](https://dietpi.com/).

## Getting Music Into Roon
The only way to get music into Roon that isn't file based is via a web-radio stream (called Live Radio in Roon). The web-radio stream is hosted in the local network and can be played back on the different network devices. A disadvantage of this method is that the latency is in the seconds range, meaning that it can't be used to stream the audio of a video, as it will get way out of sync.

> ℹ️ This method was already used by the CD Player extension. Entrypoints is the replacement for this.

## The Building Blocks
Entrypoints consists out of two main parts, the Gateway and the input specific Entrypoint extensions. There should be one Gateway in the system and there can be multiple Entrypoints. You can see this architecture as a mirror of the Roon architecture, Core vs Gateway and Endpoint vs Entrypoint.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/roon-mirror.png" alt="Mirroring architectures" width="700px"/>

An example setup is shown below, Entrypoint extensions should run on the device that has the physical connection to the input device. The Gateway can be on any device that can run Docker based extensions, e.g. a (non-ROCK) Linux system running the Roon core.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/device-setup.png" alt="Example setup" width="700px"/>

Like any Roon extension, Entrypoint extensions are setup via &#9776;&rightarrow;Settings&rightarrow;Extensions in the Roon Remote.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/extensions.png" alt="Entrypoint extensions" width="700px"/>

### Entrypoint Gateway
The Gateway is the central server taking care that the incoming streams are hosted as web-radio streams to the Roon Core. One such Gateway in the network can serve multiple Entrypoint extensions.

### Entrypoint Extensions
An Entrypoint extension takes the audio from a device and sends it as a FLAC stream (lossless) to the Gateway. The currently supported input devices are soundcards (ALSA) and optical USB drives. Multiple devices in the network can act as an Entrypoint, allowing e.g. the input from multiple turntables set up throughout the house being streamed to all zones.

#### Audio Entrypoint
The Audio Entrypoint gets music via the analog or digital input of a soundcard (using ALSA sound drivers). This can be the soundcard of a Linux PC or an audio input HAT on a Raspberry Pi (e.g. HIFIBERRY DIGI+ I/O for digital or HIFIBERRY DAC+ ADC for analog). For digital inputs it is important that the Sampling setting of the extension matches that of the incoming signal (44.1 and 48 kHz are supported), as no sample rate conversion is taking place. The word length of a incoming signal can be 16 or 24 bits, but 24 bits samples will be truncated to 16 bits.

#### CD Entrypoint
The CD Entrypoint gets music via a connected USB optical drive. If this optical drive is the only available in the system then the default `/dev/cdrom` device is probably right.

## Installation and Setup
Detailed instructions for the Raspberry Pi can be found in the [Raspberry Pi Installation Guide](https://github.com/TheAppgineer/roon-entrypoints/wiki/Raspberry-Pi-Installation-Guide)

The [Introduction Video](https://youtu.be/s1dF0HL7EvQ) shows how to install and setup the Entrypoints system via the [Extension Manager](https://github.com/TheAppgineer/roon-extension-manager/wiki).