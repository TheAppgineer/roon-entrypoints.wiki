This page describes the setup and usage of the different parts of the Entrypoints system. It assumes that the Entrypoint extensions have already been installed, refer to the Install Guide if this isn't the case yet.

> ℹ️ Extensions can be accessed via the hamburger menu of your Roon Remote: ☰→Settings→Extensions
<br>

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

* Open the Settings again and select Start from the Broadcast pulldown (CD Entrypoint only)
* Go to My Live Radio via the hamburger menu of your Roon Remote: ☰→My Live Radio
* Select ADD STATION
* Select Add Station URL
* Select Paste from clipboard
* Select Add Station

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/paste-from-clipboard.png" alt="Paste from Clipboard" width="500px"/>

* Start Playback by playing the newly created Live Radio station
<br>

> ℹ️ If Roon reports that a radio station at this URL could not be found then it might be necessary to supply the Entrypoint with an input signal.
<br>

### Audio Entrypoint Usage

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/audio-entrypoint-status.png" alt="Audio Entrypoint status"/>

* Open the Settings of the Audio Entrypoint
* Set the Sampling Frequency to the required value
<br>

> ℹ️ For digital inputs it is important that the Sampling setting of the extension matches that of the incoming signal (44.1 and 48 kHz are supported), as no sample rate conversion is taking place. The word length of a incoming signal can be 16 or 24 bits, but 24 bits samples will be truncated to 16 bits.
<br>

### BT entrypoint Usage

> ℹ️ The BT Entrypoint advertises itself as a Bluetooth speaker, you connect your phone to it like you do with any other Bluetooth speaker
<br>

* Connect your phone, tablet or laptop (i.e. the Input Device) to the BT Entrypoint device
<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/bt-entrypoint-device.png" alt="Bluetooth device selection" width="300px"/>

* Open the Settings of the BT Entrypoint
* Select the Input Device from the dropdown list
<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/bt-entrypoint-settings.png" alt="BT Entrypoint settings" width="500px"/>

* Go find something to play on the Input Device

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/bt-entrypoint-status.png" alt="BT Entrypoint status" width="420px"/>
<br>

### CD Entrypoint Usage

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/cd-entrypoint-status.png" alt="CD Entrypoint status"/>

* Open the Settings of the CD Entrypoint
* Use the controls available in Broadcast to change track during playback

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/cd-control.png" alt="CD control" width="200px"/>

### Librespot Entrypoint Usage

<img src="https://raw.githubusercontent.com/wiki/TheAppgineer/roon-entrypoints/images/entrypoint-librespot-settings.png" alt="Librespot Entrypoint status" width="500px"/>

* Open the Settings of the Librespot Entrypoint
* Setup the Zone, Station Name and Profile (only provided if there are multiple) if you want to make use of the Auto Control feature
