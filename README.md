# Arduino
Мой первый опыт создание логических электросхем.
Я сделал простейшую схему, состоящую из светодиода, резистора и двух проводов подключенных к общей плате.
Суть первого задания заключалась в создании кода, который как итог работал с целью - мигание светодиода с задержкой.

void setup() {
  pinMode(7, OUTPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(7, HIGH);
  delay(3000);
  digitalWrite(7, LOW);
  delay(3000);

  Serial.println("Goasdf")
}

Далее я подключил в работу фоторезистор, который включал светодиод при затемнении (ниже 600)

int threshold = 600;
void setup() {
  
  pinMode(7, OUTPUT);
  pinMode(A0, INPUT);
  Serial.begin(9600);
}

void loop() {
  int photo = analogRead(A0);

  if(photo > threshold) {
    digitalWrite(7, HIGH);
  }
  else {
    digitalWrite(7, LOW);
  }
  Serial.println(photo);
}


