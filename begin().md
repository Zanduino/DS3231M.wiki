This function must be called to initialize the DS3231M. The optional boolean return value is set to false if the DS3231M is not detected otherwise it returns true. 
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
    ...
    } // of setup