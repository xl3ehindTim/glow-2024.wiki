Our whole concept revolves around the significance of a touch. To allow for this interaction touch detection has been created using [VL53L1X](https://www.tinytronics.nl/nl/sensoren/afstand/vl53l1x-time-of-flight-tof-afstandssensor) Time of Flight (ToF) sensors.

## Explanation 
Time of Flight sensors send out short pulses of light to measure the time it takes for some of the emitted light to come back. This is expressed in milliseconds which can be used to measure if the light is interrupted by calibrating on start. For example, if it takes 2200ms to reach the ground from above, if it is < 2000ms we can say with confidence that someone is 'touching'  our pillar.

These sensors are placed as an array at the top of our pillar looking down around the pillar, resulting in an percentage of sensors being 'touched'. This percentage is used to control light and sound levels.

## Sensor setup
The VL53L1X sensor by default is addressed at 0x29, however since each sensor should be addressable independently we must initiate every sensor with a different address so that they can be used seperately. 

Take this sample where 3 sensors are connected.
```c
const uint8_t sensorCount = 3;

// The Arduino pin connected to the XSHUT pin of each sensor.
const uint8_t xshutPins[sensorCount] = {8, 9, 10};

VL53L1X sensors[sensorCount];

void setup()
{
  // I2C communication
  Wire.begin();

  // Disable/reset all sensors by driving their XSHUT pins low.
  for (uint8_t i = 0; i < sensorCount; i++)
  {
    pinMode(xshutPins[i], OUTPUT);
    digitalWrite(xshutPins[i], LOW);
  }

  // Enable, initialize, and start each sensor, one by one.
  for (uint8_t i = 0; i < sensorCount; i++)
  {
    // Stop driving this sensor's XSHUT low. This should allow the carrier
    // board to pull it high. (We do NOT want to drive XSHUT high since it is
    // not level shifted.) Then wait a bit for the sensor to start up.
    pinMode(xshutPins[i], INPUT);
    delay(10);

    sensors[i].setTimeout(500);
    if (!sensors[i].init())
    {
      Serial.print("Failed to detect and initialize sensor ");
      Serial.print(i);
      while (1)
        ;
    }

    // Each sensor must have its address changed to a unique value other than
    // the default of 0x29 (except for the last one, which could be left at
    // the default). To make it simple, we'll just count up from 0x2A.
    sensors[i].setAddress(0x2A + i);
    sensors[i].startContinuous(50);
  }
}
```

## Usage 
With the different addresses working, the sensor values can now be read. Note that when a sensor is not dataReady you should provide the previous value of the sensor to prevent the program waiting and slowing down. This is a considerable time delay! Instead navigate this like below.

```c
// ...setup code

int lastInput[sensorCount];

void loop() {
  int triggeredSensors = 0;

  for (int i = 0; i < sensorCount; i++) {
    if (sensors[i].dataReady()) {
      int16_t distance = sensors[i].read();
      
      // Check if the distance is within the trigger threshold (adjust threshold as needed)
      if (distance < 1200) {
        triggeredSensors++;
        lastInput[i] = true; 
      } else {
        lastInput[i] = false;
      }
    } else {
      // Sensor not dataReady, use lastInput state
      triggeredSensors += lastInput[i];
    }
  }

  // Calculate percentage of triggered sensors (0 - 100) based on amount of sensors
  int triggerPercentage = (triggeredSensors * 100) / sensorCount;
  return triggerPercentage;
}
```