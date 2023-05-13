These steps detail how to set up MIDI sync for the UDJ-1000 with a single PC running VRChat and your DJ software.

![Diagram showing overview of tutorial setup](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/setup-pc.png)

Windows does not allow multiple applications to access a single MIDI device at the same time, so we need to duplicate the MIDI messages across two virtual MIDI inputs using MIDI-OX & loopMIDI. This also means DJ software like Rekordbox will no longer recognize it as a DDJ-1000, so we will have to create a MIDI mapping for it.

![Diagram showing MIDI routing on PC](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/midi-routing-pc.png)

## Requirements
- Python 3.6+
- [loopMIDI](https://www.tobias-erichsen.de/software/loopmidi.html)
- [MIDI-OX](http://www.midiox.com/)
- Rekordbox Core or higher plan for MIDI mapping

## Steps
1. Install mido & rtmidi backend:
```
pip install mido python-rtmidi
```
2. Install & run loopMIDI, and create three virtual MIDI ports: 'Filter', 'Rekordbox' and 'UDJ-1000'

![Screenshot showing 3 virtual ports in loopMIDI](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/loopMidi.png)

3. Install & run MIDI-OX, and map the 'Filter' MIDI input to the 'Rekordbox' and 'UDJ-1000' MIDI outputs 
- Go to `Options > Midi Devices`
- Select `Filter` under 'Midi Inputs'
- Hold Shift and select `Rekordbox` and `UDJ-1000` virtual ports under 'Midi Outputs'

![Screenshot showing MIDI-OX routing setup](https://github.com/laserimouto/UDJ-1000/blob/master/Docs/img/midiox-setup.png)

4. Run `midifilter.py` with "Filter" as the output port. You may need to double check the port suffix numbers by running `midifilter.py` with no arguments first
```bash
> python midifilter.py
MIDI Inputs:  ['DDJ-1000 0', 'Filter 1', 'Rekordbox 2', 'UDJ-1000 3']
MIDI Outputs:  ['Microsoft GS Wavetable Synth 0', 'DDJ-1000 1', 'Filter 2', 'Rekordbox 3', 'UDJ-1000 4']
> python midifilter.py "DDJ-1000 0" "Filter 2"
Running...
```
5. Verify you are receiving MIDI inputs by enabling MIDI-OX's input monitor (`View > Input Monitor`) and moving the controller
6. If testing in Unity Editor, select the `UDJ-1000` input under `VRChat SDK > Utilities > MIDI` and Play
7. If running in VRChat, you may need to [change your launch options](https://docs.vrchat.com/docs/realtime-midi) to specify the network MIDI input if you have multiple MIDI devices connected, e.g. `--midi=UDJ-1000`
8. [Set up a MIDI mapping in Rekordbox for the `Rekordbox` virtual input](https://cdn.rekordbox.com/files/20200312170611/rekordbox5.3.0_midi_learn_operation_guide_EN.pdf)


## Notes
If you do not wish to control Rekordbox at the same time, you can instead skip MIDI-OX, create only one virtual port in Step 2 and point `midifilter.py` + VRChat to that port.