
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

# Install Arduino IDE on Raspberry pi and set up for rosserial 

라즈베리파이에서 라즈비안 버전 확인 - https://toytvstory.tistory.com/1564

랩탑에서 아두이노 설치파일 다운로드 - https://www.arduino.cc/en/main/software

아두이노 설치파일 이전 버전 링크 - https://www.arduino.cc/en/Main/OldSoftwareReleases

scp커맨드로 랩탑에서 라즈베리 파이로 아두이노 설치파일(tar형식 파일) 전송

압축파일 압축풀고 압축 푼 디렉토리내 라이브러리 디렉토리 경로 확인

자신이 지정해준 캣킨 폴더 내에서 아래 커맨드 차례로 실행

    catkin_make
    echo "source $HOME/catkin_ws/devel/setup.bash" >> ~/.bashrc
    cd src
    sudo git clone https://github.com/ros-drivers/rosserial.git
    cd ..
    catkin_make

    # catkin_make install -> 오류로 인해 커맨드 실행 실패 했으나 rosserial 패키지 설치에는 성공

위에서 압축을 풀어준 아두이노 디렉토리에서 아래 커맨드 차례로 실행

    cd ~/Arduino/libraries/
    rm -rf ros_lib
    rosrun rosserial_arduino make_libraries.py 

# Raspberry pi VNC Setting

link : https://websetnet.net/ko/remote-desktop-xrdp-raspberry-pi-monitor-ubuntu-desktop-remmina-wlan/

# rosserial helloworld!

link : https://hagler.tistory.com/147?category=747729

+ bashrc 설정도 변경해주면 좋음

링크 : http://enssionaut.com/xe/board_robotics/812
