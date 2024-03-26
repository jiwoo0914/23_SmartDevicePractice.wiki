## 외부 LED 제어


<img width="842" alt="스크린샷 2024-03-20 144537" src="https://github.com/jiwoo0914/23_SmartDevicePractice/assets/163699623/6c23fc11-87d3-42ec-ac79-744d58d4b6cd">

코드를 입력해준 후에 버튼을 눌러주면


https://github.com/jiwoo0914/23_SmartDevicePractice/assets/163699623/00cb9e09-8908-4fd0-aa08-ae10b444eba7


이렇게 LED에 불이 들어오는 모습을 확인할 수 있다.



## 코드 작성

const int ledPin = 4;
void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {

  for (int i = 0; i <= 255; i++) {

    analogWrite(ledPin, i);
    delay(15);
  }

  for (int i = 255; i >= 0; i--) {

  analogWrite(ledPin, i);
  delay(15);
  }
}

<img width="844" alt="스크린샷 2024-03-20 152232" src="https://github.com/jiwoo0914/23_SmartDevicePractice/assets/163699623/c6e9787b-43d8-4f71-a2c5-a4823e0bbb05">


https://github.com/jiwoo0914/23_SmartDevicePractice/assets/163699623/955d1076-3d74-4c6e-87a7-587616dc197f


## 버튼 모듈듈 (스위치)

const int buttonPin = 33;
const int ledPin = 4;
int buttonState = 0;

void setup() {

  pinMode(ledPin, OUTPUT);

  pinMode(buttonPin, INPUT);
}

void loop() {

  buttonState = digitalRead(buttonPin);

  if (buttonState == LOW)

    digitalWrite(ledPin, HIGH);
  } else {

    digitalWrite(ledPin, LOW);
  }
}


# EP32 구성

![ESP32-pinout](https://github.com/jiwoo0914/23_SmartDevicePractice/assets/163699623/9d5d7bcf-3626-4aab-9aa9-c00279f232a7)


