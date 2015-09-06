##What does this file do?
This file is the "translator" for specific DCC decoders. It allows locoThrottle.js as a whole to remain decoder-agnostic. Everything related to decoder functions (sound, lights, etc) is a function in this file. The functions are the same in every decoder.js file, but can contain whatever is needed to make the decoder do whatever it needs to do.

##How do I write my own?
Basically you duplicate the bundled `loksound.js` script, with the functions adjusted for your decoder. More detailed instructions? Yeah...let me get back to you on that...

---

#Functions

---

##`sound_notch(direction)`
###Arguments:
* Direction - This is a string and can be either `"up"`, `"down"`, or `"reset"`.
    * `"up"` - Should raise the notch sound up one notch.
    * `"down"` - Should lower the notch sound down one notch.
    * `"reset"` - Should set the notch sound to 0 (Idle) and shut off the engine sounds completely.

###Returns:
`"notchSuccess"` - This is a little bit odd to deal with, and I would remove it except for the fact that my decoder misbehaves without this option. Basically, if it returns `false`, it means that the decoder needs more time to pass before it can change its notch sound again. Conversely, `true` is returned if the action was successful.

###What does it do?
This function is responsible for keeping the notch sound accurate on your decoder (when applicable). Not all decoders support this, but I (I being `k4kfh`) was fortunate enough to have a LokSound decoder for an EMD FT-A that does support it. I thought this was a super cool feature, so I wanted to make sure I didn't leave out the option to harness it.

This function is called by the other functions responsible for notching, and is only called with the arguments `"up"` or `"down"` normally, however the `decoder.js` standard does have a `"reset"` option which resets the sound notch to 0 (Idle).

---