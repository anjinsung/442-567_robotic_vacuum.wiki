# 로봇청소기 하드웨어 분석
 
## 청소기 본체의 구조 대략 분석

### 윗면 

라이다 센서와 스크린, 조작버튼이 있음.

### 아랫면 

세개의 바퀴와 배터리 홀더, 롤러가 달려있는 먼지 흡입구가 있음. 배터리는 탈착식

전진방향을 기준으로 뒤에는 보조바퀴가, 좌 우에는 각각의 구동모터를 부착한 바퀴가 있음.

앞 부분의 양 옆에는 회전하여 먼지를 중앙의 흡입구로 보낼 수 있게 하는 먼지털이가 있음.

### 측면

전진 방향을 기준으로 앞면에 충돌 센싱을 위한 범퍼가 있음. 
내부에는 스위치가 존재하여 범퍼로 외부와 부딪힐 경우 신호 발생하는 구조. 
로봇 청소기의 구동영상들을 살펴본 결과 범퍼로 부딪혀서 주변환경을 인식하는 것이 이동방향을 결정하는 데 있어 상당 부분을 차지하는 것으로 보여짐.

### 내부

내부에는 보드와 먼지통, 범퍼 부분쪽에 3 ~ 5 개의 초음파 센서등이 있음.

### 센서 분석 

내부의 센서 종류 대략 정리 - 12 sensors (LDS, wall, dust bin, collision, ultrasonic radar, cliff, electronic compass, gyroscope/accelerator, drop, speedometer, and fan speed)

현재 프로젝트에서는 충돌센서, 클리프 센서, 지자기 센서,  자이로/ 가속도 센서 추가 필요 예상.

센서 설명 링크

충돌 센서 - https://m.blog.naver.com/dokkosam/221216916133

자이로 / 가속도  센서 - https://blog.lgcns.com/1101

지자기 센서 - https://www.rohm.co.kr/electronics-basics/sensors/sensor_what2

### 그 외 참고자료

유튜브 링크

https://www.youtube.com/watch?v=D1_yyYoKACs

https://www.youtube.com/watch?v=wglJz23Gt4w

https://www.youtube.com/watch?v=_elZ3Svbjow

글 링크

https://www.xiaomitoday.com/xiaomi-mi-robot-vacuum-disassembled/

https://syonyk.blogspot.com/2018/12/roomba-i7-teardown-with-the-waving-cat.html

http://magazine.hellot.net/magz/article/articleDetail.do?flag=all&showType=showType1&articleId=ARTI_000000000038297&articleAllListSortType=sort_1&page=1&selectYearMonth=200707&subCtgId=



## 청소기 특허 자료 내용 정리

청소기 특허 자료 링크

https://patents.google.com/patent/WO2017200345A1/ko

내용 정리 링크

https://drive.google.com/open?id=1YeuM2isiRc6mxUg0_Gu14oBUbcgHgWDo



## 로봇 청소기 하드웨어 블럭 다이어그램 자료 링크

https://www.st.com/en/applications/home-and-professional-appliances/robot-vacuum-cleaners.html

https://toshiba.semicon-storage.com/ap-en/semiconductor/application/robot-cleaner.html

https://e2e.ti.com/blogs_/b/analogwire/archive/2019/07/17/understanding-the-world-of-vacuum-robots-with-motor-drivers

https://www.microchip.com/design-centers/motor-control-and-drive/applications/robot-vacuum-cleaner

## 아두이노 주행 로봇 만들기

참고 글 링크 :

https://blog.naver.com/PostList.nhn?blogId=thumbdown&from=postList&categoryNo=9

http://blog.daum.net/_blog/BlogTypeView.do?blogid=0ZPt7&articleno=2739&_bloghome_menu=recenttext

결과 

https://youtu.be/AkJAADH8Nwk

![](https://user-images.githubusercontent.com/52625568/76684571-53f1e500-6650-11ea-8686-1c15bec5bcf8.jpg)

이슈

모터 출력이 너무 약함 -> 모터 드라이버 전원 인가용 충전 가능 배터리 필요

각 모터 출력이 상이함 -> 보정중

청소기 모듈 -> 제작중