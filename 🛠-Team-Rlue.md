# Fundamental Rule
- 평일 오후 8시(20:00 ~ minimum 22:00)
- 일요일 오후 3시~ (15:00 ~ )
- 회의는 누구나, 기본적으로 모든 사람의 의견이 필요할 때 언제든 요청할 수 있다.
- merge는 모든 팀원이 자리에 없다면 진행하지 않는다. (= 반드시 모든 팀원이 자리에 있을 때만 merge 진행)
- 파일명, 폴더명에 이름 작성 간 공백은 '_' '언더바' 로 표현 한다.
- 카멜 네이밍을 디폴트로 한다. 컴포넌트는 파스칼 네이밍을 따른다._(ex. 복합명사일 경우, Community + Page = CommunityPage)_

# 브랜치 이름 형식
- feature/'기능이름'의 형식으로 표현한다. 
>ex)feature/login, feature/community

# Pull Request 제목 형식
_`[Client]/edit: readme/문장수정`
`[작업구분]/edit: 파일명, 간략한 작업내용`
- commit message 작성 시, 예시의 Format을 따른다.
- 같은 파일의 수정 시, 버전은 no.0부터 시작하여, 업데이트를 거칠 때마다 끝자리를 1씩 올린다. ex.) #88.0 -> #88.1 -> #88.2
- 2번째 작업 번호는 Client와 Server를 다르게 사용한다.
- Comment에 작업 내용의 상세 디테일을 첨가한다.

# Commit 규칙
- 첫글자는 대문자로 작성한다.
- 동작_기능 형식으로 작성한다.
> 예시) Add_login , Fix_mainpage

참고예시)

Fix authentication method
* CABVerification.java: 15번째 줄 인증 메소드의 인자를 현 정책에 맞게 고쳤다.
* JSONFormat.java: 이 커밋은 이 파일에 적절한 로깅 메소드를 추가한다.
* MainView.java: 약간의 리팩토링.

# 코딩규칙: 변수, 함수, 컴포넌트 이름
- Camel-case를 사용한다. _ex) clientLogin_
- Component 이름은 대문자로 시작한다.

# 파일 & 생성자 이름
- 모든 파일, 폴더명의 빈칸은 '_' '언더바' 로 표현 한다.
- 영문 명은 소문자로 작성한다.

# 통일할 문법
- id, class를 정할때, 공백은 '-'로 표현한다. _ex)nav-container , nav-title,_