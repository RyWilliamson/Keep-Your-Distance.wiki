# MOSCOW

**(Would like to have discussed in future works section of dissertation)**

## Functional Requirements

These are the requirements that specify WHAT the system should do.

### Must Have

- **Real-time RSSI Proximity Sensing:** The device must be capable of sensing another of the same device to within a 1 metre distance (reference some papers that I've already summarised). It must be able to do this in real-time.
- **Log data to linked device for visualisation:** Since the device has no onboard storage that survives after power down need to send data to device over Bluetooth connection once an interaction has occurred
- **Visualisations on device:** There should be visualisations and textual statistics on interaction encounters. (Come back and fill in with more details once exact logged stats have been decided.)

### Should Have

- **Configurable device:** Should be able to use to configure device into using profiles. Note this will need to by synced with the app every time the device boots as it has no power independent storage.
- **Organisation owned devices:** Organisations would have specific configuration tools (maybe in firmware for the best deployment results) that would allow data to be sent over Wi-Fi to their servers (it would be on the organisation to consider GDPR but the data from the devices would be anonymised and I would make recommendations in my dissertation for use policies)
- **Adaptive Advertising Intervals:** Would allow for lower battery usage - could be some problems however. Consider that you had been on a long walk encountering no people, the adaptive advertising interval would make your advertising interval long. Then consider walking back into a city environment; the device would still be advertising and scanning far less than may be required, so some interactions would be missed.

### Could Have

- **Battery indication on request:** Battery indicator using OLED screen but only when a button is pushed or a certain pin is touched etc. Otherwise, battery will drain much quicker.
- **Further device configuration:** More specific device configuration such as custom distances (with warnings that larger ranges are more imprecise)
- **The "potential danger" alert type:** Would be a configuration option on app to specify if you may have been at risk of infection from COVID. Would either create a different alert, or an increased weight to their RSSI (although ethical concern with privacy of this and technical feasibility - not sure about being able to weight RSSI signals without establishing a two way connection which takes time)

## Non-functional Requirements

These are the requirements that specify characteristics that effect UX.

### Must Have

- **Accessibility:** Both the app and the device must be designed such that they can be used by as many people as possible. Including but not limited to; tech-illiterate, low-vision / blind ([https://doi.org/10.1145/3348797](https://doi.org/10.1145/3348797)), low hearing / deaf.
- **Privacy: T**he device must use the BLE privacy feature (DOI:[https://doi.org/10.3390/s120911734](https://doi.org/10.3390/s120911734)).
The app must ensure that the data is anonymised as a precaution for cross app data stealing, even though the data will never leave the users device as it is only used for visualisation purposes.

### Should Have

- **Private alert method:** To minimise user embarrassment (find study on this) alert methods should include ones only detectable to the wearer.
- **Organisational Privacy:** Different set of organisational privacy requirements. Organisation should not be able to tell which employees interactions came from.
    - May be moved up to must have based on conversations on how this project should be evaluated.

### Could Have

### Would Like to Have

- **Designed in a fashionable way:** To encourage user adoption to whole system would be put into a small, stylish form factor. Would be difficult to do during my dissertation and will probably only be discussed as a consideration in a survey.
- **Accessibility Considerations for Dyslexia:** I would really like to do this but not sure if I'd have the time. I think it should definitely be mentioned in the dissertation.