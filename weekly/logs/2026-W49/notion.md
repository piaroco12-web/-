# 노션 주간 정리 — 2026-W49 (11/28~12/04)

## 1. AI·코딩 기술 역량

- [Codex] [11/28] 공정한 로봇 문지기 이미지·데이터 테이블 제작 — 언리얼용 PNG 21개와 CSV 6개, 학습 검증 스크립트를 제작하고 공정한로봇문지기/codex_assets 및 codex_data에 저장했다. 손님 12가지 합성을 확인했다. 학습 보완 전 오판… (+3) (https://app.notion.com/4263efbf1f7a81c7af26da35980e34c1)
- [Claude] [11/28] [부이] 언리얼 5.8 Android 빌드 요구 버전 확인 — Epic 공식 문서 「Android development requirements for Unreal Engine」(https://dev.epicgames.com/documentation/en-us/… (https://app.notion.com/4263efbf1f7a8139a170f1d436549570)
- [Claude] [11/28] [뮤즈] 언리얼 5.8 MCP 서버 연결 끊김 해결책 요약 — Unreal Engine 포럼 글 https://forums.unrealengine.com/t/5-8-experimental-modelcontextprotocol-mcp-server-instantl… (https://app.notion.com/4263efbf1f7a81b7a54edcdf27212a69)
- [Codex] [11/28] 공정한 로봇 문지기 언리얼 가져오기 스크립트 — 언리얼 에디터용 PNG·CSV 가져오기 스크립트, 실행 안내와 dry-run 결과를 공정한로봇문지기/codex_ue에 저장했다. py_compile과 명시적·자동 dry-run에서 텍스처 21개,… (https://app.notion.com/4263efbf1f7a81f89d18f024f2a7e4ca)
- [Claude] [11/28] 공정한 로봇 문지기 — P0 언리얼 환경 구축·MCP 연결 완료 — UE 5.8.4 확인, RobotGate 프로젝트 생성, MCP 플러그인 설정 스크립트 적용, MCP 서버 기동·시험 큐브 생성, Claude Code에 unreal-mcp 연결. 코덱스 가져오기… (https://app.notion.com/4263efbf1f7a8190accbc6862ed63cdb)
- [Codex] [11/28] 공정한 로봇 문지기 언리얼 MCP 읽기 전용 점검 — codex_ue에 check_project.py와 실측 결과를 저장했다. py_compile을 통과했다. 23:38 기준 P1은 24개 중 19개 확인, 구조체 5개 미확인이다. P2 데이터 테이블… (https://app.notion.com/4263efbf1f7a8163bc39d044cf711f69)
- [Claude] [11/28] [피클] 언리얼 String Table CSV 가져오기 형식 확인 — Epic 공식 문서에서 Unreal Engine 5.x의 String Table을 CSV로 가져올 때(Import from CSV) 필요한 열 이름(예: Key, SourceString)과 인코딩,… (https://app.notion.com/4263efbf1f7a817b9bd6f14e69dcfc78)
- [Claude] [11/28] [뮤즈] 언리얼 '패키지 복원' 창 끄는 설정 찾기 — Unreal Engine 5.x 에디터를 비정상 종료한 뒤 다시 켤 때 뜨는 'Restore Packages(패키지 복원)' 창을 띄우지 않게 하는 에디터 설정 이름(Editor Preference… (https://app.notion.com/4263efbf1f7a81c8aa3bda145e2588fe)
- [Codex] [11/28] 공정한 로봇 문지기 문자열표·게임모드 배열 변환 — 기존 CSV에서 문자열표 40행과 게임모드 배열 9개를 만들고 codex_data에 저장했다. 검증 5항목이 통과했다. JSON만으로 보완 전 Hat 오판 3/6과 보완 후 HasInvite 오판… (https://app.notion.com/4263efbf1f7a817b841cd1c97d76342d)
- [Claude] [11/29] 공정한 로봇 문지기 — P1 회색 상자 완료(화면 S0~S5 전환) — 언리얼 MCP로 L_Gate 레벨(임시 도형·고정 카메라), 게임모드, 위젯 7개와 버튼 전환을 만들고 플레이에서 S0→S5→S0 전환을 확인. 구조체 대신 String Table·배열로 설계 변경… (https://app.notion.com/4263efbf1f7a81a79576ce7295d157d1)
- [Codex] [11/29] 공정한 로봇 문지기 P2 에디터 작업 — UE 5.8.4에 문자열표 40행, 게임모드 배열 9개, 학습·판정 함수와 검증 이벤트를 반영하고 블루프린트 10개를 컴파일·저장했다. 별도 창 플레이에서 Hat 오판 3 → HasInvite 오판… (https://app.notion.com/4263efbf1f7a816c86baf5dad16d51ab)
- [Codex] [11/29] 공정한 로봇 문지기 P3 에셋·화면 적용 — 텍스처 21개를 UE 에디터에 가져오고 위젯 7개에 배경·로봇·제목판과 S0 로고를 적용해 컴파일·저장했다. 렌더링이 비어 있던 텍스처 12개를 복구했다. 캡처 6장과 S3b를 열어 확인했고 P2C… (https://app.notion.com/4263efbf1f7a81bf8e1bfeac330c6452)
- [Claude] [11/29] 공정한 로봇 문지기 — 게임 상호작용 S2~S5 완료(전체 플레이 확인) — 코덱스가 사용량 한도로 멈춘 뒤 S2를 이어받고 S3 판정 줄, S3b 2×2 표, S4 카드 보충·게이지, S5 결과를 언리얼 MCP로 구현. 처음부터 끝까지 플레이해 S3 오판 3명 → S5 오… (https://app.notion.com/4263efbf1f7a81209e4ed151084b24d7)
- [Claude] [11/29] 공정한 로봇 문지기 — 화면 다듬기 완료, 힌트·중학 모드 코덱스 위임 — 제목 임시 표기를 문자열 표 문구로 교체, 판정 글자 뒤 흰 판, S3 경고 위치·버튼 이모지 깨짐 수정, S4 안내 문구 버그 수정. 전체 플레이 재확인(S3 오판 3 → S5 오판 0) (https://app.notion.com/4263efbf1f7a81e3a614f22d566b0bd6)
- [Claude] [12/1] GitHub 저장소 19개 설치 검증 및 선별 설치 — 1. 저장소 19개 주소·Star·커밋·라이선스·보안 이슈를 확인하고 별점 재조정, ★3 이상 승인분 중 조건 충족 항목만 설치 2. security-audit·ponytail-review·pony… (+4) (https://app.notion.com/4293efbf1f7a81339690d3dc6edd078d)
- [Claude] [12/3] [코덱스] 문구 특공대 v1 코드 구현·배포 — 배경: 네온블라스터를 연필 vs 지우개 체험 게임으로 바꿈. 완료 기준: 설계도 7절 체크 전부 통과, neon-blaster 저장소 munggu/index.html 푸시. 자료: 설계도 행, gi… (+3) (https://app.notion.com/42b3efbf1f7a81cd80c0c8686fe80b07)
- [챗지피티] [12/3] [덱스] 문구 특공대 v1 구현·그림 14장 배포 — 최신 게임의 필살기·보스전·럭키 상자를 보존하고 체험 제한과 로컬 순위를 보완. 그림 14장, 세 화면 검증, GitHub Pages 게시 및 공개 파일 일치 확인 (+3) (https://app.notion.com/42b3efbf1f7a8178b195c981dde61b9e)
- [Claude] [12/4] [코덱스] 마주온 AI 실증 피드백 월간 집계 스크립트 — 배경: 실증 기록 구글폼 응답을 매월 자료개발부·미래인재과에 요약 전달해야 함. 완료 기준: 응답 CSV를 넣으면 심각도별·과제별·학교급별 집계와 월간 보고 마크다운 초안을 만드는 파이썬 파일 1개… (+3) (https://app.notion.com/42c3efbf1f7a814c97e5f794b14eddd6)
- [Codex] [12/4] [코덱스] 마주온 AI 실증 피드백 월간 집계 스크립트 작업결과 — — 피클의 폼 문항명을 스크립트와 가짜 응답 8건에 반영했습니다. 결과 — 사용 날짜 기준으로 집계하며 새 양식과 이전 CSV의 보고서가 일치함을 확인했습니다. 원 요청에서 갱신한 파일을 받을 수… (https://app.notion.com/42c3efbf1f7a81048883ff0baf776609)

## 2. 2027 교육전문직 준비

- [Codex] [11/28] 주간 검토 진행 상황 초안 작성 — 이번 주(11.21.~11.27.) 노션 작업 로그와 로컬 산출물을 대조해 진행 상황 초안을 작성함. 2027 충남교육 정책자료 구조화·시각화, 논술 약점 연습 체계화, 배움자리 보고서 가독성 개선… (https://app.notion.com/4253efbf1f7a81bc8915f7c959b34b70)
- [피클] [11/28] [피클] 2026-11-28 토요일 위클리 모닝 브리핑 및 전체 소스 스캔 작성 — 11/28 토요일 위클리 모닝 브리핑(주말 일정 없음, 12/1 온양중앙초 신규 일정·시트 불일치, Google→Alt 보안 알림 확인 요청, 교육부·충남교육청 정책 3건·39기 공고 미게시, SI… (https://app.notion.com/4253efbf1f7a817eb372e9a96459a510)
- [Codex] [11/28] 2027 교육전문직 스터디 자료 7건 정리 — 2027 스터디 자료 7건을 분류했습니다. 원본과 해시가 같은 기출 2건은 기존 분류본을 확인했고, 나머지 5건은 각 폴더에 복사해 해시를 대조했습니다 (https://app.notion.com/4263efbf1f7a8175b2c5e4c02d24475e)
- [Claude] [11/28] [부이] 충남교육 5대 정책방향 명칭 재확인 — 충남교육청 「5대 정책방향」 중 'V2 상생·시민교육', 'V3 AI·미래교육' 표기가 2026-11 현재 공식 자료에서도 같은지 확인. 근거 자료 URL, 게시일, 일치 여부만 적기. 확인 못 하… (https://app.notion.com/4263efbf1f7a81aca1d8ef4c682c3a57)
- [피클] [11/30] [피클] 2026-11-30 월요일 데일리 모닝 브리핑 및 전체 소스 스캔 작성 — 11/30 월요일 데일리 모닝 브리핑을 06:45에 전달하고 최근 48시간 전체 소스 스캔을 완료함(downloads/morning-scan-20261130.md). 오늘 10시 보성초 체험교육·1… (https://app.notion.com/4273efbf1f7a81f69dd8fe3b72eea9e1)
- [Codex] [11/30] 사회정서교육 첨삭 자료 5건 파싱 및 전달 — PDF 4건·HWP 1건의 본문과 표를 Markdown으로 변환하고 원문 8쪽과 대조함. 원본 옆에 _codex.md 5개 저장함. E:\전문직 준비\05_스터디\2027\01_논술 실무 토의 토론… (https://app.notion.com/4283efbf1f7a81b582e4f6caeb139c74)
- [Claude] [11/30] 학생 마음건강 지원 정책논술 채점·첨삭·약점 훈련 보고서 — 실전문제 1회 논술 답안을 채점(참고 61점)하고 모범답안 비교, 문단별 첨삭, 시간 배분 진단, 약점 훈련 5종(해설·채점표 포함)과 1주 계획을 작성함 (https://app.notion.com/4283efbf1f7a81c9974cdde90007a379)
- [피클] [12/1] [피클] 2026-12-01 화요일 데일리 모닝 브리핑 및 전체 소스 스캔 작성 — 2026-12-01 데일리 모닝 브리핑 06:46 전달(기준 06:45) 및 전체 소스 스캔(downloads/morning-scan-20261201.md) 완료 (https://app.notion.com/4283efbf1f7a81aaa452ce274cd314de)
- [피클] [12/2] [피클] 2026-12-02 수요일 데일리 모닝 브리핑 및 전체 소스 스캔 작성 — 06:45 수요일 데일리 모닝 브리핑 전달 및 전체 소스 스캔(downloads/morning-scan-20261202.md) 완료. 코엑스 출장·저녁 일정 겹침, Claude Dispatch 12… (https://app.notion.com/4293efbf1f7a81d0a5acedd1c37099ef)
- [피클] [12/3] [피클] 2026-12-03 목요일 데일리 모닝 브리핑 및 전체 소스 스캔 작성 — 06:45 목요일 데일리 모닝 브리핑 전달 및 전체 소스 스캔(downloads/morning-scan-20261203.md) 완료. 대정초 일정·이동·비 예보, 12/7 일정 겹침·시트 불일치,… (https://app.notion.com/42a3efbf1f7a8161ba2dec14412d29fb)
- [Claude] [12/3] 학생 자살 사안 기관과 대응 체계 정리 문서 작성 — 3단 위기관리체계, 기한, 기관별 할 일, 네 센터 비교를 문서로 정리 (https://app.notion.com/42b3efbf1f7a81f2b090e5a0c8e3a337)
- [Claude] [12/3] 학생 자살 사망 사안 대응 실무 답안 채점 보고서 — 실무 답안 3쪽을 문제·추진계획·안내서와 대조해 채점하고 표 사용과 고칠 점을 분석함 / (https://app.notion.com/42b3efbf1f7a819b97c8f4ac66a8e672)
- [Claude] [12/3] 학생 자살 사망 사안 대응 실무 모범답안 — 채점 보고서에서 짚은 빈틈을 반영해 실무 모범답안을 작성함 / (https://app.notion.com/42b3efbf1f7a8186879fc937be96f1ad)
- [피클] [12/4] [피클] 2026-12-04 금요일 데일리 모닝 브리핑 및 전체 소스 스캔 작성 — 06:45 금요일 데일리 모닝 브리핑 전달 및 전체 소스 스캔(downloads/morning-scan-20261204.md) 완료 (https://app.notion.com/42b3efbf1f7a81cbaaf0cecf80c148f9)

## 3. SW교육체험센터 업무

- [Claude] [11/28] 한글 무료 글꼴 라이선스 확인 — 프리텐다드, 나눔스퀘어라운드 두 글꼴을 교육용 게임 앱에 내장해 무료 배포해도 되는지 공식 배포 페이지에서 확인. 글꼴별 라이선스 이름, 공식 링크, 허용 여부 한 줄. 파일 다운로드는 하지 말 것… (https://app.notion.com/4263efbf1f7a81b190afd7ec2f7b48eb)
- [Claude] [11/28] CC0 무료 효과음 후보 목록 — 어린이 교육 게임용 효과음 5종(입장 성공, 거절, 경고, 폭죽, 버튼 탭)을 CC0 또는 상업·교육 무료 이용 가능 출처에서 종류별 1~2개씩 찾아 링크와 라이선스만 적기. 다운로드하지 말 것 (https://app.notion.com/4263efbf1f7a812983a9ea036cae521b)
- [Claude] [11/29] 공정한 로봇 문지기 — 웹 버전 완성(언리얼 대체) — 체험·보급용을 언리얼 대신 웹(HTML·JS)으로 결정하고 직접 제작. 화면 S0~S5, 학습 로직, 힌트 시간표, 중학 모드까지 구현, 언리얼은 개발 기록용으로 동결 (+1) (https://app.notion.com/4273efbf1f7a81ff912ddeb64a98d1f7)
- [Claude] [12/3] [뮤즈] 문구 특공대 화면 문구·보스 대사·부스 안내판·진행 멘트 — 배경: 초1~중3이 5분 안에 이해하는 쉬운 말 필요. 완료 기준: 게임 화면 문구표, 보스 대사, A4 부스 안내판 1장, 강사 진행 멘트 30초 분량. 결과는 이 요청 본문에 붙여 코덱스가 가져… (https://app.notion.com/42b3efbf1f7a8102a526d56d7c141e57)
- [Claude] [12/3] [부이] 문구 특공대 글꼴·효과음 사용 조건과 상표 겹침 확인 — 배경: 공공기관 체험 부스에서 쓰는 무료 게임. 완료 기준: 쓸 수 있는 한글 글꼴 2개·배경음악 1곡 후보와 각 사용 조건(출처 링크), '문구 특공대' 이름 상표 겹침 여부 (https://app.notion.com/42b3efbf1f7a815abbe7ce407501c407)
- [Claude] [12/3] [피클] 문구 특공대 체험 운영 꾸러미 — 운영 체크리스트·대기 순번표·만족도 설문 — 배경: 센터 체험 부스에서 학생이 5분씩 돌아가며 함. 완료 기준: 운영 체크리스트, 대기 순번표 양식, 학생 만족도 설문 5문항(QR용), 하루 결과 기록표. 결과는 이 요청 본문 끝에 붙임 (https://app.notion.com/42b3efbf1f7a8163b8a5dcba52850e1c)
- [Claude] [12/3] [챗지피티] 문구 특공대 그림 14장 만들기 — 배경: 문구 특공대 캐릭터·배경 그림이 필요함. 완료 기준: 설계도 6절 파일 이름대로 투명 PNG 14장 → munggu/art/ 에 넣기. 아래 공통 스타일 + 개별 프롬프트를 챗지피티에 차례로… (https://app.notion.com/42b3efbf1f7a811fa8d4edc14537c723)
- [피클] [12/3] [피클] 문구 특공대 체험 운영 꾸러미 제작 — 문구 특공대 체험 부스용 운영 꾸러미 4종(운영 체크리스트·대기 순번표·만족도 설문 5문항·하루 결과 기록표)을 인쇄용 표로 작성, 요청 행 본문에 붙이고 완료 처리. 로컬 downloads/문구특… (https://app.notion.com/42b3efbf1f7a81c8915cd1925c18fd11)
- [Claude] [12/3] 문구 특공대 v1 배포 + 네온 블라스터 체험용 업그레이드 — 네온 블라스터에 4분30초 제한·오늘의 순위·30초 무입력 복귀 추가, 같은 엔진으로 문구 특공대(munggu/) 제작(하트5+부활, 스테이지 3, 규칙 카드). neon-blaster 커밋 a34… (+1) (https://app.notion.com/42b3efbf1f7a8177a0d3e3900c0b7fc2)
- [Codex] [12/3] 2026학년도 교사 자기실적평가서 작성 — 2025년 작성본과 2026년 센터 체험교육·직무연수 자료를 참고해 자기실적평가서를 작성하고 1쪽 배치를 확인함. 내 드라이브의 2026 / 업무 / 학년말 자기실적평가 폴더에 HWPX 저장. 보직… (https://app.notion.com/42b3efbf1f7a81efbedafae78b081d03)
- [Codex] [12/3] 2026학년도 교사 다면평가 정량평가 기준안 작성 — 전년도 작성본과 올해 기준·증빙으로 정량평가 검토본을 작성하고 한글에서 1쪽 배치를 확인함. 내 드라이브의 2026 / 업무 / 학년말 자기실적평가 폴더에 HWPX 저장. 인정 시수·상담·공개수업·… (https://app.notion.com/42b3efbf1f7a81d4853ef1ee3162615a)
- [피클] [12/4] [피클] AI 디지털 교육정책 지원단 설문지 마크다운 변환 — AI 디지털 교육정책 지원단 희망 분과·발대식 참석 여부 조사 Google Forms 설문지를 마크다운으로 변환해 downloads/설문조사.md 저장(총 10문항) (https://app.notion.com/42c3efbf1f7a8175be3ac6a8a9d0d31c)
- [Claude] [12/4] [클로드 코드] 「시스템지원부 운영 계획(안)」 HWPX 2쪽 — 배경: 발대식 분과 협의와 미래인재과 공유용 운영 계획(안)이 필요함. 완료 기준: 설계도·부이·피클·뮤즈 결과를 반영한 충남교육청 서식 HWPX 2쪽, 렌더 확인. 기한 12/17. 선행: 부이·… (https://app.notion.com/42c3efbf1f7a8177982ecd68a4bef7c6)
- [Claude] [12/4] [부이] 마주온 AI 에이전트·마주온웍스·소버린 AI 공식 정보 확인 — 배경: 시스템지원부가 마주온 AI 에이전트를 실증하고 마주온웍스로 소통 체계를 운영함. 완료 기준: 공식 출처로 확인한 기능·대상·개인정보 지침 표, 타 시도 유사 실증 사례 3건, [확인 필요]… (https://app.notion.com/42c3efbf1f7a81b78eeedaf82614f595)
- [Claude] [12/4] [피클] 시스템지원부 실증 운영 꾸러미 — 기록 폼·공통과제·사례 양식·역할표·분과 협의 진행안 — 배경: 분과원(교원)이 매월 같은 과제로 마주온 AI 에이전트를 써 보고 기록함. 완료 기준: 실증 기록 구글폼 문항(10문항 이내), 1차 공통과제 시나리오 3개, 사례 수집 1쪽 양식, 역할 배… (https://app.notion.com/42c3efbf1f7a81bda660c048b0ffc24a)
- [Claude] [12/4] [뮤즈] 시스템지원부 분과 소개 멘트·소통방 공지·환류 회신 문구 — 배경: 발대식에서 부문장이 분과를 소개하고, 이후 마주온웍스 소통방을 운영함. 완료 기준: 1분 분과 소개 멘트, 소통방 환영 공지·이용 규칙 7줄, 월간 공통과제 안내 공지 틀, 피드백 반영 결과… (https://app.notion.com/42c3efbf1f7a81d6860fdbe6a46180f3)
- [뮤즈] [12/4] [Muse] 시스템지원부 분과 소개 멘트·소통방 공지·환류 회신 문구 — 발대식 분과 소개 멘트 1분(약 300자), 소통방 환영 공지·이용 규칙 7줄, 월간 공통과제 안내 공지 틀, 피드백 반영 결과 회신 틀을 설계도 기준으로 작성 (https://app.notion.com/42c3efbf1f7a8140af2cec03ed8f7388)
- [부이] [12/4] [vooy] 부이 요청 4건 처리 결과 (2026-12-04) — vooy 요청 4건(부이 명령문 2건, 부이 확인 요청 2건) 상태를 진행→완료로 바꾸고 웹 검색으로 확인했다 (+2) (https://app.notion.com/42c3efbf1f7a81669d0ad82649c4b2ed)
- [피클] [12/4] [피클] 시스템지원부 실증 운영 꾸러미 제작 — 시스템지원부 발대식(2027-01-15)용 실증 운영 꾸러미 5종(기록 폼 10문항·공통과제 시나리오 3개·사례 1쪽 양식·역할 배정표·60분 진행안) 작성 (https://app.notion.com/42c3efbf1f7a819aa1ccf6ea8105b5a2)
- [Claude] [12/4] [클로드 코드] 시스템지원부 운영 계획(안) HWPX 2쪽 작성 — 설계도와 부이·피클·뮤즈의 결과를 반영해 「시스템지원부 운영 계획(안)」 8개 항목과 표 2개(연간 일정·역할 분담)를 작성했다 (https://app.notion.com/42c3efbf1f7a81b59d8ac72d86bac8e9)

## 4. AI 활용 방식

- [Claude] [11/28] 공정한 로봇 문지기 — 화면 설계·제작 순서 작성 및 코덱스 위임 — AI 윤리·편향 체험 게임(5분 클리어, 초·중 공용, 스마트패드+PC) 화면 설계와 제작 순서(P0~P7) 작성, 코덱스에 이미지 에셋·데이터 테이블 작업 위임, 모바일 에이전트 명령서 3건 등록 (+3) (https://app.notion.com/4263efbf1f7a81629d95efd0e2f3b59d)
- [Codex] [11/29] 공정한 로봇 문지기 P4 이어서 구현 요청 — 계정 5시간 한도 잔여 4%에서 P4를 클로드 코드에 인계한다. WBP_GuestCard와 BP_GateGameMode의 S2·힌트 함수까지 컴파일·저장했다. 공정한로봇문지기/codex_ue/P4_… (+1) (https://app.notion.com/4263efbf1f7a815e8f7fd95f6efae443)
- [Claude] [11/29] AI 주간 리포트 2026-W48 작성 — 노션 AI 작업 로그 미반영 81건(피클 21·코덱스 31·클로드 코드 26·Muse 3)을 정리해 주간 리포트를 작성하고 해당 행에 옵시디언 반영을 체크함 (https://app.notion.com/4273efbf1f7a81c6b5caf51acca6abf3)
- [Claude] [12/3] [설계도] 문구 특공대 v1 — 네온블라스터 기반 5분 체험 게임 — 네온블라스터(HTML 1개)를 연필 vs 지우개 테마 '문구 특공대'로 바꾸는 설계도. 센터 체험용 1판 5분, 로그인·저장 없음. 작업은 코덱스(코딩)·챗지피티(그림)·부이(확인)·뮤즈(문구)·피… (+3) (https://app.notion.com/42b3efbf1f7a81a38e1bdb8e116493d2)
- [Claude] [12/4] ㅡ[설계도] AI 디지털 교육정책 지원단 시스템지원부 — 부문장 준비 계획 (발대식 1/15 전까지) — 지원단 설문(피클 변환본) 기준 시스템지원부(마주온 AI 에이전트 실증·마주온웍스 소통 체계·학교 AI 환경 사례집) 부문장 준비 설계. 발대식(2027-01-15) 전에 운영계획(안)·실증 기록… (+3) (https://app.notion.com/42c3efbf1f7a81c4b71ff48256d877f0)

## 이번 주 Claude 대화 요약

- [Claude] [12/03] 문구 특공대 설계도 — 네온블라스터 기반 5분 체험 게임 설계와 도구별 작업 분담(코딩·그림·확인·문구·운영)을 노션 요청 행으로 나눔
- [Claude] [12/04] 시스템지원부 부문장 준비 계획 설계도 — 발대식 전 준비 항목과 도구별 분담을 노션 요청 행으로 나눔
- 위 2건은 노션에 클로드 명의로 남은 행 기준이며, claude.ai 대화 메모인지는 [확인 필요]

## 선생님이 직접 남긴 고민·목표

- 이번 주 기록 없음

## 수집 현황

- 확인한 페이지 수: 58개 (AI 작업 로그 DB 11/28~12/04 58행; 최근 페이지 목록 89개도 확인, 그 밖의 신규 페이지 없음)
- 영역 분류가 애매한 항목: 3개 묶음 (공정한 로봇 문지기 1·3번, 문구 특공대 구현 1·3번, 부이 처리 결과 4건 2·3번)
- 제외한 생활 비서 항목: 0건 (내용은 적지 않음)

```notion-tsv
날짜	도구	유형	원본
2026-11-28	Codex	작업	https://app.notion.com/4253efbf1f7a81bc8915f7c959b34b70
2026-11-28	피클	작업	https://app.notion.com/4253efbf1f7a817eb372e9a96459a510
2026-11-28	Codex	작업	https://app.notion.com/4263efbf1f7a8175b2c5e4c02d24475e
2026-11-28	Claude	작업	https://app.notion.com/4263efbf1f7a81629d95efd0e2f3b59d
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a81b190afd7ec2f7b48eb
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a812983a9ea036cae521b
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a81aca1d8ef4c682c3a57
2026-11-28	Codex	작업	https://app.notion.com/4263efbf1f7a81c7af26da35980e34c1
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a8139a170f1d436549570
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a81b7a54edcdf27212a69
2026-11-28	Codex	작업	https://app.notion.com/4263efbf1f7a81f89d18f024f2a7e4ca
2026-11-28	Claude	작업	https://app.notion.com/4263efbf1f7a8190accbc6862ed63cdb
2026-11-28	Codex	작업	https://app.notion.com/4263efbf1f7a8163bc39d044cf711f69
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a817b9bd6f14e69dcfc78
2026-11-28	Claude	요청	https://app.notion.com/4263efbf1f7a81c8aa3bda145e2588fe
2026-11-28	Codex	작업	https://app.notion.com/4263efbf1f7a817b841cd1c97d76342d
2026-11-29	Claude	작업	https://app.notion.com/4263efbf1f7a81a79576ce7295d157d1
2026-11-29	Codex	작업	https://app.notion.com/4263efbf1f7a816c86baf5dad16d51ab
2026-11-29	Codex	작업	https://app.notion.com/4263efbf1f7a81bf8e1bfeac330c6452
2026-11-29	Codex	요청	https://app.notion.com/4263efbf1f7a815e8f7fd95f6efae443
2026-11-29	Claude	작업	https://app.notion.com/4263efbf1f7a81209e4ed151084b24d7
2026-11-29	Claude	작업	https://app.notion.com/4263efbf1f7a81e3a614f22d566b0bd6
2026-11-29	Claude	작업	https://app.notion.com/4273efbf1f7a81ff912ddeb64a98d1f7
2026-11-29	Claude	작업	https://app.notion.com/4273efbf1f7a81c6b5caf51acca6abf3
2026-11-30	피클	작업	https://app.notion.com/4273efbf1f7a81f69dd8fe3b72eea9e1
2026-11-30	Codex	작업	https://app.notion.com/4283efbf1f7a81b582e4f6caeb139c74
2026-11-30	Claude	작업	https://app.notion.com/4283efbf1f7a81c9974cdde90007a379
2026-12-01	피클	작업	https://app.notion.com/4283efbf1f7a81aaa452ce274cd314de
2026-12-01	Claude	작업	https://app.notion.com/4293efbf1f7a81339690d3dc6edd078d
2026-12-02	피클	작업	https://app.notion.com/4293efbf1f7a81d0a5acedd1c37099ef
2026-12-03	피클	작업	https://app.notion.com/42a3efbf1f7a8161ba2dec14412d29fb
2026-12-03	Claude	작업	https://app.notion.com/42b3efbf1f7a81a38e1bdb8e116493d2
2026-12-03	Claude	요청	https://app.notion.com/42b3efbf1f7a8102a526d56d7c141e57
2026-12-03	Claude	요청	https://app.notion.com/42b3efbf1f7a815abbe7ce407501c407
2026-12-03	Claude	요청	https://app.notion.com/42b3efbf1f7a8163b8a5dcba52850e1c
2026-12-03	Claude	요청	https://app.notion.com/42b3efbf1f7a81cd80c0c8686fe80b07
2026-12-03	Claude	요청	https://app.notion.com/42b3efbf1f7a811fa8d4edc14537c723
2026-12-03	피클	작업	https://app.notion.com/42b3efbf1f7a81c8915cd1925c18fd11
2026-12-03	Claude	작업	https://app.notion.com/42b3efbf1f7a8177a0d3e3900c0b7fc2
2026-12-03	미상	작업	https://app.notion.com/42b3efbf1f7a8178b195c981dde61b9e
2026-12-03	Claude	작업	https://app.notion.com/42b3efbf1f7a81f2b090e5a0c8e3a337
2026-12-03	Codex	작업	https://app.notion.com/42b3efbf1f7a81efbedafae78b081d03
2026-12-03	Codex	작업	https://app.notion.com/42b3efbf1f7a81d4853ef1ee3162615a
2026-12-03	Claude	작업	https://app.notion.com/42b3efbf1f7a819b97c8f4ac66a8e672
2026-12-03	Claude	작업	https://app.notion.com/42b3efbf1f7a8186879fc937be96f1ad
2026-12-04	피클	작업	https://app.notion.com/42b3efbf1f7a81cbaaf0cecf80c148f9
2026-12-04	피클	작업	https://app.notion.com/42c3efbf1f7a8175be3ac6a8a9d0d31c
2026-12-04	Claude	작업	https://app.notion.com/42c3efbf1f7a81c4b71ff48256d877f0
2026-12-04	Claude	요청	https://app.notion.com/42c3efbf1f7a814c97e5f794b14eddd6
2026-12-04	Claude	요청	https://app.notion.com/42c3efbf1f7a8177982ecd68a4bef7c6
2026-12-04	Claude	요청	https://app.notion.com/42c3efbf1f7a81b78eeedaf82614f595
2026-12-04	Claude	요청	https://app.notion.com/42c3efbf1f7a81bda660c048b0ffc24a
2026-12-04	Claude	요청	https://app.notion.com/42c3efbf1f7a81d6860fdbe6a46180f3
2026-12-04	뮤즈	작업	https://app.notion.com/42c3efbf1f7a8140af2cec03ed8f7388
2026-12-04	부이	작업	https://app.notion.com/42c3efbf1f7a81669d0ad82649c4b2ed
2026-12-04	피클	작업	https://app.notion.com/42c3efbf1f7a819aa1ccf6ea8105b5a2
2026-12-04	Codex	작업	https://app.notion.com/42c3efbf1f7a81048883ff0baf776609
2026-12-04	Claude	작업	https://app.notion.com/42c3efbf1f7a81b59d8ac72d86bac8e9
```
