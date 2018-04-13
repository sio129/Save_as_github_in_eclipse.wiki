#   Eclipse 프로젝트를 Github로 연결하는 방법

1. Github.com 회원가입

2. 이클립스 내에 Github에 올릴 저장소를 만든다.
   * 프로젝트 우클릭 -> Team -> Add to index 클릭 
   * 프로젝트 우클릭 -> Team -> Commit 클릭
   * git Staging 콘솔창에서 -> commit message -> install commit 코드 입력(로컬에 만든 저장소에 저장한다)

3. Github에 연동
   * 프로젝트 우클릭 -> Team -> push Branch 'Master' -> URL에 (Github 자신의 URL)적용 -> Finish

4. 이클립스에 프로젝트의 코드가 변경된걸 연동하고 싶을떄
   * Git Staging에서 Unstaged changes 에 파일이 생긴다 드래그앱드랍으로 -> Staged Changes에 추가
      -> commit message에 (변경된 코드 간략설명) 예: hello world 메시지추가 
      -> commit and push(push는 원격 저장소에 변경된 내용을 반영하는 과정)


> tip : git staging 콘솔창이 안보이면 window -> show view - other -> git staging 검색해서 클릭
