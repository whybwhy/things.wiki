# lightsail 로 local web server 세팅
 - ams 가입 
 - [lightsail 인스턴스 생성](https://lightsail.aws.amazon.com/)
    - 플랫폼 : linux/unix
    - 블루프린트 : os 전용 centos
 - mac 터미널으로 ssh 접속 
    - 아마존에서 제공하는 인스턴스는 속도가 느림
    - 인스턴스 관리
      - 퍼블릭 ip와 사용자 이름을 꼭 기억한다. (아마존 계정이나 계정id가 아니다) 
    - 아마존 계정관리에서 ssh키 파일(.pem)을 다운로드 받아 컴퓨터에 저장한다.
    - 터미널에서 
      - chmod 600 디렉토리경로/키파일이름.pem
      - ssh -i 디렉토리경로/키파일이름.pem 인스턴스사용자이름@퍼블릭ip // 난 여기서 실수 한게 아마존 계정을 넣었다... 
     - 접속 가능! 
 - local web server 구축
    - 인스턴스에 local web server 다운로드 받기 위해
      - [yum 설정과 npm 설치](http://mainia.tistory.com/5637)
      - [nodejs, npm 업데이트](https://velopert.com/1351)
      - [local web server 설치](https://github.com/lwsjs/local-web-server) // 설치만 할 것
 - aws 방화벽 
    - 인스턴스 관리 (위치 잘찾아야...)에서 네트워킹 탭에서 방화벽 추가 (ws에 설정된 포트)
    - 인스턴스 재시작, ssh 도 새로 시작 한후 local web server 서비스 시작
    - 인스턴스의 private ip와 local web server 로그에 나온 ip가 동일한지 확인 후
    - 인스턴스의 public ip로 접속!

- 고정아이피 등록 
- forklift 로 sftp접속 (22port)
- 인스턴스 설정이 바뀔때마다 인스턴스 중지 - 시작 작업 진행 (재부팅 ㄴㄴ), 터미널도 재시작
- mac terminal 에서 아래와 같은 메세지 발생과 함께 ws 셧다운
  packet_write_wait: Connection to 13.209.116.161 port 22: Broken pipe
  구글 검색 후 조치했으나 결과는 추후 확인
  https://coderwall.com/p/8ag5aq/ssh-broken-pipe-fix-mac-os-x


 
   

 