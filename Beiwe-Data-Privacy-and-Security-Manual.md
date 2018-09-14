Key security aspects of the Beiwe Research Platform
---------------------------------------------------

-   Participant names are coded with a unique 8-character Beiwe
    Participant ID.
-   Participants will login to the Beiwe smartphone application with
    their unique ID and password.
-   All data collection is tied to the 8-character Beiwe Participant ID
    (no identifiers like participant name or contact information), and
    only clinical research collaborators will have access to the master
    key, which will be stored securely.
-   All data is encrypted in transit and at rest. The application will
    not store data on the participants' mobile device in an unencrypted
    form.
-   Audio recordings (voice surveys) will be encrypted once recording is
    complete.
-   Indirect identifiers (telephone numbers and IP addresses) will be
    hashed using an industry recognized strong hashing algorithm, which
    renders all data unidentifiable.
-   No identifiable data will be stored on the mobile device. All
    identifiers, except audio recordings (voice surveys), will be
    rendered innocuous by hashing.

Types of Data Collected
-----------------------

### [Passive Data]

Data that is generated without any direct involvement from the subject,
such as GPS data and accelerometer data.

### [Active Data]

Data that requires active participation from the subject for its
generation, such as surveys and audio samples.

### [Supported Data Streams]

Data Anonymity
--------------

### Participant Anonymity

Every participant is assigned a randomly generated 8-character
participant ID (for example, "d4w192bg"), and all participant data are
connected only to that ID.

### Other Data Anonymity

If collected, these four types of data are hashed by Beiwe using the
industry-standard SHA-256 hashing algorithm:

-   Phone numbers of incoming and outgoing phone calls
-   Phone numbers of incoming and outgoing text messages
-   MAC addresses of nearby Wi-Fi routers
-   MAC addresses of nearby Bluetooth devices

Hashing these data means that each phone number and MAC address gets
turned into a string of 32-character random numbers and letters, but a
certain phone number always gets transformed into the same random
string. It's also impossible (under present-day mathematical theory) to
undo a hash.

Imagine that participant D4MAAW called the phone number 617-123-4567
once on Monday, and then received two calls from that same phone number
on Tuesday. A researcher analyzing the Beiwe data could see when those
three calls happened and could tell that they all involve the same phone
number, but couldn't tell what that phone number was.

Hashing the MAC addresses of Wi-Fi routers has the same effect. A
researcher analyzing Beiwe could tell that a participant was near a
certain Wi-Fi router at 10am on every morning, Monday through Friday,
and could thereby surmise that the participant was probably in the same
room at 10am every morning, Monday through Friday, but the data would
not reveal the actual MAC address of the router.

### Potential Gaps in Data Anonymity

Two types

  [Passive Data]: Passive_Data "wikilink"
  [Active Data]: Active_Data "wikilink"
  [Supported Data Streams]: Supported_Data_Streams "wikilink"