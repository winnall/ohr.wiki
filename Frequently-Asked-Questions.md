### What did you do during lockdown, Daddy?
I wrote this program because I needed something to help me capture the basic data for the user manual of our smart home.

### Will this program work with OpenHAB 3?
A good question, which – sadly – I cannot answer at the moment.

### Isn't "OHR" the German for "ear"?
Indeed it is, which goes someway to explaining the [OHR logo](https://github.com/winnall/ohr/blob/master/src/main/resources/etc/icon/icon.svg), for which thanks and acknowledgement are due to the author, ХЕРАЛДИКА СССС.

### What else are you going to implement?
There are a number of things that need to be finished off first, notably:

* application settings tab
* implementation of zipped option on the "Run" tab

Then I rather fancy getting the links information in JSONDB that is held in `org.eclipse.smarthome.core.thing.link.ItemThingLink.json` and adding that to the reports. Also, it would be nice to show the locations of things on an SVG floor plan. But, no promises...

### Will OHR really run on iOS?
I have no idea, but why not? Though I don't really expect anyone will particularly want to do this. The whole notion seems rather clumsy, but stranger things have happened... The JavaFX currently takes no special account of user gestures.