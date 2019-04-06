## 1. GitHub 이란 
> 출처1 : https://blog.naver.com/algorithmjobs/221327059445

> 출처2 : https://brunch.co.kr/@thswlsgh/7

> 출처3 : https://medium.com/@psychet_learn/git-%EC%82%AC%EC%9A%A9%EB%B2%95-3%EC%9E%A5-github-%EC%9D%B4%EC%9A%A9%ED%95%98%EA%B8%B0-f53e765844e3

> 출처4 : https://youtu.be/p3aPTfgExOw (간결하게 설명된 유튜브 영상) 

> 참고자료 : https://www.slideshare.net/ibare/dvcs-git?next_slideshow=1 (슬라이드) 
***

### Git 
소스코드를 효과적으로 관리하기 위해 개발된 분산형 버전 관리 시스템

리누스 토발즈가 리눅스 커널을 효율적으로 관리하기 위해 개발 

### Git을 사용하는 장점
* 오류가 발생했을 때 복구 (원복) 가능  
* 소스 코드 변경 내용 및 변경한 사람 추적 
* 프로젝트 진행 중 과거의 특정 시점으로 회귀 가능  
* 여러 사람과 하나의 프로젝트 협업 개발 가능


### GitHub 
분산 버전 관리 툴인 Git을 사용하는 프로젝트를 지원하는 웹호스팅 서비스

Git 저장소를 웹서비스로 제공 

* 소셜 소스코드 공유 
* 개발자들의 쇼셜 미디어 
* Remote 저장소 기능 + 웹브라우징 기능 제공 


### Git의 일반적인 사용 시나리오 
1. 중앙의 소스 저장소를 두고 각 개발자가 저장소를 로컬에 CLONE
2. 주요 변경 내역마다 로컬에 COMMIT하여 기록 남기기 
3. 서버에 반영할 내역은 PUSH하여 밀어넣기
   * PULL할 내역이 있을 때에는 PUSH가 되지 않음. 먼저 PULL을 해야 함 
4. 로컬에 없는 내역은 PULL하여 당겨오기 


### Git 필수 용어
* 저장소 (Repository) : 소스코드 저장소 
* Clone : 원격지 저장소를 로컬에 복제하여 로컬 저장소 생성
* Index : COMMIT할 파일들의 스냅샷 
* Commit : 추가/수정/변경 내역 저장 단위 
* Push : 원격지 저장소에 반영되지 않은 로컬 저장소 내역을 PUSH 
* Pull : 로컬 저장소에 반영되지 않는 원격지 저장소 내역을 PULL 
* Branch : 저장소 내에서 독립된 커밋 공간. 기본 브랜치는 master 


### GitHub Desktop 
https://desktop.github.com/


## 2. GitHub 계정 만들기 & 팀원 초대 하기
> 출처 : http://www.itpaper.co.kr/github%EC%97%90-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%83%9D%EC%84%B1%ED%95%98%EA%B3%A0-%ED%8C%80%EC%9B%90-%EC%B4%88%EB%8C%80%ED%95%98%EA%B8%B0/

***



## 3. Project 관리하기 
> 출처 : https://gurumee92.tistory.com/114

***

회사/프로젝트의 질문, 새로운 기능, 개선 사항, 버그 픽스 등 회사에서 할 수 있는 모든 논의 사항들을 공유 및 관리할 수 있습니다. 

### project 생성하기 
project를 생성하기 전에 우선 repository가 준비되어 있어야 합니다. 

실제 소스 코드가 저장되는 곳이 repository이며, 코드에 대한 이슈 트래킹을 전체적으로 관리할 수 있는 것이 project라고 생각하면 좋을 것 같습니다.

한 repository에 여러 개의 project를 생성할 수 있습니다. 

### 티켓 만들기
먼저 To do 컬럼에서 +를 눌러 보세요 그러면, 티켓에 대한 내용을 입력할 수 있는 칸이 제공될 것입니다. 

참고적으로 Github에서는 티켓이 아닌 카드라고 표현하고 있습니다. 

또한 카드들을 담고 있는 것은 컬럼이라고 하며, 일종의 카드(티켓)의 상태를 표현합니다. 

### 티켓 발급하기 
티켓을 발급하려면 티켓 오른쪽 위에 있는 ... 토글을 클릭한 후, Convert to issue를 눌러주세요.

그러면 다음 입력 모달이 뜹니다. 필요 정보를 넣은 후, Convert to issue 버튼을 클릭해 주세요. 

그러면 티켓의 모양이 약간 변할 것입니다. 이후에 Issues 메뉴를 눌러 이슈가 발급된 것을 확인해주세요. 

## 4. RStudio - GitHub 연동 
> 출처 : http://datum.io/rrstudiogithub-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0/
***


## 5. Python(PyCharm) - GitHub 연동
> 출처 : https://lsjsj92.tistory.com/364
*** 
