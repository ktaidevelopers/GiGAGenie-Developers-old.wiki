  
  
### [GiGA Genie + IoT 단말 제어 개발 가이드 바로가기](https://github.com/ktaidevelopers/GiGAGenie-Developers/blob/master/GiGA%20Genie%2BIoT%20%EB%8B%A8%EB%A7%90%20%EC%A0%9C%EC%96%B4%20%EC%84%9C%EB%B9%84%EC%8A%A4%20%EA%B0%80%EC%9D%B4%EB%93%9C_180906.pdf)

해당 시나리오는 **IoT Makers 및 홈 IoT API와 별개**로,  
기가지니 웹 앱 서비스를 기반으로 3rd Party의 IoT 단말을 제어하는 개발 시나리오 입니다.  

[기가지니 웹 앱 서비스 소개 자료](https://github.com/ktaidevelopers/GiGAGenie-Developers/blob/master/AI%20Kits%20%EA%B0%9C%EB%B0%9C%EC%9E%90%20%EA%B5%90%EC%9C%A1_180625.pdf)

방식 : 기가지니 웹 앱 서비스 + 화면 UI 없이 명령만 전달  
최초 연동 시, QR 코드로 앱 연동을 하게 하는 경우는 해당 인텐트만 Full Window with Sound로 진행

※ IoT 단말 제어 발화 -> 서비스 실행 (단말 제어 명령 3rd Party에 전달) -> 서비스 강제 종료  
＃ 기가지니에서 3rd Party 웹 서버로 기기 제어 명령 전달 후 바로 서비스 종료 처리
