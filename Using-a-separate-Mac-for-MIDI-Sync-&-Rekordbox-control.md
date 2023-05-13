These steps detail how to set up MIDI sync for the UDJ-1000 with a PC running VRChat, and a separate DJ computer running MacOS. 

![Diagram showing overview of tutorial setup](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/setup-mac.png)

MacOS allows multiple applications to access a single MIDI device, so this setup will work with DJ software like Rekordbox with no additional setup.

## Requirements
Mac:
- Python 3.6+

Windows:
- [rtpMIDI](https://www.tobias-erichsen.de/software/rtpmidi.html)

## Steps
1. **(Mac)** Install mido & rtmidi backend:
```
pip install mido python-rtmidi
```
2. [Enable sending MIDI data over the local network](https://support.apple.com/en-au/guide/audio-midi-setup/ams1012/mac) (`Audio MIDI Setup > Window > Show MIDI Studio`, then `MIDI Studio > Open MIDI Network Setup`)

![Screenshot of MacOS MIDI Network Setup](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/midi-network-setup-mac.png)

3. Run `midifilter.py` with "Network Mac" as the output port:
```
python midifilter.py "DDJ-1000" "Network Mac"
```
4. midifilter should now print MIDI messages from the DDJ-1000 if everything is setup correctly
5. **(PC)** Install & run rtpMidi
6. Connect to Mac's network MIDI session

![Screenshot of rtpMIDI on Windows](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/rtpMIDI-windows.png)

7. *(Optional)* Verify you are receiving MIDI successfully with [MidiView](https://hautetechnique.com/midi/midiview/) or [MidiOX](http://www.midiox.com/)
8. If testing in Unity Editor, select the network MIDI input under `VRChat SDK > Utilities > MIDI` and Play
9. If running in VRChat, you may need to [change your launch options](https://docs.vrchat.com/docs/realtime-midi) to specify the network MIDI input if you have multiple MIDI devices connected, e.g. `--midi=<Network MIDI Input Name>`