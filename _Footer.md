## Git 연결

파이참 연결할때 Github 연결 토큰 생성할때 유의점

토큰 생성할때 아무것도 체크를 안한 상태로 생성된 토큰을 로그인에 넣으면 아래와 같은 오류가 뜹니다.
Incorrect credentials. Access token should have 'repo' and 'gist' scopes.

그래서 repo 와 gist 를 체크한 후에 토큰 생성을 한 후에 접속하면 접속이 잘됩니다.
해당 항목이 의미하는 바는 잘 모르겠네요.. 