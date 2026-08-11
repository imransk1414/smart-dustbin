# Smart Bin

IoT-based automatic lid dustbin using ESP32 and Blynk.

Smart Bin is a contactless, internet-connected dustbin that opens its lid automatically when a hand or object approaches, and reports live status to a mobile/web dashboard in real time. It uses an ultrasonic sensor for proximity detection, a servo motor to actuate the lid, and an ESP32 to run the logic and push data to the cloud via the Blynk IoT platform.

## Features

- Contactless, automatic lid opening via ultrasonic proximity sensing
- Real-time distance readout on a Blynk Gauge widget
- Real-time lid status (`OPEN` / `CLOSED`) on a Blynk Label widget
- Wi-Fi connectivity using the ESP32's built-in module — no extra networking hardware
- Cloud dashboard accessible from anywhere, on mobile or web
- Simple, low-cost hardware — no on-device display required

## Hardware

| Component | Notes |
|---|---|
| ESP32 Development Board | Wi-Fi + Bluetooth microcontroller |
| HC-SR04 Ultrasonic Distance Sensor | Proximity detection |
| SG90 Micro Servo Motor | Lid actuator |
| Jumper wires + breadboard | Prototyping |
| USB cable | Power and programming |
| Bin enclosure | Prototype housing |

### Pin connections

| Component | Signal | ESP32 GPIO |
|---|---|---|
| HC-SR04 | TRIG | GPIO 5 |
| HC-SR04 | ECHO | GPIO 18 |
| SG90 Servo | Signal (PWM) | GPIO 13 |

## Software

- [Arduino IDE](https://www.arduino.cc/en/software) — to write and flash the firmware
- [Blynk IoT platform](https://blynk.io/) (Blynk Console) — cloud dashboard for visualization and monitoring
- ESP32 Arduino core
- `Blynk` and `ESP32Servo` libraries

## How it works

1. The HC-SR04 sensor continuously measures distance to the nearest object by timing an ultrasonic pulse's echo.
2. The ESP32 reads this distance once per second via a Blynk timer.
3. If distance ≤ 20 cm (and > 0), the servo rotates to 90° to open the lid.
4. If distance > 20 cm, the servo returns to 0°, closing the lid.
5. On every reading, the ESP32 pushes the distance to virtual pin `V0` (Gauge widget) and the lid status (`OPEN`/`CLOSED`) to virtual pin `V1` (Label widget).
6. Since the ESP32 stays connected to Wi-Fi and Blynk cloud, status is viewable live from any device running the Blynk app or console.

## Blynk dashboard

Built in the Blynk Console under a device named `SmartBin`, with two widgets:

- **Gauge (V0)** — live ultrasonic distance in cm, scaled 0–100
- **Label (V1)** — current lid status text, `"OPEN"` or `"CLOSED"`

When idle, distance reads near 100 cm and the label shows `CLOSED`. When an object comes within 20 cm, distance drops and the label updates to `OPEN` in real time.

## Firmware

> ⚠️ **Before flashing:** replace the placeholder Wi-Fi credentials and Blynk auth token below with your own. Never commit real credentials to a public repo — consider moving them into a separate `secrets.h` that's excluded via `.gitignore`.

```cpp
#define BLYNK_TEMPLATE_ID   "YOUR_TEMPLATE_ID"
#define BLYNK_TEMPLATE_NAME "SmartBin"
#define BLYNK_AUTH_TOKEN    "YOUR_BLYNK_AUTH_TOKEN"

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <ESP32Servo.h>

// -------- WiFi credentials --------
char ssid[] = "YOUR_WIFI_SSID";
char pass[] = "YOUR_WIFI_PASSWORD";

// -------- Pin definitions --------
#define TRIG_PIN 5
#define ECHO_PIN 18
#define SERVO_PIN 13

Servo lidServo;
bool lidOpen = false;
BlynkTimer timer;

void sendSensor()
{
  long duration;
  float distance;

  // Trigger the ultrasonic sensor
  digitalWrite(TRIG_PIN, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PIN, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PIN, LOW);

  duration = pulseIn(ECHO_PIN, HIGH);
  distance = duration * 0.0343 / 2;

  Serial.print("Distance : ");
  Serial.println(distance);

  if (distance <= 20 && distance > 0)
  {
    lidServo.write(90);
    lidOpen = true;
    Blynk.virtualWrite(V1, "OPEN");
  }
  else
  {
    lidServo.write(0);
    lidOpen = false;
    Blynk.virtualWrite(V1, "CLOSED");
  }

  // Send distance reading to the Blynk Gauge widget
  Blynk.virtualWrite(V0, distance);
}

void setup()
{
  Serial.begin(115200);
  pinMode(TRIG_PIN, OUTPUT);
  pinMode(ECHO_PIN, INPUT);

  lidServo.setPeriodHertz(50);
  lidServo.attach(SERVO_PIN, 500, 2400);
  lidServo.write(0);

  WiFi.begin(ssid, pass);
  while (WiFi.status() != WL_CONNECTED)
  {
    delay(500);
    Serial.print(".");
  }
  Serial.println("WiFi Connected");

  Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
  timer.setInterval(1000L, sendSensor);
}

void loop()
{
  Blynk.run();
  timer.run();
}
```

## Getting started

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and add ESP32 board support.
2. Install the `Blynk` and `ESP32Servo` libraries via Library Manager.
3. Create a new device/template in the [Blynk Console](https://blynk.cloud/) and grab your template ID, template name, and auth token.
4. Add a Gauge widget bound to `V0` (range 0–100) and a Label widget bound to `V1`.
5. Wire the hardware per the pin table above.
6. Update the firmware with your Wi-Fi credentials and Blynk token, then flash it to the ESP32.
7. Open Serial Monitor to confirm Wi-Fi connects and the device shows Online in the Blynk Console.
8. Wave a hand within ~20 cm of the sensor and watch the lid open and the dashboard update.

## Testing results

- Firmware uploaded successfully via Arduino IDE; Wi-Fi connection confirmed over Serial Monitor.
- Device appeared Online in the Blynk Console under the SmartBin template.
- With no object nearby: Gauge showed ~100 cm, Label showed `CLOSED`.
- With a hand within ~20 cm: servo opened the lid, Gauge dropped as low as 1 cm, Label updated to `OPEN` in real time.
- Dashboard updated live, once per second, matching the firmware's timer interval.

## Future scope

- Add a second ultrasonic sensor inside the bin for fill-level detection, with a Blynk alert when nearly full
- Battery + solar charging circuit for fully wireless, outdoor-ready operation
- Waste segregation via a moisture sensor and diverter flap (dry vs. wet waste)
- Local buzzer for audible alerts (bin full, lid stuck) alongside the cloud dashboard
- Log historical usage data in Blynk to analyze bin usage patterns
- Deep-sleep duty cycling for better battery life in a portable version
- Scale to a fleet of bins reporting to a shared dashboard for centralized monitoring

## Author

SK Imran — B.Tech, Electronics and Communication Engineering
