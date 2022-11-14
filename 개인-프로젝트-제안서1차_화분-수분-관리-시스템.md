# 화분 수분 관리 시스템 제안서
1. 화분 수분 관리 시스템 소개
2. 화분 수분 관리 시스템 설계

***

## 1. 화분 수분 관리 시스템 소개

스마트폰과 연동하여 화분내 흙의 습도를 확인하여 표시하고, LED와 부저를 사용하여 알리는 시스템이다.

측정된 값이 정해놓은 습도 기준치보다 작으면, 부저를 울리고 LED를 점등한다. 기준치보다 크면, 부저를 울리지 않고 LED를 점등하지 않는다. 

![tempsnip](https://user-images.githubusercontent.com/101073648/198040301-1010b955-6795-4819-8081-a97ec33d16b5.png)
(구성도)

***
## 2. 화분 수분 관리 시스템 설계

![tempsnip2](https://user-images.githubusercontent.com/101073648/198041371-e4eb4a58-e282-4461-959d-4d9a76fd6c00.png)

> * 라즈베리파이4 (RaspberryPi 4)
> * 토양 수분 센서 (Soil Moisture Sensor)
> * 버저 (Active Buzzer)
> * 발광 다이오드(LED)

## 실행 과정

1. 네트워크 구성

![image](https://user-images.githubusercontent.com/101073648/198042768-ea715f3d-0792-44f3-94d4-373862487118.png)

라즈베리파이와 공유기와 LAN 연결, 공유기와 스마트 폰을 WLAN으로 연결한다.

현재 프로그램 소스 상의 IP 주소는 임의로 정해져 있으므로 사용하고 있는 AP의 네트워크 구성을 살펴 알맞은 IP 주소를 확인하고, 스마트 폰 프로그램에서 IP 주소를 변경하여 연결한다.

2. 라즈베리파이 프로그램 실행

![image](https://user-images.githubusercontent.com/101073648/198042957-c0062ed5-afb2-4c9b-b6df-7d37d7fdee77.png)

라즈베리파이를 실행하여, 무선 네트워크 구성이 완료되면, 라즈베리 터미널을 열어 작성한 예제 프로그램을 실행한다. 실행은 해당 폴더의 실행파일이 있는 위치를 사용한다.

![image](https://user-images.githubusercontent.com/101073648/198043080-55b3ad91-a993-43d9-9266-9eafd2737db2.png)

서버가 준비되면, 클라이언트의 연결을 기다리며 대기하고, 안드로이드 프로그램이 실행되고 Connection 버튼을 눌러 연결한다.

3. 프로그램 실행 및 스마트 폰으로 전송

![image](https://user-images.githubusercontent.com/101073648/198043325-64c6b02e-9a9d-435d-97d8-e0642bc455ca.png)

프로그램이 실행되면 온/습도 값을 센싱하여 스마트 폰으로 전송한다.

