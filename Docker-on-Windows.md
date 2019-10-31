# Windows 10 이하
  
## 1. Hyper-v Management 를 Windows 7에 설치한다.

   => Windows 7 SP1용 원격 서버 관리자 다운로드 : https://www.microsoft.com/ko-kr/download/details.aspx?id=7887

## 2. Hyper-v Management 를 활성화 한다.

   => 제어판→ 프로그램 및 기능→ windows 기능 사용/사용 안함 → 원격서버 관리도구→역할 관리 도구->Hyper-v 도구 체크

## 3. Hyper-v Management가 정상적으로 작동되는지 확인 한다.

  => 시작->관리도구->Hyper-v 관리자를 클릭하면 Hyper-v 관리자 메뉴가 오픈된다.

## 4. 로컬 장비의 CPU가 하드웨어 가상화를 지원하는지 확인 한다.

  => Hardware-Assisted Virtualization Detection Tool 다운 및 실행 : https://www.microsoft.com/en-us/download/details.aspx?id=592

## 5. docker Tools on windows를 다운로드 하여 설치한다. 

   => https://docs.docker.com/toolbox/toolbox_install_windows/

## 6. doker quickstart teminal을 실행한다.

## 7.  docker가 정상적으로 동작하는지 확인 한다.

  => docker --version

  => docker-compose -viersion

  => docker-machine --version


_참고로 linux 이외의 OS에 Docker를 설치할 경우 Docker 수행을 위한 linux VM이 설치되는데, Windows 의 경우는 Hyper-v 관리자에 VM을 생성하도록 되어 있습니다._

_그러나 Windows Hyper-v는 VM이 아닌 물리적인 장비에서 사용할 수 있는 기능이므로 Windows VM에 Docker설치 하면 안되는 거 같습니다._



## Windows 10 이상
아래 링크 가이드 문서 참조
[Docker on Windows 10](https://github.com/ykhwang/ykhwang-github.com/blob/master/Program%20Install%20on%20Windows%20Docker.pdf)