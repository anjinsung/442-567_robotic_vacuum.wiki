
# 사전 준비

* 환경 설정

sd 카드에 라즈비안 (Raspbian Buster) 설치 + 라즈베리파이에 ssh 접속

https://geeksvoyage.com/raspberry%20pi/install-pi-wo-monitor/

외장하드에 우분투 (Ubuntu 18.04.3 LTS) 설치 

https://jeongwookie.github.io/2019/05/21/190521-ubuntu-install-usb/

 ~ 외장하드로 부팅 하기 위해서는 BIOS에 진입하여 부팅 순서(USB Hard disk를 최상위로)와 부팅 모드(LEGACY -> UEFI)를 변경해주어야함

우분투 설치 중/후 프리징 현상 해결법

https://www.dell.com/support/article/kr/ko/krbsd1/sln306327/linux-%EB%B6%80%ED%8C%85%EC%9D%84-%EC%9C%84%ED%95%9C-nomodeset-%EC%BB%A4%EB%84%90-%EB%B6%80%ED%8C%85-%EC%A4%84-%EC%98%B5%EC%85%98-%EC%88%98%EB%8F%99-%EC%84%A4%EC%A0%95?lang=ko

우분투 부팅시 GRUB 모드 진입 방법 

https://platformengineer.tistory.com/47

결과 화면

![](https://user-images.githubusercontent.com/52625568/73530426-d08f8200-445b-11ea-9a74-fea4c882b904.png)

# Install ros-melodic on raspberry pi 4

https://www.seeedstudio.com/blog/2019/08/01/installing-ros-melodic-on-raspberry-pi-4-and-rplidar-a1m8/

윗 글의 스텝 3까지 진행

# Install Arduino IDE on Raspberry pi and set up for rosserial (오류가 많아서 갱신중)

라즈베리파이에서 라즈비안 버전 확인 - https://toytvstory.tistory.com/1564

랩탑에서 아두이노 설치파일 다운로드 - https://www.arduino.cc/en/main/software

    for older version - https://www.arduino.cc/en/Main/OldSoftwareReleases

scp커맨드로 랩탑에서 라즈베리 파이로 아두이노 설치파일(tar형식 파일) 전송

https://makeit402.blogspot.com/2017/08/How-to-install-arduino-IDE-on-raspberry-pi.html

윗 글(링크)에서 설치파일 다운로드 후의 과정부터 설치 진행