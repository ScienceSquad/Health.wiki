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

##