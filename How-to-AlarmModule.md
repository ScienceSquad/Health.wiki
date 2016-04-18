# INCOMPLETE

AlarmModule - contains functions for adding alarm data to Realm

Each AlarmModel in the Alarm Realm contains only information necessary to schedule the alarm and perform any actions necessary at the time specified.

### Example

    Prescription prescriptionModule = new PrescriptionModule();
    
    // Set prescription data
    prescriptionModule.setName("foolenol")
        .setDosage(5);
    
    AlarmModule alarmModule = new AlarmModule();
    
    // Set alarm data
    alarmModule.setTimeInMillis(System.currentTimeInMillis())
        .setInterval(AlarmManager.INTERVAL_DAY);
    
    AlarmModel alarm = alarmModule.add();
    int alarmID = alarm.getAlarmID();
    
    // Tie the alarm to the prescription
    prescriptionModule.setAlarmID(alarmID);
    
    prescriptionModule.addPrescription();
    

### Methods

public **AlarmModule**() - constructor. Creates the AlarmModule object in typical Java fashion. Prepares the module for model-setting.

public AlarmModule **setNotificationTitle**(String title) - set the title of the notification to be sent. If you don't want to send a notification, don't set this.
* String title - the title

public AlarmModule **setNotificationContent**(String content) - set the content of the notification to be sent. If you don't want to send a notification, don't set this.
* String content - the content

public AlarmModule **setNotificationIcon**(int icon) - set the icon of the notification to be sent. If you don't want to send a notification, don't set this.
* int icon - the id of the icon (drawable)

public AlarmModule **setNotificationLayout**(int layout) - set the layout of the notification to be sent. If you don't want to send a notification, don't set this.
* int layout - the id of the layout (xml)

public void **setTimeInMillis**(long timeInMillis) - set the time (in milliseconds) at which the alarm will fire.
* long timeInMillis - the time in milliseconds (see **getTimeInMillis**())

public long **getTimeInMillis**(long timeInMillis) - converts the current Calendar object to its value in milliseconds since the epoch.