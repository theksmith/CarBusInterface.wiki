# Configuration Samples


## Share your config!

Please edit this wiki page to add you own successful configuration...


## 2003 Jeep Grand Cherokee ([theksmith](https://github.com/theksmith/))

* **Use:** I use the factory steering wheel mounted stereo buttons to control a XOOM tablet configured as a carputer (completely replaced the factory head unit). [More details here...](http://www.mp3car.com/worklogs/155150-motorola-xoom-2003-jeep-grand-cherokee-4x4.html)

* **Physical Connection:** Originally just on the factory OBD2 port, then later I attached the OBD2 adapter's J1850 VPW signal pin directly to the "Chrysler PCI Data" wire found in the radio harness so that I could have the ODB2 dongle with my other carputer electronics and not need to run an OBD2 extension cable (which also keeps the factory diagnostic port open for getting emissions checkups).

* **OBD2 Interface Startup Commands:** Basically I just set the protocol to J1850 VPW for the Chrysler PCI bus and then monitor for any messages sent to the original radio which was node ID 11 - `ATWS; ATL0; ATE0; ATS1; ATH1; ATSP2; ATMR11;`

* **Car Interface Monitors:** 
 * left center button = pause/play, quick double-tap = recent apps screen: `3D 11 00 80 C8 | false | 120 | 30 | 100 | 300 | *BUTTON_ROOT=KEYCODE_MEDIA_PLAY_PAUSE | *BUTTON_ROOT=KEYCODE_APP_SWITCH`
 * left up button = next track: `3D 11 20 00 9B | false | 120 | 60 | 0 | 0 | *BUTTON_ROOT=KEYCODE_MEDIA_NEXT | `
 * left down button = previous track: `3D 11 10 00 5A | false | 120 | 60 | 0 | 0 | *BUTTON_ROOT=KEYCODE_MEDIA_PREVIOUS | `
 * right center button single press = home screen, quick double-tap = switch to last app: `3D 11 00 02 D4 | false | 120 | 30 | 100 | 300 | *BUTTON_ROOT=KEYCODE_HOME | *LAST_APP`
 * right up button = volume increase: `3D 11 04 00 C3 | false | 120 | 60 | 0 | 0 | *VOLUME=UP | `
 * right down button = volume decrease: `3D 11 02 00 76 | false | 120 | 60 | 0 | 0 | *VOLUME=DOWN | `

## 2001 Chrysler 300m ([nokes](https://github.com/nokes/))

* **Use:** I use the factory steering wheel mounted controls to control my LG Optimus L5 running stock Android 4.1.2 as a media player.

(UPDATE: Also works with Moto G 2nd Generation)

* **Physical Connection:** Just on the factory OBD2 port using an inexpensive Bluetooth OBD2 dongle.

* **OBD2 Interface Startup Commands:** I just used the default settings, which I assume was node ID 11 - `ATWS; ATL0; ATE0; ATS1; ATH1; ATSP2; ATMR11;`

* **Car Interface Monitors:**
Using BUTTON_ROOT constants didn't work for me (even though my phone is rooted), so I used MEDIA_BUTTON constants instead. 
 * left center button = pause/play: `3D 11 00 80 C8 | false | 120 | 60 | 0 | 0 | *MEDIA_BUTTON=KEYCODE_MEDIA_PLAY_PAUSE | `
 * left up button = next track: `3D 11 20 00 9B | false | 120 | 60 | 0 | 0 | *MEDIA_BUTTON=KEYCODE_MEDIA_NEXT | `
 * left down button = previous track: `3D 11 10 00 5A | false | 120 | 60 | 0 | 0 | *MEDIA_BUTTON=KEYCODE_MEDIA_PREVIOUS | `
 * right center button = I had errors trying to configure this (maybe I didn't understand the syntax.) a single tap and a double tap both stop media: `3D 11 00 02 D4 | false | 120 | 30 | 100 | 300 | *MEDIA_BUTTON=KEYCODE_MEDIA_STOP | *MEDIA_BUTTON=KEYCODE_MEDIA_STOP`