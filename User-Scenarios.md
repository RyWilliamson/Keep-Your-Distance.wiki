# User Scenarios

### Sarah

Sarah wants to go to the shops after work

1. Sarah leaves work and puts on her device for the first time
    1. Question: Will Sarah know how to use the device?
    2. Idea: Could have instructions on a companion app.
2. Sarah uses the app to configure the device into "Transmitter" mode.
    1. Question: How will Sarah know this has been successful?
    2. Idea: Could have LED indicators
    3. Comment: May be easier to have on-board touch interaction with the touch sensors on esp32
3. Sarah now goes to the shop
    1. Question: Will Sarah be content the device is working as intended?


### Alex

Alex wants to go for a walk through the city

1. Before Alex leaves, they put on their device
    1. Question: Will Alex know how to use the device?
    2. Idea: Could have instructions on a companion app.
2. They use the companion app to configure the device to run in vulnerable mode
    1. Question: How will Alex know this has been successful?
    2. Idea: Could have LED indicators
    3. Comment: May be easier to have on-board touch interaction with the touch sensors on esp32
3. While they are out walking someone else with the device gets too close
    1. Comment: Will only work with other people using the same device
    2. Idea: Could make the device interact with phone Bluetooth signals but probably out of scope
4. Both devices start an alert
    1. Question: How will the alert be given?
    2. Question: How can this alert be given?
5. Alex and the other person increase the distance between them
6. The devices end the alert and record the interaction once distance past threshold
    1. Comment: May be longer than actual time for separation due to RSSI precision

### Paul

Paul wants to get a week long overview of potential interactions

1. At the start of each shift Paul puts the device on
2. The device alerts and records this info to Paul's linked phone
    1. Comment: Need to store directly to phone as there is no in-built storage on esp32
    2. Idea: Though there may be a potential to use a micro sd module but this would require sourcing the modules
3. At the end of the week Paul wants to see an overview of the data
    1. Comment: Need to use companion app or potentially website
4. Paul uses the companion app to display the information
    1. Question: How best could the information be displayed?
    2. Idea: Use graphs to display time-based trends
    3. Idea: But also display concrete numbers for things like averages or totals

### Blake

Blake wants to be able to meet with people inside their bubble without alerts pinging

1. Blake meets with their friend at some point
    1. Comment: Can get close as they are in a "bubble"
2. They hold their devices close by and hold the capacitive touch area for 5 seconds on each device
    1. Question: How to safeguard against accidentally putting device into pairing mode?
    2. Comment: Also would want some way to indicate pairing mode - Idea: probably flashing LED of some sort
    3. Idea: Should have some way of cancelling the pairing mode beyond just a timeout 
        1. Comment: as waiting for timeouts can be annoying (I know this from experience)
3. The devices should then pair to the device with the highest signal strength (in theory each other)
    1. Comment: Probably need some sort of handshake system to prevent interference from other Bluetooth signals
4. List of "bubbled" devices appears in companion app for extra reassurance
    1. Question: Maybe some way of displaying this on device?

### Myra

Need three similar scenarios here; one for wristband, one for pocket, one for clip on.

1. Myra isn't too sure how to use smartphones so the companion app isn't of too much help. Luckily, Myra's grandson wrote down instructions
    1. Idea: There could be an option to print the help information within the app
2. First instruction is to make sure the battery is still plugged in by checking the connector is in
    1. Question: Is there an easier way for Myra to check this? 
    2. Question: Or maybe more familiar language to someone of an older generation?
3. This section will be split into the three different wearable types considered
    1. Myra reads the instructions, wearing the device with the attached wristband on her wrist
        1. Comment: Device isn't super small so somewhat bulky, especially when considering battery
        2. Comment: Device also isn't exactly "high fashion"
    2. Myra reads the instructions, putting the device in her pocket.
        1. Comment: Note that many items of women's clothing don't have pockets, or only have shallow ones. This may cause users to put device into item such as a bag / purse.
        2. Comment: Using the bag would cause a very significant drop in signal strength - the device would not work as intended.
    3. Myra reads the instructions, clipping the device on her person
        1. Comment: Need to consider recommendations for places to clip - for example if underneath jacket or jumper then signal strength would be decreased
        2. Idea: Consider recommendation of clipping onto trousers?
4. When the device alerts Myra (currently considering auditory methods) she remembers to move away from the other individual.
    1. Question: Is this sudden noise potentially startling to them? - Comment: not necessarily just a consideration for elderly folks.
    2. Question: On the flipside, can the noise be easily heard by them? - Comment: hearing range degrades as age increases.

### Jacob

Teach students about the dangers of not following social distancing

1. Jacob sets up the demonstration. First setting a program to listen for device noise, then once this noise has been heard for x time, have the "target" in the demonstration increase in infection chance (visual bar etc.)
    1. Question: Would Jacob benefit from fully customisable times and distances for demonstration purposes.
    2. Comment: This demonstrates both the proximity and time requirement for infection
    3. Comment: Also demonstrates that infection is more probability based rather than yes / no
2. After the students are gathered, he gets one device and places it a distance away
    1. Comment: Devices work as stationary targets as well as on moving people - Question: is there a potential for interaction here that I've not though of?
3. He then holds another device and moves towards the placed device
4. As he approaches the devices sound the alert, he stays in position until he becomes "infected" - when his infection probability reaches a reasonable high amount in the demo.
    1. Question: Would there be a way to directly stream this data from the device rather than Jacob having to set up his own way of measuring this?

### Amit

Work safely and know that the workplace is staying safe overall. This scenario would most likely come under "could have" in MOSCOW.

1. First the microelectronics lab sets up the devices so that they link to their "organisation"
    1. Comment: Probably done using the companion app
    2. Comment: This could be a time-consuming process but setting up a batch process for this seems out of scope for this dissertation.
2. Amit wears the device issued by their workplace during their shift.
3. During work the device functions as normal warning people of being too close.
4. If Amit is involved in an interaction the device will log this and send it to the organisation.
    1. Question: Privacy and ethics concerns?
    2. Idea: Only send data to the workplace if the interaction is with another workplace configured device.
5. This allows the organisation to follow good health and safety guidelines and visually present employees with interactions weekly, monthly etc.
    1. Comment: Giving Amit and other employees confidence that their workplace is being as safe as possible.
    2. Comment: Or allowing management to see that there are issues with distancing within the workplace.