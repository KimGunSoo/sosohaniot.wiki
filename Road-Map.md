# 라즈베리파이로 드론을 만들자!

### ~~Stage1 : 라즈베리파이 개발환경을 꾸민다.~~ (완료)
* **Done** : 2015.04.13 ~ 2015.04.22
* 우선 개발환경을 정한다. 라즈베리파이에 올릴 OS 를 결정한다.
* 코드를 컴파일해서 바이너리를 라즈베리파이에 옮겨서 실행해볼 수 있는 PC 환경을 만든다.

> 한 사람이 VM img 로 만들어서 사용하는 것은 어떨까요?
> AWS 에 VM 하나 사서 그걸 다 같이 쓰는 것도?

##### 원격으로 라즈베리파이를 조정할 수 있어야 한다. 
* 라즈베리파이에 직접 모니터와 키보드를 연결하여 사용할 것이 아니기 때문에, ssh 같은 것을 통해 라즈베리파이에 접속할 수 있는 환경을 만들어야 한다.

> 기왕이면 라즈베리파이는 집에 다 두고 늘 켜두는 것도 괜찮을 것 같아요. 유동 IP 를 쓴다고 해도 한 번 받아둔 IP 가 변하지 않아서 일반적으로는 아무대서나 접속할 수 있으니...

### ~~Stage2 : 라즈베리파이 기본 구성을 이해한다.~~ (완료)
* **Done** : 2015.04.13 ~ 2015.04.22
* 보드의 기본적인 HW 구성을 이해하자.

### ~~Stage3 : 모터를 컨트롤해보자.~~ (완료)
* **Done** : 2015.04.23 ~ 2015.05.28
* 1차 목적 : 원격 스위치 컨트롤러
* 2차 목적 : 모터 여러 개를 컨트롤 해보자.
 * 드론의 날개와 RC 카의 바퀴
* Close state : 모터의 기본 컨트롤 완료 (go, back)

### ~~Stage4 : 무선으로 연결해보자.~~ (완료)
* **Done** : 2015.05.22 ~ 2015.05.28
* wifi device를 장착하여 무선환경을 구축하자.
* [usb wifi dongle 예시](http://robomecha.co.kr/product/detail.html?product_no=274&cate_no=93&display_group=1&cafe_mkt=naver_ks&mkt_in=Y&ghost_mall_id=naver&ref=naver_open&NaPm=ct%3Di8ji10ds%7Cci%3D269853761570f4121056669d2c821669faae6bf1%7Ctr%3Dslsl%7Csn%3D220611%7Chk%3Dff3f88054a24dd71973a7719f9215f5ce143b18d)

### Stage5 : 스마트폰으로 조정할 수 있게 해보자.
* 기능에 맞는 안드로이드 App을 만들자.

### Stage6 : 카메라를 달아보자.
* [카메라 설정](http://www.icbanq.com/pbloger/board_View.aspx?number=303)

### Stage7 : 모터를 세부적으로 제어하자
* 속도제어, 방향제어

### Stage8 : 배터리를 달아보자.
* Micro USB socket 5V, 2A 대신 배터리를 달아보자.
* www.youtube.com/watch?v=6Wj7bu3MkI8

### Stage9 : 목표를 재산정 하자.
* 지금까지의 경험과 한계점들을 토대로 드론이나 RC 카 중 선택하자.
* 혹은 완전 다른 아이디어를 모색하자.
* [film yourself](https://www.youtube.com/watch?v=tc7AZWaHm4o)
* [RC car + camera](https://www.youtube.com/watch?v=E-lXtJrgLvQ)
* [AA 건전지](https://www.youtube.com/watch?v=iErFlwIdk0I)
* https://www.youtube.com/watch?v=a9dF4WGi0zg

