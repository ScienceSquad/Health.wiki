# INCOMPLETE

AlarmModule - contains functions for adding alarm data to Realm

Each AlarmModel in the Alarm Realm contains only information necessary to schedule the alarm and perform any actions necessary at the time specified.

### Example

Create an alarm and tie an object to it.

    PrescriptionModule prescriptionModule = PrescriptionModule.getModule();
    AlarmModule alarmModule = alarmModule.getModule();

    // Set Prescription data
    prescriptionModule.setName("foolenol")
        .setDosage(5);
    
    // Set alarm data
    // Send alarm 5 seconds from now
    // Repeats every day
    alarmModule.setTimeInMillis(System.currentTimeMillis() + (1000 * 5))
        .setRepeatInterval(AlarmModule.RepeatInterval.DAILY);
    
    // The alarm is automatically set when you add it to Realm
    AlarmModel alarm = alarmModule.add();
    
    // Tie the prescription to your new alarm
    // The alarm ID is not known until the alarm is added to Realm
    prescriptionModule.setAlarmID(alarm.getAlarmId());

    prescriptionModule.addPrescription();

### prescriptions/AlarmReceiver.java

This is the current BroadcastReceiver for the alarms. It gets the alarm ID from the intent, and passes it to a handler method in the AlarmModule.

### prescriptions/AlarmFragment.java

Explore this code to see AlarmModule in action.

### Setter functions

Example - setNumDays:

When creating a new alarm:

`alarmModule.setNumDays(numDays);`

The following two methods require that the alarm has already been created previously. If you change values using these methods, the alarms will be automatically reset based on their values.

Using an alarm ID:

`alarmModule.setNumDays(alarmId, numDays);`

Using an AlarmModel:

`alarmModule.setNumDays(alarmModel, numDays);`

Use the last two methods if you only need to change one field at a time.


### setAlarmById/copyAlarm

The function setAlarmById accepts an integer alarm ID, and sets the module's fields equal to the fields of the Model. The function copyAlarm accepts an AlarmModel, and does the same. This allows you to get useful information out of the alarm, such as time data and time strings. This also allows you to efficiently modify many fields at once. To save your changes to Realm, just call .add() on the module again.

### Days of the week / RepeatInterval

Saving these to Realm was a bit of an issue. The list of the days of the week is stored in Realm as a single integer, which is not helpful to you at all. And the same with RepeatInterval. To get the useful versions of these values you will have to load them into the module using setAlarmById or copyAlarm, and then call getRepeatInterval or getDaysOfWeek.

### RepeatInterval

The alarms can be set to fire only once (`RepeatInterval.ONCE`), every X days (`RepeatInterval.DAILY`), or on specific days of the week (`RepeatInterval.DAY_SPECIFIC`).

To set the number of days between each alarm (if DAILY), `alarmModule.setNumDays(numDays)`, or, if the alarm has already been set and you want to change it, `alarmModule.setNumDays(alarmID, numDays)` or `alarmModule.setNumDays(alarmModel, numDays)`.

To add a day of the week to the alarm schedule (if DAY_SPECIFIC), `alarmModule.addDayOfWeek(day)`, and the other functions for already set alarms as with setNumDays.

## SENDING ALL THE ALARMS

This is what you'll have to do in the BOOT_COMPLETE thing:

`alarmModule.sendAll();`

Super easy. Sets all of the alarms.