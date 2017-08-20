This function returns true when an alarm has been triggered. The condition remains true until either [clearAlarm()](https://github.com/SV-Zanshin/DS3231M/wiki/clearAlarm()) or [setAlarm()](https://github.com/SV-Zanshin/DS3231M/wiki/setAlarm()) has been called.

***

### Example:
    ...
    DS3231M_Class DS3231M; // Create an instance of the DS3231M
    ...
    void setup() {
      Serial.begin(SERIAL_SPEED);
      while (!DS3231M.begin()) { // Initialize RTC communications
        Serial.println("Unable to find DS3231M. Checking again in 1 second.");
        delay(1000);
      } // of loop until device is located
     uint8_t alarmType;
     DS3231M.setAlarm(secondsMinutesHoursDateMatch,DateTime(2017,8,5,18,30,0)); // 18:30:00 on 2017-08-05
     while (!DS3231M.isAlarm()); // loop until the alarm is triggered
     DS3231M.clearAlarm(); // Turn off the alarm
    ...
