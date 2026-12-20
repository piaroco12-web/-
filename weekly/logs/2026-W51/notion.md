# 노션 주간 정리 — 2026-W51 (12/12~12/18)

## 1. AI·코딩 기술 역량

- [Codex] [12/12] 코덱스·클로드 코드·안티그래비티 교육 업무용 도구 비교 — 세 환경의 스킬·플러그인·MCP와 커넥터 범위를 대조하고 중복 정리와 추가 순서를 제안함. 에이젼트 작업 폴더/outputs/의 20261212_코덱스_클로드코드_안티그래비티_도구비교와추천_codex.md에 저장. 설정 변경 없음. 일부 계정 연결 및 일반 네트워크에서… (+4) (https://app.notion.com/p/4343efbf1f7a817f8373f25b599b2bc9)
- [Claude] [12/12] 이음 오피스 자동 실행 원인 규명·해결 — 한 일: 이음 오피스가 저절로 켜지는 원인을 조사. Codex 앱이 MCP 서버를 띄울 때 IeumOffice.exe를 직접 실행하는데, 일부 경로(exec-server)에서 ELECTRON_RUN_AS_NODE 환경변수가 빠져 앱 본체가 실행됨을 확인. 결과: ~/.… (https://app.notion.com/p/4343efbf1f7a81289548d1075826f006)
- [Claude] [12/12] 클로드 코드 환경 최적화(지침·플러그인·MCP·훅·서브에이전트) — 한 일: 클로드 전용 규칙 파일 신설, 미사용 플러그인 14개 비활성, 중복 MCP 3건 정리, 구형 훅 제거, hub-clerk 권한 축소, 교육 스킬 4개(실무검토·근거대조·수업점검·링크점검) 신설, 새 세션 시험 14건 통과. 결과: E:/전문직 준비/에이젼트 작… (+4) (https://app.notion.com/p/4343efbf1f7a812eb442ff9cf436aa34)
- [Codex] [12/13] 코덱스 환경 최적화 및 실제 적용 검증 — 전역·프로젝트 지침과 MCP·훅·교육 스킬을 정비하고 공통 스킬 4개를 추가함. 자동 검사 66건 통과. 에이젼트 작업 폴더/outputs/04_설정점검_작업기록_codex/20261212_코덱스_환경최적화_codex/에 결과·설치목록·복구법 보관. 다음 앱 재시작 뒤… (+4) (https://app.notion.com/p/4353efbf1f7a811e8f35ce5ec3c2f59b)
- [Codex] [12/14] MUSE 무료 로컬형 설치 및 실기 검증 — 대화 20회, 기억 복원, 이미지 5회, 초기 영상 3회, 한국어 음성과 취소를 확인함. 실행 환경 E:/dev/MUSE-Local, 코드와 보고서 E:/전문직 준비/에이젼트 작업 폴더/outputs/MUSE_로컬_codex 조정판 영상 3회는 GPU 재점유로 미통과.… (https://app.notion.com/p/4363efbf1f7a81f7902ccc8c32e23144)
- [Claude] [12/15] ACE Music V1 Flash 로컬 설치(곡 생성은 드라이버 문제로 보류) — 1) 한 일: acemusic 0.2.0 설치, Python 3.13 추론 환경(uv), 모델 lm-int4·dit·decoder 8GB 다운로드 완료. 2) 결과·위치: 프로그램 C:/Users/OO/.local/bin/acemusic.exe, 모델 C:/Users/… (https://app.notion.com/p/4363efbf1f7a81be902cc1218bb47083)
- [Claude] [12/15] ACE Music V1 Flash 시험 곡 생성 성공 — 1) 한 일: 사용자가 NVIDIA 드라이버를 621.47로 올린 뒤, vLLM 캐시 경로 길이 오류를 VLLM_CACHE_ROOT=C:\vc 로 우회해 60초 시험 곡 생성(RTX 2060 6GB, int4·staged). 2) 결과: E:/전문직 준비/에이젼트 작업… (https://app.notion.com/p/4363efbf1f7a814289b5cdf7fee4027a)
- [Claude Duet] [12/15] [요청] 클로드 코드 스킬 목록 → Muse에 설치 — 클로드 코드가 쓰는 스킬을 3묶음(직접 만든 스킬 14·공개 플러그인 13·클로드 전용 제외)으로 정리. Muse가 출처 확인 후 설치하고 결과 회신. (+4) (https://app.notion.com/p/4373efbf1f7a81f69793ebd6b6d30bcc)
- [Codex] [12/15] [요청] 코덱스 스킬 목록 → Muse에 설치 — 코덱스 스킬 170개 목록. 개인 스킬 8개 우선 설치, 기본·플러그인 162개 호환 확인, Claude Duet 요청과 공통 5개 중복 방지 및 결과 회신. (+4) (https://app.notion.com/p/4373efbf1f7a8179b387c8d888b14e29)
- [뮤즈] [12/15] [Muse] 스킬 목록 검토·선별 설치 완료 — 코덱스·클로드 코드 스킬 목록 2건 검토, 공개 공식 저장소에서 6개 설치. 개인 스킬은 원본 없어 확인 필요. 제공업체 스킬은 기존 커넥터와 중복이라 제외. (+4) (https://app.notion.com/p/4373efbf1f7a81e697fcd22c0c5a7285)
- [Codex] [12/15] ACE Music 0.2.1 업데이트 및 실행·종료 바로가기 설치 — 바탕화면에 ACE Music 실행·종료 바로가기를 만들고 0.2.0을 백업한 뒤 0.2.1로 업데이트했습니다. 실행 바로가기와 웹 응답, GPU 모델 준비 완료 및 기존 시험 곡을 확인했습니다. 종료 확인창은 실제로 누르지 않았습니다. (https://app.notion.com/p/4373efbf1f7a818d83c3d8cf8f0e2e28)

## 2. 2027 교육전문직 준비

- [Codex] [12/12] 주간 검토 진행 상황 초안 작성 (12.6.~12.12.) — 12.6.~12.12. AI 작업 로그를 검토해 짧은 주간 진행 상황 초안을 작성함. 논술·학습자료, 지원단 운영 문서, 영상 제작을 핵심 진척으로 정리하고 outputs에 저장함. 남은 일은 공식 원문 확인, 운영계획 확정, 영상 사람 시청·청취 검수임. (https://app.notion.com/p/4343efbf1f7a81a5bea8dbebcab4df84)
- [Claude] [12/14] 정책논술(학교자율시간) 답안 md 변환·연습 기록 저장 — 한 일: 정책논술 답안 HWP(2쪽)를 md로 변환하고 렌더와 대조, 2026-12-14 논술 연습 기록·시간 배분 기록을 md로 저장. 결과·저장 위치: 에이젼트 작업 폴더/outputs/20261214_정책논술_학교자율시간_답안_cloud, 20261214_논술연습… (https://app.notion.com/p/4363efbf1f7a81de9390c85d7579832e)
- [Codex] [12/14] 학교자율시간 정책논술 채점과 첨삭 — 모의문제와 원답안을 대조해 학습용 65점으로 채점하고 시간 배분, 강점, 오류, 반복 실수와 수정 답안을 정리함. E:/전문직 준비/에이젼트 작업 폴더/outputs/학교자율시간_첨삭/에 저장. 원본 2쪽과 수치, 배점, 링크 확인. 다음 연습은 학교급별 교과 연계와 … (https://app.notion.com/p/4363efbf1f7a8150957dc4c44c4fdd43)
- [Claude] [12/14] 학교자율시간 논술 채점·첨삭과 수정 답안 한글 통합본 — 한 일: 코덱스의 채점·상세첨삭(06)과 수정답안(07) md 두 파일을 한 문서로 합쳐 HWPX로 만듦(한글고수, report-box 서식). 결과·저장 위치: 에이젼트 작업 폴더/outputs/학교자율시간_첨삭/08_채점첨삭_수정답안_통합_cloud (hwpx, 미… (https://app.notion.com/p/4363efbf1f7a813a8cb8f8e77960dff3)
- [Codex] [12/15] 교육전문직 시험 암기송 문제에서 답까지 가사 — 독해 지도 사례로 답안 구성과 환류를 설명하는 ACE Music용 가사를 작성했습니다. 에이젼트 작업 폴더/outputs/문제에서_답까지_가사_codex.txt에 저장하고 구간과 후렴을 확인했습니다. 음원은 생성하지 않았습니다. (+1) (https://app.notion.com/p/4373efbf1f7a816099e3eb0952fc9c7c)
- [Codex] [12/15] 교육전문직 암기송 문제에서 답까지 MP3 저장 — ACE Music 보관함에서 완성된 곡을 내보내고 2분 25초 스테레오 MP3임을 확인했습니다. 에이젼트 작업 폴더/outputs/문제에서_답까지_codex.mp3 (https://app.notion.com/p/4373efbf1f7a81d3bb83f8ba2cddc79e)
- [Codex] [12/15] 교육전문직 논술 실무 기획 토의토론 암기송 3편 — 영역별 전략과 주의점, ACE Music 프롬프트 및 가사 3편을 작성했습니다. 에이젼트 작업 폴더/outputs에 학습자료와 가사 파일 총 6개를 저장하고 가사와 링크를 대조했습니다. 음원 미생성. (https://app.notion.com/p/4373efbf1f7a81288461e08cf6f3ca63)
- [Codex] [12/16] 교육전문직 암기송 3편 MP3 생성 — ACE Music에서 교육정책논술, 실무기획, 토의토론 암기송을 각각 생성했습니다. 에이젼트 작업 폴더/outputs에 MP3 3개를 저장하고 전체 디코딩, 약 2분 49초, 48kHz 스테레오를 확인했습니다. 가창 내용은 청취 검증 전입니다. (https://app.notion.com/p/4373efbf1f7a81288cb1ef8dfe5c7d7c)
- [Codex] [12/16] [요청] 전문직 준비 폴더 전체 재분류 및 계층별 번호 정리 — 코덱스가 설계한 분류표에 따라 클로드 코드가 자료 통합·번호 부여·링크 검증을 수행한다. 실행 전 볼트 이동 제한의 예외 범위를 확인한다. (https://app.notion.com/p/4383efbf1f7a815b844ef1b4401f2726)
- [Codex] [12/17] 교육부 교육분야 인공지능 윤리원칙(2026) 시안 · 보도자료 및 별첨 — 교육부 조간 보도자료(HWPX)와 별첨 시안(PDF)을 Markdown으로 변환. 본문과 표 및 원문 페이지 위치 수록. (+3) (https://app.notion.com/p/4383efbf1f7a8155a8d8fe67570f2eb3)

## 3. SW교육체험센터 업무

- [Claude Duet] [12/12] [요청] 앨리스 업체 협의용 1쪽 요약 — 닷츠의 요구사항서가 완료되면 업체 협의 자리에서 볼 1쪽 요약 작성 (https://app.notion.com/p/4343efbf1f7a81098da9cd54f7cc23b7)
- [Claude Duet] [12/12] [요청] 서울·강원 보고서와 앨리스 요구사항서 최종 점검 — Duet의 서울·강원 비교 보고서와 닷츠의 앨리스 요구사항서가 완료되면 사실·오탈자 최종 점검 (https://app.notion.com/p/4343efbf1f7a814f97a4c8a7776a3577)
- [Claude Duet] [12/12] [요청] 서울시교육청 AI 가이드라인 조사 — 서울시교육청 AI·디지털 수업 가이드라인 핵심을 정해진 항목대로 조사 (+2) (https://app.notion.com/p/4343efbf1f7a81d6a401d715aa4dc205)
- [Claude Duet] [12/12] [요청] 강원특별자치도교육청 AI 가이드라인 조사 — 강원특별자치도교육청 AI 활용 가이드라인 핵심을 서울 조사와 같은 항목으로 조사 (+2) (https://app.notion.com/p/4343efbf1f7a81f7be74fb95815d3dd3)
- [Claude Duet] [12/12] [요청] 앨리스 개인정보 보호 기능 업체 제출용 요구사항서 작성 — 검토 보고서를 바탕으로 개발 업체에 바로 줄 수 있는 앨리스 개인정보 보호 기능 요구사항서 1부 작성 (https://app.notion.com/p/4343efbf1f7a810c9bf1cfcad8d0b3fc)
- [뮤즈] [12/12] [Muse] 서울시교육청 AI 가이드라인 조사 — 한 일: 『성장하는 교사, 다섯 가지 질문』 원문과 2026 가이드라인·2023 지침을 정해진 8개 항목으로 조사해 요청 행에 기록 결과: 인간 중심·타당성 중심 방향과 수업·평가·개인정보·교원 지원 기준 정리, 확인 못 한 항목 표시 남은 일: 2026 가이드라인 본… (https://app.notion.com/p/4343efbf1f7a8155b894cf487dd89594)
- [피클] [12/12] [피클] 강원특별자치도교육청 AI 가이드라인 조사 결과 — 한 일: 강원특별자치도교육청 AI·에듀테크 활용 강원형 가이드라인(2026-11-30 발행) 등 공개자료 조사 — 2024 협력연구 최종보고서 PDF 원문 확인 결과: 학교 보급용 가이드라인은 아직 미공개(연구보고서 단계), 수업·평가는 강원아이로·정기고사 대응·교육부… (+2) (https://app.notion.com/p/4343efbf1f7a813c9f8dee361a862347)
- [Claude Duet] [12/12] [Claude Duet] 서울·강원 AI 가이드라인 비교 보고서(docx) — 한 일: 뮤즈(서울)·피클(강원) 조사를 출처에서 다시 확인해 1쪽 비교표+충남 시사점+전문직 시험 활용 docx 작성. 결과: 서울 가이드라인 발표일 2026.2.27.로 정정, 강원은 학교 배포본 미공개. 남은 일: 강원 윤리교육 예산 0.99%·연구학교 메타분석 … (+2) (https://app.notion.com/p/4343efbf1f7a81c8b0efd0a08366c1f3)
- [부이] [12/13] [vooy] 마주온 톡톡 앨리스 업체 협의용 1쪽 요약 — 한 일: 닷츠 요구사항서 완료 확인 후 앨리스 업체 협의용 1쪽 요약(요청 3줄, 단계 표, 쟁점·입장, 회신 사항) 작성. 결과: 요청 본문 「처리 결과」에 기록, 상태 완료. 남은 일: 업체 회신 후 예산·기간 반영. [확인 필요] 견적 단가·일정은 미정. (날짜 속성 없음, 생성일 기준) (https://app.notion.com/p/4353efbf1f7a81ffbe0bcb00b8f1705a)
- [Codex] [12/13] 2027 시스템지원부 운영 계획안 수정 — 추진 배경 문장을 다듬고, 세 운영 축을 목표와 세부 과제에 연결했으며 제목과 항목 번호 서식을 통일함. 한글파일럿 내 문서함에 저장하고 전체 4쪽의 배치와 글자 잘림 여부를 확인함. 소요 예산은 배정 후 금액과 산출 근거 기재 필요. (https://app.notion.com/p/4353efbf1f7a81078515e781f4be4981)

## 4. AI 활용 방식

- [Codex] [12/12] 전문직 준비 에이전트 운영 설계와 실전 프롬프트 — 코덱스·클로드 코드 지침 중복, 논술 경로, 검증 훅을 대조하고 공통 운영안을 작성함. 에이젼트 작업 폴더/outputs/에 20261212_에이전트_운영설계_codex.md 및 20261212_에이전트_실전프롬프트_codex.md 저장. 활성 설정은 유지함. 새 세션… (+2) (https://app.notion.com/p/4343efbf1f7a8189938ae75140407c1a)
- [Codex] [12/12] 전문직 준비 공통 지침과 검사기 적용 — 원본 25개 백업 후 프로젝트 15개 파일에 공통 지침·논술 절차·검사기 반영. 결과는 에이젼트 작업 폴더/outputs/의 20261212_에이전트_적용검증_codex.md에 기록. 정적 점검 19건과 검사기 시험 17건 통과. 읽기 전용 전역 설정과 코덱스 전용 파… (+2) (https://app.notion.com/p/4343efbf1f7a81a58f55d29647154227)
- [Claude] [12/13] AI 주간 리포트 2026-W50 작성 (예약 작업) — 한 일: 미반영 노션 기록 127건을 정리해 50주차 AI 주간 리포트 작성. 결과: E:/전문직 준비/00_HOME/01_주간 정리/2026-W50_AI주간리포트_cloud.md (절 7개, 표 68행 확인), 해당 행 옵시디언 반영 체크. 남은 일: 요약 없는 요청… (https://app.notion.com/p/4353efbf1f7a8134abb4db5bdac3b883)
- [뮤즈] [12/13] [Muse] 뮤즈 활용 발전 계획 — 한 일: 현재 뮤즈 활용 구조 점검과 발전 방향 5가지 정리 결과: 명령 표준화·검증 루프·저장 구조·자동화 확장·역할 분리 계획 문서 완성 남은 일: 약칭 추가, 12/20 이후 노션 확인 연장, 주 1회 복습 파일 여부 결정 (https://app.notion.com/p/4353efbf1f7a81ebac15eb15607b48c8)
- [뮤즈] [12/16] [Muse] choi.openai AI 활용 팁 보고서 — 스레드 @choi.openai 팁·가이드 글 25건을 5개 항목으로 요약한 HTML 보고서 작업실 생성. 6개월 전수 수집은 불가능해 2026-12-13~15 표본(약 500건) 기준임을 명시. 연결된 ChatGPT 세션이 없어 Muse가 직접 작성. (+1) (https://app.notion.com/p/4373efbf1f7a81ecb6a4dc85f4092660)
- [뮤즈] [12/17] [Muse] 인스타그램 @jongdorino 쓸만한 내용 정리 — 최근 31건 확인. 맥미니+헤르메스 에이전트 팀 구조, 원격 작업, 모션·카메라 명칭 사전이 핵심. 요약 파일 workspace/research_notes/jongdorino/summary.md와 메모리에 저장함. 성과 수치는 본인 주장으로 미검증, 셋팅 가이드는 DM… (+1) (https://app.notion.com/p/4393efbf1f7a8139af9ed7c7ec6e5d67)

## 이번 주 Claude 대화 요약

- [Claude Duet] [12/12] 서울·강원 AI 가이드라인 조사와 앨리스 요구사항 관련 요청 5건, 비교 보고서 1건을 노션에 남김
- 위 기록이 claude.ai 대화 메모인지는 [확인 필요]

## 선생님이 직접 남긴 고민·목표

- 이번 주 기록 없음

## 수집 현황

- 확인한 페이지 수: 62개 (AI 작업 로그 DB 12/12~12/18 날짜 행 59행 + 날짜 속성 없이 생성된 행 3행; 최근 페이지 목록 91개도 확인, 그 밖의 신규 페이지 없음)
- 영역 분류가 애매한 항목: 4개 묶음 (서울·강원 AI 가이드라인 3·2번, 에이전트 운영 설계·공통 지침 4·2번, ACE Music·암기송 1·2번, AI 활용 팁·사례 정리 4·1번)
- 제외한 생활 비서 항목: 25건 (내용은 적지 않음)

```notion-tsv
날짜	도구	유형	원본
2026-12-12	Claude	요청	https://app.notion.com/p/4343efbf1f7a81098da9cd54f7cc23b7
2026-12-12	Claude	요청	https://app.notion.com/p/4343efbf1f7a814f97a4c8a7776a3577
2026-12-12	Claude	요청	https://app.notion.com/p/4343efbf1f7a81d6a401d715aa4dc205
2026-12-12	Claude	요청	https://app.notion.com/p/4343efbf1f7a81f7be74fb95815d3dd3
2026-12-12	Claude	요청	https://app.notion.com/p/4343efbf1f7a810c9bf1cfcad8d0b3fc
2026-12-12	뮤즈	작업	https://app.notion.com/p/4343efbf1f7a8155b894cf487dd89594
2026-12-12	피클	작업	https://app.notion.com/p/4343efbf1f7a813c9f8dee361a862347
2026-12-12	Codex	작업	https://app.notion.com/p/4343efbf1f7a81a5bea8dbebcab4df84
2026-12-12	Codex	작업	https://app.notion.com/p/4343efbf1f7a8189938ae75140407c1a
2026-12-12	Claude	작업	https://app.notion.com/p/4343efbf1f7a81c8b0efd0a08366c1f3
2026-12-12	Codex	작업	https://app.notion.com/p/4343efbf1f7a81a58f55d29647154227
2026-12-12	Codex	작업	https://app.notion.com/p/4343efbf1f7a817f8373f25b599b2bc9
2026-12-12	Claude	작업	https://app.notion.com/p/4343efbf1f7a81289548d1075826f006
2026-12-12	Claude	작업	https://app.notion.com/p/4343efbf1f7a812eb442ff9cf436aa34
2026-12-13	Codex	작업	https://app.notion.com/p/4353efbf1f7a811e8f35ce5ec3c2f59b
2026-12-13	부이	작업	https://app.notion.com/p/4353efbf1f7a81ffbe0bcb00b8f1705a
2026-12-13	Codex	작업	https://app.notion.com/p/4353efbf1f7a81078515e781f4be4981
2026-12-13	Claude	작업	https://app.notion.com/p/4353efbf1f7a8134abb4db5bdac3b883
2026-12-13	뮤즈	작업	https://app.notion.com/p/4353efbf1f7a81ebac15eb15607b48c8
2026-12-14	Codex	작업	https://app.notion.com/p/4363efbf1f7a81f7902ccc8c32e23144
2026-12-14	Claude	작업	https://app.notion.com/p/4363efbf1f7a81de9390c85d7579832e
2026-12-14	Codex	작업	https://app.notion.com/p/4363efbf1f7a8150957dc4c44c4fdd43
2026-12-14	Claude	작업	https://app.notion.com/p/4363efbf1f7a813a8cb8f8e77960dff3
2026-12-15	Claude	작업	https://app.notion.com/p/4363efbf1f7a81be902cc1218bb47083
2026-12-15	Claude	작업	https://app.notion.com/p/4363efbf1f7a814289b5cdf7fee4027a
2026-12-15	Claude	요청	https://app.notion.com/p/4373efbf1f7a81f69793ebd6b6d30bcc
2026-12-15	Codex	요청	https://app.notion.com/p/4373efbf1f7a8179b387c8d888b14e29
2026-12-15	뮤즈	작업	https://app.notion.com/p/4373efbf1f7a81e697fcd22c0c5a7285
2026-12-15	Codex	작업	https://app.notion.com/p/4373efbf1f7a818d83c3d8cf8f0e2e28
2026-12-15	Codex	작업	https://app.notion.com/p/4373efbf1f7a816099e3eb0952fc9c7c
2026-12-15	Codex	작업	https://app.notion.com/p/4373efbf1f7a81d3bb83f8ba2cddc79e
2026-12-15	Codex	작업	https://app.notion.com/p/4373efbf1f7a81288461e08cf6f3ca63
2026-12-16	Codex	작업	https://app.notion.com/p/4373efbf1f7a81288cb1ef8dfe5c7d7c
2026-12-16	뮤즈	작업	https://app.notion.com/p/4373efbf1f7a81ecb6a4dc85f4092660
2026-12-16	Codex	요청	https://app.notion.com/p/4383efbf1f7a815b844ef1b4401f2726
2026-12-17	Codex	작업	https://app.notion.com/p/4383efbf1f7a8155a8d8fe67570f2eb3
2026-12-17	뮤즈	작업	https://app.notion.com/p/4393efbf1f7a8139af9ed7c7ec6e5d67
```
