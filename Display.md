This page will outline the technical details of the Raspberry Pi's used as Displays and how to build them.

Table of Contents
- [Build Instructions](#build-instructions)

# Build Instructions
1. Put the Pi into the case and hookup the fan, low power (3.3V) for the fan is fine.
2. Install the OS on the microSD card
3. open the boot partition of the SD card and make changes
4. Plug into a monitor

# Use Cases
## Display
1. Find the server IP address and event code (MDNS planned)
2. Connect to http://{IP Address}/event/{Event Code}/display/?type=audience&mute=true&name={Hostname}
3. Display can now be reconfigured as desired through the Match Control Page, Video Switch tab.

## Server
1. Start FTCLive
2. Publish IP address and Event Code (Either manual entry or fetch of most event closest to current date using API)
3. Re-configure display's on demand using the Match Control Page