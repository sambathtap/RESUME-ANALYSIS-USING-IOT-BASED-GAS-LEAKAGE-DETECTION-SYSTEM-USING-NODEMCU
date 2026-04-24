#define BLYNK_PRINT Serial
#define BLYNK_TEMPLATE_ID "TMPL4i2q6DG"
#define BLYNK_TEMPLATE_NAME "GAS LEAKAGE SYSTEM"
#define BLYNK_AUTH_TOKEN "0xyd6VgTtVCD0tZNjrnuJJYWM5fkmhrd"

#include <ESP8266WiFi.h>
#include <BlynkSimpleEsp8266.h>
#include <Wire.h>
#include <LCD_I2C.h>

// ✅ WiFi credentials - உன் WiFi name போடு
char ssid[] = "உன்_WIFI_பேரு";
char pass[] = "123456789";
char auth[] = BLYNK_AUTH_TOKEN;

LCD_I2C lcd(0x3F);

#define gas    A0
#define buzzer D5

int gasv = 0;  // ✅ Declared properly

void setup() {
  Serial.begin(9600);  // ✅ Baud rate added

  pinMode(gas, INPUT);
  pinMode(buzzer, OUTPUT);
  digitalWrite(buzzer, LOW);

  Wire.begin();
  lcd.begin();
  lcd.backlight();
  lcd.home();

  // Welcome screen
  lcd.setCursor(4, 0);
  lcd.print("GAS LEAKAGE");
  lcd.setCursor(3, 1);
  lcd.print("SYSTEM");
  delay(3000);
  lcd.clear();

  // ✅ Blynk connect
  Blynk.begin(auth, ssid, pass, "blynk.cloud", 80);
}

void loop() {
  gasv = analogRead(gas);  // ✅ Read gas sensor
  Serial.println(gasv);

  // Map to 0-100 percentage
  gasv = map(gasv, 50, 1024, 0, 100);

  // Display gas value on LCD
  lcd.setCursor(0, 0);
  lcd.print("GAS:");

  if (gasv <= 9) {
    lcd.print("00");
    lcd.print(gasv);
  }
  else if (gasv <= 99) {
    lcd.print("0");
    lcd.print(gasv);
  }
  else if (gasv <= 999) {
    lcd.print(gasv);
  }

  // ✅ Gas leak detection
  if (gasv > 50) {
    lcd.clear();
    Blynk.virtualWrite(V1, "GAS LEAKAGE DETECTED");
    digitalWrite(buzzer, HIGH);
    lcd.setCursor(0, 0);
    lcd.print("GAS LEAKED!");
    delay(3000);
    lcd.clear();
  }
  else {
    digitalWrite(buzzer, LOW);
  }

  // ✅ Send gas value to Blynk gauge
  Blynk.virtualWrite(V0, gasv);
  delay(500);

  Blynk.run();
}
