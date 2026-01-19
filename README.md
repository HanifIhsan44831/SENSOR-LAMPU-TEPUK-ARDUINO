boolean lampON = false;
bool lastSound = false;

const int sensorPin = A0;
const int relayPin  = 9;

const int threshold = 800;          // SESUAIKAN
const unsigned long lockTime = 100; // 2 detik
unsigned long lastTime = 0;

void setup() {
  pinMode(relayPin, OUTPUT);
  digitalWrite(relayPin, HIGH); // relay OFF (active LOW)
}

void loop() {
  int v = analogRead(sensorPin);
  bool sound = (v > threshold);

  if (sound && !lastSound && millis() - lastTime > lockTime) {
    lampON = !lampON;
    digitalWrite(relayPin, lampON ? LOW : HIGH);
    lastTime = millis();
  }

  lastSound = sound;
}
