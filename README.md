# Smart-Fire-Alert-System-
#include <WiFi.h>
#include <WebServer.h>
#include <DHT.h>

// -------------------- Pin configuration --------------------
#define MQ135_PIN       14
#define DHT_PIN         15
#define LED_PIN         19
#define BUZZER_PIN      25
#define DHT_TYPE        DHT11

// -------------------- Alert configuration --------------------
const float TEMP_THRESHOLD_C = 50.0;
const unsigned long SENSOR_INTERVAL_MS = 2000;

DHT dht(DHT_PIN, DHT_TYPE);
WebServer server(80);

float temperatureC = NAN;
float humidity = NAN;
bool smokeDetected = false;
bool temperatureAlert = false;
bool alertActive = false;
bool dhtReadingValid = false;

unsigned long lastSensorRead = 0;

String makeWebPage() {
  String tempText = dhtReadingValid ? String(temperatureC, 1) + " &deg;C" : "Unavailable";
  String humidityText = dhtReadingValid ? String(humidity, 1) + " %" : "Unavailable";
  String smokeText = smokeDetected ? "DETECTED" : "Not detected";
  String statusText = alertActive ? "ALERT - CHECK ENVIRONMENT" : "Monitoring";
  String statusColor = alertActive ? "#b42318" : "#067647";

  String page = R"rawliteral(
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="refresh" content="3">
  <title>FIREGUARD Monitor</title>
  <style>
    body { font-family: Arial, sans-serif; background:#f3f5f7; margin:0; padding:20px; color:#17202a; }
    main { max-width:720px; margin:auto; }
    h1 { margin-bottom:4px; }
    .sub { color:#667085; margin-top:0; }
    .status { background:white; border-left:6px solid )rawliteral" + statusColor + R"rawliteral(; padding:16px; margin:18px 0; border-radius:8px; font-weight:bold; }
    .grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(180px,1fr)); gap:12px; }
    .card { background:white; padding:18px; border-radius:10px; box-shadow:0 1px 4px #0001; }
    .value { font-size:1.7rem; font-weight:bold; margin-top:8px; }
    footer { color:#667085; font-size:.85rem; margin-top:22px; }
  </style>
</head>
<body>
<main>
  <h1>FIREGUARD</h1>
  <p class="sub">ESP32 Environmental Monitoring Dashboard</p>
  <div class="status">System status: )rawliteral" + statusText + R"rawliteral(</div>
  <section class="grid">
    <div class="card"><div>Temperature</div><div class="value">)rawliteral" + tempText + R"rawliteral(</div></div>
    <div class="card"><div>Humidity</div><div class="value">)rawliteral" + humidityText + R"rawliteral(</div></div>
    <div class="card"><div>MQ-135 smoke/gas input</div><div class="value">)rawliteral" + smokeText + R"rawliteral(</div></div>
  </section>
  <footer>Refreshes every 3 seconds. Prototype only; not a certified safety system.</footer>
</main>
</body>
</html>
)rawliteral";

  return page;
}

void handleRoot() {
  server.send(200, "text/html", makeWebPage());
}

void handleStatus() {
  String json = "{";
  json += "\"temperature_c\":";
  json += dhtReadingValid ? String(temperatureC, 1) : "null";
  json += ",\"humidity_percent\":";
  json += dhtReadingValid ? String(humidity, 1) : "null";
  json += ",\"smoke_detected\":";
  json += smokeDetected ? "true" : "false";
  json += ",\"alert_active\":";
  json += alertActive ? "true" : "false";
  json += "}";
  server.send(200, "application/json", json);
}

void updateOutputs() {
  // Many MQ-135 comparator modules pull D0 LOW when the set threshold is crossed.
  // If your module behaves oppositely, verify its D0 logic and adjust this condition.
  smokeDetected = (digitalRead(MQ135_PIN) == LOW);

  temperatureAlert = dhtReadingValid && (temperatureC >= TEMP_THRESHOLD_C);
  alertActive = smokeDetected || temperatureAlert;

  digitalWrite(LED_PIN, alertActive ? HIGH : LOW);
  digitalWrite(BUZZER_PIN, alertActive ? HIGH : LOW);
}

void readSensors() {
  float newHumidity = dht.readHumidity();
  float newTemperature = dht.readTemperature();

  if (isnan(newHumidity) || isnan(newTemperature)) {
    dhtReadingValid = false;
    Serial.println("DHT11 reading failed. Check wiring and sensor.");
  } else {
    humidity = newHumidity;
    temperatureC = newTemperature;
    dhtReadingValid = true;
  }

  updateOutputs();

  Serial.print("Temperature: ");
  if (dhtReadingValid) Serial.print(temperatureC);
  else Serial.print("Unavailable");

  Serial.print(" C | Humidity: ");
  if (dhtReadingValid) Serial.print(humidity);
  else Serial.print("Unavailable");

  Serial.print(" % | Smoke/Gas: ");
  Serial.print(smokeDetected ? "DETECTED" : "Not detected");
  Serial.print(" | Alert: ");
  Serial.println(alertActive ? "ON" : "OFF");
}

void setup() {
  Serial.begin(115200);

  pinMode(MQ135_PIN, INPUT);
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(LED_PIN, LOW);
  digitalWrite(BUZZER_PIN, LOW);

  dht.begin();

  WiFi.mode(WIFI_AP);
  bool apStarted = WiFi.softAP(AP_SSID, AP_PASSWORD);

  Serial.println();
  Serial.println("=== FIREGUARD starting ===");
  if (apStarted) {
    Serial.print("Wi-Fi network: ");
    Serial.println(AP_SSID);
    Serial.print("Open this address in your phone browser: http://");
    Serial.println(WiFi.softAPIP());
  } else {
    Serial.println("Could not start the Wi-Fi access point.");
  }

  server.on("/", HTTP_GET, handleRoot);
  server.on("/api/status", HTTP_GET, handleStatus);
  server.begin();
  Serial.println("Web server started.");

  readSensors();
  lastSensorRead = millis();
}

void loop() {
  server.handleClient();

  unsigned long now = millis();
  if (now - lastSensorRead >= SENSOR_INTERVAL_MS) {
    lastSensorRead = now;
    readSensors();
  }
}