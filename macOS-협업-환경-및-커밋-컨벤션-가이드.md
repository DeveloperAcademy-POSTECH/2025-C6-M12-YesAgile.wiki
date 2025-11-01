
도구 | 최소 버전 | 설치 확인 | 없을 때 조치
-- | -- | -- | --
Git | 2.40+ | git --version | brew install git
Xcode | 16 이상 (Command Line Tools 포함) | xcode-select -p | App Store 또는 xcode-select --install


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>7️⃣ 첫 커밋 체크리스트</b></h2></span></p>


<pre><code># 최신 develop 기반 확보
git pull --rebase origin develop

# 새 브랜치 생성
git checkout -b feature/&lt;키워드&gt;

# 코드 작성 후 스테이징
git add .

# 커밋 (자동 포맷 검사 포함)
git commit

# 원격 브랜치 푸시
git push --set-upstream origin feature/&lt;키워드&gt;

# GitHub에서 PR 생성 → CI 성공 여부 확인</code></pre>


<p class="p1"><span class="s1"><hr></span></p>
<p class="p1"><span class="s1"><h2><b>8️⃣ 참고 자료</b></h2></span></p>
<p class="p1"><span class="s1"><ul><li>
<p class="p1"><a href="https://gitmoji.dev">Gitmoji 공식 사이트</a><span class="s1"><img src="file:///Attachment.tiff" alt="Attachment.tiff"></span></p>
</li><li>
<p class="p1"><span class="s1"><a href="https://github.com/nicklockwood/SwiftFormat">SwiftFormat 옵션</a></span><span class="s2"><img src="file:///Attachment.tiff" alt="Attachment.tiff"></span><span class="s1"> → </span>swiftformat --help</p>
</li><li>
<p class="p1"><a href="https://evilmartians.com/chronicles/lefthook">Lefthook 문서</a><span class="s1"><img src="file:///Attachment.tiff" alt="Attachment.tiff"></span></p>
</li></ul></span></p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">📘 <span class="s2"><b>작성 기준:</b></span> macOS (Apple Silicon / Intel 공통)</p>
<p class="p2">🧑‍💻 <span class="s2"><b>문서 목적:</b></span> DeveloperAcademy-POSTECH 2025-C4-M4-Connectivity 저장소 초기 세팅 및 커밋 규칙 안내</p>
<p class="p1"><span class="s1"><hr></span></p>
<p class="p2">원하신다면 이 내용을 <span class="s3">.md</span> 파일(<span class="s3">SETUP_GUIDE.md</span>)로 바로 만들어드릴 수도 있습니다.</p>
<p class="p2">파일로 저장하시겠습니까?</p>

</body>
</html>물론입니다. 아래는 요청하신 내용을 마크다운(MD) 문서 형식으로 정리한 버전입니다.
이 문서는 macOS (Apple Silicon/Intel 공통) 기준으로 작성되었습니다.

⸻

🧰 개발 환경 세팅 가이드 (macOS 공통)

1️⃣ 필수 도구 확인

도구	최소 버전	설치 확인	없을 때 조치
Git	2.40+	git --version	brew install git
Xcode	15 이상 (Command Line Tools 포함)	xcode-select -p	App Store 또는 xcode-select --install
Homebrew	4.0+	brew -v	[brew.sh 공식 설치 스크립트](https://brew.sh/)￼
Lefthook	자동 설치됨	―	brew install lefthook

💡 TIP: Apple Silicon(M1/M2/M3) 칩이라면 arch -arm64 brew … 명령을 사용하거나
/opt/homebrew 경로의 Homebrew가 정상인지 확인하세요.

⸻

2️⃣ 저장소 클론

git clone https://github.com/DeveloperAcademy-POSTECH/2025-C4-M4-Connectivity.git
cd 2025-C4-M4-Connectivity


⸻

3️⃣ 최초 1회 자동 세팅

make setup

🔧 Makefile 타깃 수행 작업
	•	scripts/*.sh 실행 권한 부여
	•	Lefthook 설치 (brew list lefthook 확인 후 필요 시 설치)
	•	Git 훅(.git/hooks/)에 Lefthook 스크립트 심볼릭 링크 생성
	•	커밋 템플릿(.gitmessage.txt)을 로컬 설정

git config commit.template .gitmessage.txt



✅ 성공 메시지:

설정 완료! 이제 커밋 시 자동으로 검사됩니다.


⸻

4️⃣ 브랜치 생성 규칙

git checkout -b feature/<키워드>     # 예) feature/login
git checkout -b bugfix/<키워드>      # 예) bugfix/keyboard-crash

🔍 check-branch.sh 훅 검사 항목

항목	규칙
허용 prefix	feature / bugfix / hotfix / refactor / release / test / ci / docs
형식	prefix/소문자·숫자·.-_

❌ 규칙을 어기면 커밋 전에 오류가 발생하므로 이름을 수정해야 합니다.

⸻

5️⃣ 커밋 메시지 작성 규칙 (업데이트 반영)

✅ 제목 형식

(Gitmoji␠)Type.␠요약 설명

	•	Gitmoji: 선택 사항 (예: ✨, 🐛, ♻️)
	•	Type.: 대문자로 시작 (예: Feat., Fix., Refactor.)
	•	요약 설명: 30자 이내 권장 (한 줄로 작성)

예시

♻️ Refactor. DateFormatter 인스턴스 개선
✨ Feat. 로그인 API 연동
Fix. 타이머 버그 수정

❌ 잘못된 예시

fix. 로그인 구현           # Type 소문자
Refactor: 구조 개선       # 구분자 오류
♻️Refactor.구조 개선       # 공백 없음

⚠️ 요약이 30자를 초과하면 경고만 표시되며 커밋은 가능합니다.

⸻

ℹ️ 본문 섹션 (선택)

본문에 다음 섹션이 존재하면 경고 없이 통과합니다.
누락되어도 커밋은 진행 가능하나 경고가 표시됩니다.

Why:
    왜 이 변경이 필요한가요?

How:
    어떤 방식으로 수정했나요?

Tag:
    #refactor #api #ci 등 검색용 태그

본문 섹션이 누락되면
“ℹ️ 선택 섹션 누락 경고” 메시지가 표시됩니다.

⸻

✅ 자동 검사 흐름 요약

항목	검사 여부	실패 시 동작
제목 형식	필수	❌ 커밋 중단
요약 길이	권장 (30자 이내)	⚠️ 경고만 출력
본문 Why / How / Tag	권장	⚠️ 경고만 출력
Merge / README.md	예외 처리	✅ 검사 생략


⸻

6️⃣ 문제 해결 가이드 (FAQ)

증상	원인 / 해결
make: lefthook: command not found	Homebrew PATH 미적용 → 터미널 재실행 또는 eval "$(/opt/homebrew/bin/brew shellenv)"
zsh: command not found: brew	Homebrew 미설치
커밋 시 ❌ 제목 형식 오류	Gitmoji·Type·요약 형식인지, Type이 대문자 시작인지 확인
커밋 시 ⚠️ 본문 섹션 누락 경고	Why / How / Tag 중 하나 이상 누락됨 (권장사항)
브랜치명 ❌ 형식 오류	예외 브랜치인지(main/develop 등) 또는 prefix 규칙 확인


⸻

7️⃣ 첫 커밋 체크리스트

# 최신 develop 기반 확보
git pull --rebase origin develop

# 새 브랜치 생성
git checkout -b feature/<키워드>

# 코드 작성 후 스테이징
git add .

# 커밋 (자동 포맷 검사 포함)
git commit

# 원격 브랜치 푸시
git push --set-upstream origin feature/<키워드>

# GitHub에서 PR 생성 → CI 성공 여부 확인


⸻

8️⃣ 참고 자료
	•	[Gitmoji 공식 사이트](https://gitmoji.dev/)￼
	•	[SwiftFormat 옵션](https://github.com/nicklockwood/SwiftFormat)￼ → swiftformat --help
	•	[Lefthook 문서](https://evilmartians.com/chronicles/lefthook)￼

⸻

📘 작성 기준: macOS (Apple Silicon / Intel 공통)
🧑‍💻 문서 목적: DeveloperAcademy-POSTECH 2025-C4-M4-Connectivity 저장소 초기 세팅 및 커밋 규칙 안내

⸻

원하신다면 이 내용을 .md 파일(SETUP_GUIDE.md)로 바로 만들어드릴 수도 있습니다.
파일로 저장하시겠습니까?