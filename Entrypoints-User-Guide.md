This page describes the setup and usage of the different parts of the Entrypoints system. It assumes that the Entrypoint extensions have already been installed, refer to the Install Guide if this isn't the case yet.

> ℹ️ Extensions can be accessed via the hamburger menu of your Roon Remote: ☰→Settings→Extensions

### Entrypoint Gateway
There should be one Gateway running in the local network, it provides the different audio streams to the Roon Core.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/gateway-status.png" alt="Gateway status"/>

#### Setup
There is no specific setup for the Gateway. The status message reports its IP address, this might be required information for the setup of the Entrypoint that captures the music.

#### Usage
The streams currently playing in the network can be viewed by clicking the link of the Entrypoint Gateway.

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/active-streams.png" alt="Active streams" width="800px"/>

### Stream Setup
* Enable the Entrypoint you want to stream from and open its Settings
* Set the Gateway IP to the address that is reported by the Gateway Entrypoint (the default 127.0.0.1 (i.e. localhost) can remain if the Gateway and the Entrypoint you are setting up run on the same device)
* Copy the text in the Station URL input field (this is provided to avoid the typing)
* Select Save if the Gateway IP was changed

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/station-url.png" alt="Station URL" width="500px"/>

* Open the Settings again and select Start from the Broadcast pulldown
* Go to My Live Radio via the hamburger menu of your Roon Remote: ☰→My Live Radio
* Select ADD STATION
* Select Add Station URL
* Select Paste from clipboard
* Select Add Station

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/paste-from-clipboard.png" alt="Paste from Clipboard" width="500px"/>

* Start Playback by playing the newly created Live Radio station
<br>

> ℹ️ If Roon reports that a radio station at this URL could not be found then it might be necessary to supply the Entrypoint with an input signal.

### Audio Entrypoint Usage

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/audio-entrypoint-status.png" alt="Audio Entrypoint status"/>

* Open the Settings of the Audio Entrypoint
* Set the Sampling Frequency to the required value
<br>

> ℹ️ For digital inputs it is important that the Sampling setting of the extension matches that of the incoming signal (44.1 and 48 kHz are supported), as no sample rate conversion is taking place. The word length of a incoming signal can be 16 or 24 bits, but 24 bits samples will be truncated to 16 bits.

### CD Entrypoint Usage

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/cd-entrypoint-status.png" alt="CD Entrypoint status"/>

* Open the Settings of the CD Entrypoint
* Use the controls available in Broadcast to change track during playback

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/cd-control.png" alt="CD control" width="200px"/>
