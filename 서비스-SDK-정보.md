* 개발중인 서비스의 **서비스 SDK 정보(URL, 인텐트 정보 등)** 수정 기능
* **개발자 Console**의 **My Service**로 이동
* **정보 등록/수정** 버튼 클릭

[[https://github.com/ktaidevelopers/GiGAGenie-Developers/blob/master/images/svcsdkinfo1.PNG]]

* 서비스 SDK 정보 등록 창

[[https://github.com/ktaidevelopers/GiGAGenie-Developers/blob/master/images/svcsdkinfo2.PNG]]
* 발화어 정보
    * **Invoke 명** - 3rd Party사의 발화문임을 기가지니가 인지할 수 있는 호출어입니다. '지니부대찌개'라고 입력하고, 나중에 기가지니에게 '지니부대찌개 메뉴 보여줘'라고 발화하면, 이 발화문이 '지니부대찌개'라는 3rd Party사의 서비스임을 인지하게 됩니다.  
* 서비스 SDK 신청 정보
    * **베이스 URL (개발용)** - 
    * **베이스 URL (상용)** - 
    * **인텐트(Action)** - 기가지니에게 어떠한 의도를 전달할 것인지에 대한 표현어(실행어)입니다.
    (참고) 만약에 어떤 메뉴를 시켜달라는 의도를 가진 발화문을 기가지니가 인지하도록 하고 싶을 경우, 이를 OrderMenu라는 인텐트로 정의하고, 이 인텐트는 모든 메뉴들의 단어를 포함하고 있는 Menu 사전과 주문한다는 단어를 포함하고 있는 PR-Order 사전의 조합으로 설정할 경우에, ‘라면사리 주문 해줘’, ‘우동사리 주문해줘’라는 발화문은 어휘사전을 통해 Menu라는 사전의 단어와 PR-Order라는 사전의 조합으로 인식되고, 이것은 OrderMenu란 인텐트가 추출될 수 있어 발화문의 의도를 파악할 수 있게 되는 것입니다.
    * **서비스 URL** - 
    * **Main Page 선택** - 