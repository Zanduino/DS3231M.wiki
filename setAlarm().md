SetAlarm(alarmType, alarmDate [,alarmState])
***
This function is called to set an alarm. The state of the alarm is checked with [isAlarm()](https://github.com/SV-Zanshin/DS3231M/wiki/isAlarm()).

The function is called with a key value for the alarm type to be set followed by a [dateTimeClass](https://github.com/SV-Zanshin/DS3231M/wiki/DateTimeClass) containing the time when the alarm should go off. The "alarmState" is an optional parameter which defaults to "true" and specifies if the alarm is to be activated once set.







<table>
 <th>AlarmType</th>
 <th>Description</th>
 <tr>
  <td>everySecond</td>
  <td>Alarm goes off every second</td>
 </tr>
 <tr>
  <td>secondsMatch</td>
  <td>Alarm goes off when seconds match</td>
 </tr>
 <tr>
  <td>secondsMinutesMatch</td>
  <td>Alarm goes off when seconds and minutes match</td>
 </tr>
 <tr>
  <td>secondsMinutesHoursMatch</td>
  <td>Alarm goes off when seconds, minutes and hours match</td>
 </tr>
 <tr>
  <td>secondsMinutesHoursDateMatch</td>
  <td>Alarm goes off when seconds, minutes, hours and Day-of-Month match</td>
 </tr>
 <tr>
  <td>secondsMinutesHoursDayMatch</td>
  <td>Alarm goes off when seconds, minutes, hours and Day-of-Week match</td>
 </tr>
 <tr>
  <td>everyMinute</td>
  <td>Alarm goes off every minute when the time reaches 00 seconds</td>
 </tr>
 <tr>
  <td>minutesMatch</td>
  <td>Alarm goes off when minutes match</td>
 </tr>
 <tr>
  <td>minutesHoursMatch</td>
  <td>Alarm goes off when minutes and hours match</td>
 </tr>
 <tr>
  <td>minutesHoursDateMatch</td>
  <td>Alarm goes off when minutes, hours and Day-of-Month match</td>
 </tr>
 <tr>
  <td>minutesHoursDayMatch</td>
  <td>Alarm goes off when minutes, hours and Day-of-Week match</td>
 </tr>
</table>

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
