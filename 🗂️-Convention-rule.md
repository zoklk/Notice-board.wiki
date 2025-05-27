<html>
<body>
<hr>
<p>본 프로젝트에서는 협업의 일관성을 위해 다음과 같은 <strong>Commit 및 Pull Request 규칙</strong>을 따릅니다.</p>

<h2>1️⃣ Commit Convention</h2>
<p>커밋 메시지는 다음과 같은 형식으로 작성합니다:</p>
<pre><code><p>&lt;타입 소문자&gt;: &lt;간단한 설명&gt;</p>
[본문(선택 사항)]
- 1번 내용
- 2번 내용
  2번 내용    // 앞에 공백 2칸
  2번 내용
</code></pre>


<h3>1-1. Commit Type</h3>

타입 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
docs | 문서 수정 (예: README, Wiki 등)
style | 코드 의미 변경 없는 스타일 수정 (포맷, 세미콜론 등)
refactor | 기능 변화 없는 코드 구조 개선 (리팩토링, 모듈 분리 등)
test | 테스트 코드 추가 및 수정
chore | 기타 변경사항 (빌드 작업, 패키지 매니저 설정, 린트 설정 등)
config | 설정 파일 관련 작업 (e.g., yml, yaml, CI/CD 설정 등)


<h3>1-2. 예시</h3>

<pre><code>feat: 로그인 기능 구현

- 잘못된 비밀번호 시 401 반환하도록 수정
</code></pre>
<pre><code>refactor: UserService 코드 리팩토링

- 중복 로직 제거 및 함수 분리
</code></pre>


---
<h2>2️⃣ Pull Request Convention</h2>
<p>PR 생성 시 다음 템플릿을 사용합니다.</p>

<h3>2-1. PR 제목</h3>
<pre><code>&lt;타입&gt;/&lt;이슈번호&gt; 작업 요약
ex. Feat/#12 회원가입 API 구현
</code></pre>


<h3>2-2. PR 본문 템플릿</h3>
<pre><code class="language-markdown">
<p>## 🚀 작업 내용
- 무엇을 구현했는지 요약</p>

<p>## 📸 이슈 번호
작업과 연관된 이슈를 명시</p>

<p>## 👀 Focus Commits [Optional]
- 커밋 해시: 간단한 설명
- 커밋 해시: 간단한 설명</p>

<p>## ✍ 궁금한 점
- 문제사항
- 이슈사항
- 같이 논의하면 좋을 것 같은 부분</p>
</code></pre>
</body></html><!--EndFragment-->
</body>
</html>