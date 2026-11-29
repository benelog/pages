---
theme: ../themes/green
title: AI 에이전트로 되살리고, 발행하고, 만들기
---

# AI 에이전트로 되살리고, 발행하고, 만들기

---

## 오늘 나눌 이야기

* 최근 AI 에이전트의 변화
* 옛 기록 되살리기
* 글과 영상 발행하기
* 나를 아는 AI 비서
* 나를 위한 프로그램 만들기
* 동창 모임을 위한 서비스 만들기
* 개발자를 위한 오픈 소스 만들기
* 종합 소감
* 무료 인프라

---

## 최근 AI 에이전트의 변화

---
class: quote-columns timeline
---

### AI는 얼마나 큰 변화인가

> AI는 인류가 다루는 가장 중요한 일 중 하나다. 전기나 불보다도 더 심대하다.
>
> 순다르 피차이(Google CEO), 2018년 1월 대담 · [CNBC 보도](https://www.cnbc.com/2018/02/01/google-ceo-sundar-pichai-ai-is-more-important-than-fire-electricity.html)

> AI의 발전은 마이크로프로세서, PC, 인터넷, 휴대전화의 탄생만큼이나 근본적인 변화다.
>
> 빌 게이츠, [The Age of AI has begun](https://www.gatesnotes.com/The-Age-of-AI-Has-Begun) (2023.3.21)

* **약 100만 년 전** 불 *불을 다룬 가장 오래된 흔적*
* **1882** 전기 *첫 상업용 발전소*
* **1969** 인터넷 *ARPANET 첫 연결*
* **1971** 마이크로프로세서 *Intel 4004*
* **1973** 휴대전화 *첫 휴대전화 통화*

<!--
원문
- Sundar Pichai (2018년 1월, 샌프란시스코 타운홀 대담, 진행 Kara Swisher):
  "AI is one of the most important things humanity is working on. It is more profound than, I dunno, electricity or fire."
  https://www.cnbc.com/2018/02/01/google-ceo-sundar-pichai-ai-is-more-important-than-fire-electricity.html
- Bill Gates, "The Age of AI has begun" (2023-03-21):
  "The development of AI is as fundamental as the creation of the microprocessor, the personal computer, the Internet, and the mobile phone."
  https://www.gatesnotes.com/The-Age-of-AI-Has-Begun

연표 참고
- 불: 약 100만 년 전, 남아공 원더워크 동굴에서 불을 다룬 흔적. 일상적인 사용은 약 40만 년 전부터.
- 전기: 1800 볼타 전지, 1831 패러데이 전자기 유도, 1879 에디슨 전구, 1882 에디슨 펄 스트리트 발전소(뉴욕, 첫 상업용 중앙 발전소).
- 인터넷: 1969.10.29 ARPANET 첫 메시지(UCLA → SRI), 1983.1.1 TCP/IP 전환.
- 마이크로프로세서: 1971.11 Intel 4004.
- 휴대전화: 1973.4.3 모토로라 마틴 쿠퍼의 첫 휴대전화 통화, 1983 첫 상용 휴대전화 DynaTAC 8000X.
- (게이츠 인용에 있는 PC: 1981 IBM PC)
-->

---

### AI 채팅 서비스 vs AI Agent

![](./ai-gent-flow.png)

<style>
img { width: 100%; height: auto; display: block; }
</style>

<!--
benelog/pages 의 20260426-ai-gent 발표에서 가져옴. 원본 다이어그램: ./ai-gent-flow.drawio
-->

---

### 클라우드 위의 내 컴퓨터

![](./dots.jpg)

<style>
img { height: 450px; }
</style>

---

### 그렇다면 맥미니는 괜히 산 것인가?
* 클라우드 위 내  PC의 한계
    * 상대적 저사항
    * 항상 켜 있지 않을 가능성 높음 -> 필요할 때 할당
    * 직접 설치한 프로그램을 유지하기 어려울 수도 있음 
* 역할 분담
    * 클라우드 위의 PC : 간헐적 요청 작업
    * 내가 산 내 PC : 집중적 고사양 작업 (예: 앱개발)

---
layout: two-cols-header
---

### AI 에이전트 간의 대화

::left::

![](./pickle-1.jpg)

::right::

![](./pickle-2.jpg)

<style>
img { height: 460px; }
</style>

<!--
원본 스크린샷: ./pickle.jpg (위아래 두 장으로 나눔)
-->

---
layout: two-cols-header
---

### 사람은 AI 팀의 관리자가 된다

::left::

* 기술이 발전할수록 지식 근로자의 일은 이전 시대 **관리자의 일**에 가까워졌다
* PC 보급 전에는 종이 위에서 손으로 정보를 처리했다
* 이제 말단 작업자는 AI, 사람은 **AI 팀의 관리자**

::right::

![](./d2-gm-before-cad.jpg)

CAD 도입 전 General Motors의 기술자들 (이미지 출처: ArchDaily)

<!--
출처: 정상혁, 'AI 시대의 개발자를 꿈꾸는 학생 개발자에게', 네이버 D2 https://d2.naver.com/helloworld/1975819
-->

---

### 관리자로서 AI에게 해 주는 일

‘작업자’를 ‘AI 에이전트’로 바꿔 읽으면, 전통적인 관리자의 일이 이제는 모두의 일이 된다

* 목표와 배경, 추구하는 가치, 평가 기준을 제시한다
* 참조할 정보가 어디에 있는지 알려 주어 정보 탐색 비용을 줄여 준다
* 역할을 명확히 정의해 일을 나눈다
    - 작업자별 장점과 비용(과금액)을 고려해서
    - 컨텍스트가 지나치게 넓어지지 않고, 전환은 최소화되도록
* 의사결정자와 작업자 사이에 빠른 피드백 사이클을 만든다

---

### 사람만이 책임을 질 수 있다

![](./d2-approval-stamps.png)

* AI가 모든 작업을 해 줘도, 그 결과물을 세상에 내보내는 **결정은 사람이 내린다**
* 그 영향의 책임은 AI에게 지시하고 **최종 승인한 사람**에게 돌아간다
* 책임이 큰 일일수록 사람이 직접 살펴볼 가치가 커진다

<style>
img { height: 200px; margin: 0.5rem 0 1.2rem; }
</style>

<!--
글에 나온 예: 수억 원의 돈을 처리하는 배치 잡에서 AI가 만든 코드가 완벽하다고 가정하고 배포하는 행위는 기댓값이 크게 마이너스인 도박.
Anthropic 팀은 풀 리퀘스트 위험도를 세 단계로 나눠 사람 승인 인원을 달리하고, 에이전트의 승인은 사람의 승인으로 인정하지 않는다.
-->

---

### 두 종류의 AI 사용자

> Type 1 사용자는 AI 기능을 **소비**하고, Type 2 사용자는 AI 시스템을 **조합**한다. 생산성 격차는 점진적이지 않다. 절벽이다.
>
> Michael Kerkhoff, [The AI Productivity Gap](https://www.contextstudios.ai/blog/the-ai-productivity-gap-two-kinds-of-users-are-emerging-and-the-divide-is-unbridgeable) (2026.2)

* **Type 1. 기업 사용자**: Outlook·Teams에 들어간 Copilot처럼 회사가 승인한 도구의 제안을 받아들이는 수동적 사용
* **Type 2. 파워 유저**: Claude Code·Cursor를 주 작업 환경으로 쓰고, MCP로 도구를 엮어 에이전트에게 작업 흐름 전체를 맡김
* **격차가 벌어지는 이유**: 쓸수록 쌓이는 학습 효과, 단일 벤더 종속, 대기업의 느린 도입(구매·보안 심사·배포·교육에 1~2년)
* 같은 회사 안에서도 상위 5% 사용자는 중간값 직원보다 AI에 메시지를 6배 많이 보낸다 (OpenAI 조사)

<!--
출처: Michael Kerkhoff (Context Studios), "The AI Productivity Gap: Two Kinds of Users Are Emerging — And The Divide Is Unbridgeable", 2026-02-02 (2026-05-31 갱신)
https://www.contextstudios.ai/blog/the-ai-productivity-gap-two-kinds-of-users-are-emerging-and-the-divide-is-unbridgeable

원문
- "Type 1 users consume AI features. Type 2 users compose AI systems."
- "The AI Productivity Gap isn't gradual. It's a cliff."
- "What's emerging isn't a spectrum. It's a binary."

글에 나온 수치
- OpenAI 자체 조사: AI 활용 상위 5%(95th percentile) 직원은 같은 회사 중간값 직원보다 AI 도구에 메시지를 6배 많이 보냄
- Complexity Science Hub 연구(Science 게재): 전 세계 AI 생성 코드 비중 2022년 5% → 2024년 말 약 30%. 생산성 향상은 숙련 개발자에게 집중, 주니어는 도입률 37%지만 생산성 향상은 거의 없음
- OpenAI 보고서가 인용한 MIT 연구: 공식 LLM 구독을 산 회사는 40%뿐이지만, 90% 이상의 회사에서 직원들이 개인 AI 도구를 업무에 씀
- 대기업 도입 기간(저자 추정): 구매 6~12개월, 보안 심사 3~6개월, IT 배포 2~4개월, 교육 1~2개월

저자의 권고: 단일 벤더 전략 버리기, 도입률이 아닌 성과 측정, 특정 도구 교육이 아닌 AI 리터러시 투자, 섀도 AI를 규제 대상이 아닌 시장 정보로 보기.
참고: 저자는 AI 컨설팅·개발 회사 대표. 본문 FAQ에서는 개별 기업은 멀티 모델 전략으로 격차를 좁힐 수 있다고도 말한다.
-->

---

## 옛 기록 되살리기

---
layout: two-cols-header
---

### Quick Basic 프로그램 보관소

::left::

* **목적**: 1990년대에 QuickBasic으로 만든 DOS 프로그램을 웹에서 다시 실행
* **기술 스택**
    - HTML, CSS, JavaScript
    - Canvas, Web Audio
* **인프라**
    - GitHub Pages

[qb-attic.benelog.net](https://qb-attic.benelog.net/) · [GitHub](https://github.com/benelog/qb-attic)

::right::

![](./case-qb-attic.png)

---
layout: two-cols-header
---

### 갈무리 보관소

::left::

* **목적**: 1990년대 PC통신 갈무리 글을 옛 통신 프로그램 '이야기 5.3' 화면으로 보여 주는 사이트
* **기술 스택**
    - HTML, CSS, JavaScript
    - Web Audio (모뎀 접속음 합성)
    - Python (글 변환)
* **인프라**
    - GitHub Pages

[atdt.benelog.net](https://atdt.benelog.net/) · [GitHub](https://github.com/benelog/atdt)

::right::

![](./case-atdt.png)

---
layout: two-cols-header
---

### Pages

::left::

* **목적**: 발표 자료, 분석 글, 옛 문서를 한 저장소에 모아 배포 (이 발표 자료도 여기에)
* **기술 스택**
    - Slidev (Markdown 슬라이드, PDF 내보내기)
    - 정적 HTML
    - Python (아래아한글 3.0 문서 변환, 페이스북 글 분석)
* **인프라**
    - GitHub Pages, GitHub Actions (빌드·배포)

[pages.benelog.net](https://pages.benelog.net/) · [GitHub](https://github.com/benelog/pages)

::right::

![](./case-pages.png)

---

## 글과 영상 발행하기

---
layout: two-cols-header
---

### diary.benelog.net 디자인 개편

::left::

* **목적**: 주로 여가 활동을 적은 일기
* **개편** (2026.9)
    - PC통신 스타일의 텍스트 메뉴로 글 탐색
    - 글 끝 구분선과 줄 단위로 나타나는 표시 효과
* **기술 스택**: Hugo, hugo.386k 테마, 둥근모꼴 글꼴
* **인프라**: Netlify

[diary.benelog.net](https://diary.benelog.net/) · [GitHub](https://github.com/benelog/diary)

::right::

![](./case-diary.png)

---
layout: two-cols-header
---

### bookshelf.benelog.net 디자인 개편

::left::

* **목적**: 읽은 책의 독서 기록
* **개편** (2026.9~10)
    - 독서 기록장 스타일 UI
    - 입체 표지 이미지, 태그 목록에 표지 표시
* **기술 스택**: Hugo, PaperCSS 테마를 고친 fork
* **인프라**: Netlify

[bookshelf.benelog.net](https://bookshelf.benelog.net/) · [GitHub](https://github.com/benelog/bookshelf)

::right::

![](./case-bookshelf.png)

---
layout: two-cols-header
---

### blog.benelog.net 디자인 개편

::left::

* **목적**: 한국어 개발 블로그 '개발수양록'
* **개편** (2026.2)
    - 헤더 검색창, 홈의 최근 글 목록, 모바일 헤더
    - 이후 옛 글을 JDK 25 등 최신 기준으로 다시 씀
* **기술 스택**: JBake, Gradle, AsciiDoc, FreeMarker
* **인프라**: Netlify

[blog.benelog.net](https://blog.benelog.net/) · [GitHub](https://github.com/benelog/blog)

::right::

![](./case-blog.png)

---

### 개발 블로그 최근 글

[blog.benelog.net](https://blog.benelog.net/)에 2026년 8~9월에 새 글 12편

* 새 글
    - [Java에서 외부 프로세스를 실행하기: JDK 25와 Linux 6.x 기준](https://blog.benelog.net/java-external-process)
    - [VO vs DTO: 정의와 용어 혼용의 역사](https://blog.benelog.net/vo-vs-dto)
    - [GitHub Actions의 실행 구조와 워크플로 튜닝 기법](https://blog.benelog.net/github-actions-tuning)
    - [Java 문자열 더하기 연산의 최적화](https://blog.benelog.net/java-string-concat)
    - [Cloud Run과 Turso로 개인 앱 배포하기](https://blog.benelog.net/cloud-run-turso-app)
    - [Claude Code에서 작업 중에 보낸 프롬프트가 전달되는 시점](https://blog.benelog.net/claude-code-steering)
* 옛 글 최신화
    - [Java auto boxing의 컴파일 방식과 Integer 캐시](https://blog.benelog.net/java-auto-boxing) (2009년 글을 JDK 25 기준으로)
    - [스레드 안전성의 문서화와 검증](https://blog.benelog.net/thread-safety-annotations) (2012년 글을 2026년 기준으로)
* 일부는 영어로 옮겨 tech.benelog.net에도 올림

<style>
.slidev-layout { font-size: 22px; }
</style>

<!--
2026-08~09 새 글 12편: Spring Retry, 부동소수점(IEEE 754), one-ftpserver, Claude Code 프롬프트 전달 시점, Cloud Run과 Turso, DoltHub 앱, Call by value vs Call by reference, Java 문자열 더하기, GitHub Actions 실행 구조, GitHub Actions 튜닝 사례, VO vs DTO, Java 외부 프로세스.
글마다 사실 확인 기록을 저장소의 fact-checks/ 에 남긴다.
-->

---
layout: two-cols-header
---

### tech.benelog.net

::left::

* **목적**: 개발수양록의 영어판 (2026.10 시작)
* **개편**: 개발수양록과 같은 디자인·도구로 새로 만들고, 글을 영어로 옮김
* **기술 스택**: JBake, Gradle, AsciiDoc, giscus (댓글)
* **인프라**: Netlify (빌드 때 JDK 25를 내려받음), Netlify DNS

[tech.benelog.net](https://tech.benelog.net/) · [GitHub](https://github.com/benelog/tech)

::right::

![](./case-tech.png)

---
layout: two-cols-header
---

### YouTube 채널 Benelog's tech net

::left::

* **목적**: tech.benelog.net 글을 2~3분짜리 영어 해설 영상으로 (7개, 2026.11 기준)
* **기술 스택**
    - Claude Code skill: 대본 → 내레이션 → 슬라이드 → 업로드
    - MoneyPrinterTurbo (영상 합성)
    - Kokoro TTS, faster-whisper (자막 타이밍)
    - Pillow (코드 슬라이드)
* **인프라**: 내 PC (렌더링), Claude in Chrome (업로드)

[youtube.com/@tech-benelog-net](https://www.youtube.com/@tech-benelog-net)

<!--
- 제작 도구: ~/command/tech-note (MoneyPrinterTurbo 를 git submodule 로).
- 목소리는 Kokoro am_michael. Kokoro 가 단어 타이밍을 주지 않아 faster-whisper(small.en) 단어 타임스탬프로 자막을 맞춘다.
- Kokoro 는 소리가 작아서(-28 LUFS) loudnorm 으로 -16 LUFS 목표로 키운다.
- Pexels 키나 LLM 키 없이: 배경 영상 대신 글의 코드를 그린 슬라이드를 내레이션 타이밍에 맞춰 넣는다.
- 배경 음악은 넣지 않는다.
-->


::right::

![](./case-youtube.png)

---

### 책 집필

책 『[AI 에이전트와 스프링 배치를 활용한 배치 엔지니어링](https://wikibook.co.kr/spring-batch-with-ai/)』 (위키북스, 2026.11.12)

[![](./spring-batch-with-ai.jpg)](https://wikibook.co.kr/spring-batch-with-ai/)

<style>
img { height: 360px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2); }
</style>

<!--
도서 정보: https://wikibook.co.kr/spring-batch-with-ai/ (ISBN 9791158397111)
YES24: https://www.yes24.com/product/goods/199971666
-->

---
layout: two-cols-header
---

### 연작 추리 단편 『포스트모템』

::left::

* **내용**: IT 회사의 장애를 둘러싼 연작 추리 단편 17화 (2026.9~11)
    - 1부 소설, 2부는 화마다 개념·교훈·실제 회사의 사고 사례를 푼 해설
    - 부록: 각 화의 소재가 된 장애 대응 문서와 국내 사례
* **삽화**: AI 이미지 생성으로 표지와 각 화 18장. 프롬프트와 검수 기록도 저장소에
* **인프라**: GitHub Pages (Jekyll)

[benelog.github.io/postmortem](https://benelog.github.io/postmortem/) · [GitHub](https://github.com/benelog/postmortem)

::right::

![](./case-postmortem.jpg)

<style>
img { max-height: 430px; }
</style>

---
layout: two-cols-header
---

### 『이해하며 만드는 나만의 웹 앱』 (미완성)

::left::

* **내용**: 코딩을 처음 하는 사람이 AI 코딩 에이전트에게 지시해 암기 카드 앱을 만들며 화면(HTML·CSS), 로직(Go), 데이터(SQL)를 한 층씩 이해하는 책
* **예제 앱**: Vercel + Supabase에 올려 월 0원으로 운영
* **공개**: 원고 CC BY-NC-SA 4.0, 예제 코드 MIT. 웹·PDF·EPUB

[benelog.github.io/flashcard](https://benelog.github.io/flashcard/) · [GitHub](https://github.com/benelog/flashcard)

::right::

![](./case-book-flashcard.png)

---
layout: two-cols-header
---

### 『애플리케이션 개발자를 위한 LLM의 원리』 (미완성)

::left::

* **내용**: LLM을 쓰는 시스템을 만드는 개발자를 위한 동작 원리, 오픈 모델 표준, RAG
    - 4부 14장, 부록 3개
    - LLM 호출 한 번의 해부에서 시작해 microGPT, 추론 서빙, 가중치 포맷, 토크나이저, 한국어 RAG까지
* **예제**: 실행 가능한 Java 코드

[benelog.github.io/llm-principles](https://benelog.github.io/llm-principles/) · [GitHub](https://github.com/benelog/llm-principles)

::right::

![](./case-book-llm-principles.png)

---
layout: two-cols-header
---

### 『바닥부터 다져 올리는 Spring Data JDBC』 (미완성)

::left::

* **내용**: JDBC 표준부터 Spring JDBC, 트랜잭션, Spring Boot, Spring Data JDBC, Spring JDBC Plus까지 한 층씩 쌓아 올리는 책 (10장)
* **예제**: 장마다 기능을 더해 완성하는 암기 카드 앱 Flashcard
    - 원고의 코드는 모두 빌드·테스트되는 예제 저장소에서 include

[benelog.github.io/spring-jdbc-book](https://benelog.github.io/spring-jdbc-book/) · [GitHub](https://github.com/benelog/spring-jdbc-book)

::right::

![](./case-book-spring-jdbc-book.png)

---

### AI와 글 쓰기하면서 느낀 점
* 핵심 주장, 큰 논리적 구조는 사람이 잡아야
    * 안 그러면  
* AI가 잘 하는 일
    * 자료 조사
    * 사실 확인
    * 논리적 구조 검증
* 여러 LLM 간의 상호 검토도 도움이 됨
    * Claude와 Codex를 함께 사용 
* Claude 말투를 그대로 남기지 말자
    * [한국어 기술 글쓰기 공통 지침](https://github.com/benelog/korean-tech-writing/blob/main/skills/korean-tech-writing/SKILL.md)을 정의해서 사용

---

## 나를 아는 AI 비서

---
layout: two-cols-header
---

### 개인 지식 챗봇 benelog-archivist

::left::

* **목적**: 내 글과 기록을 바탕으로 답하고, 아침마다 브리핑을 보내는 Telegram 챗봇
* **기술 스택**
    - Hermes Agent (LLM 에이전트), Python
    - kqmd (한국어 검색 MCP 서버)
    - LLM: OpenAI Codex (ChatGPT 구독)
* **인프라**
    - Modal (메시지가 올 때만 켜지는 컨테이너, 무료 한도 안에서 운영)
    - Telegram Bot webhook

[GitHub](https://github.com/benelog/hermes-modal)

::right::

![](./case-hermes-modal.png)

<style>
img { max-height: 430px; }
</style>

---

### benelog-archivist: 프로그램 구조

![](./hermes-modal-flow.png)

<style>
img { height: 480px; display: block; margin: 0 auto; }
</style>

<!--
원본 다이어그램: ./hermes-modal-flow.drawio
- gateway 컨테이너: max_containers=1, scaledown_window=600초, min_containers 미지정. 첫 메시지는 cold start로 몇 초~십수 초 늦을 수 있다.
- Volume 5개: hermes-home, hermes-workspace, qmd-cache, qmd-config, book-rank (그림에는 둘만).
- cron_tick 은 Hermes cron 실행 시각에 gateway 컨테이너를 미리 띄우는 Modal Cron. Hermes cron 자체는 gateway 컨테이너 안에서 실행된다.
- runtime 에서 만들어진 skill 은 agent:end 훅이 commit_skills 함수를 불러 이 저장소에 push.
- book_rank_page: 날짜별 순위 표 웹 페이지(Modal fastapi_endpoint).
-->

---

### benelog-archivist: 검색 인덱싱

* **kqmd**: [QMD](https://github.com/tobi/qmd)에 [Kiwi](https://github.com/bab2min/Kiwi) 한국어 형태소 분석을 더한 fork
    - BM25 키워드 검색 + 벡터 검색 + 재순위화(rerank)
    - 임베딩·재순위화·질의 확장 모델(GGUF)을 내려받아 CPU에서 실행. 외부 임베딩 API 없음
    - 복합어, 한영 혼합 붙여쓰기도 찾음 (검색 재현율 QMD 23% → K-QMD 100%, kqmd 벤치마크)
* **인덱싱 대상**: GitHub 저장소 6개의 Markdown·AsciiDoc
    - blog, wiki, devnote, bookshelf, bookshelf-it, diary
* **갱신**: `sync_qmd`가 저장소를 clone/pull → `qmd update` → `qmd embed`
* Hermes에는 `qmd mcp`로 MCP 서버로 붙음

<!--
- 저장소 목록: hermes-modal 의 scripts/qmd_repos.yml
- QMD_LLAMA_GPU=false 로 CPU 에서 임베딩/재순위화. 색인과 모델은 Volume qmd-cache 에.
- kqmd 벤치마크: search recall 26개 질의 QMD 23% → K-QMD 100%, query recall 11개 QMD 0% → K-QMD 82% (kqmd README).
- kqmd@2.1.0-kqmd.1 을 npm 으로 설치.
-->

---

### benelog-archivist: 하는 일

* **질문에 답하기**: 내 블로그·위키·독서 기록·일기에서 찾아서 답함
* **정해진 시각의 브리핑** (Hermes cron, 정의는 Git으로 관리)
    - 매일 07:00 AI 비용 관련 뉴스 브리핑
    - 매일 07:00 영어 학습 자료에서 무작위로 고른 영어 표현 5개
    - 매주 토요일 07:00 지난 1주일의 Git 커밋으로 본 학습·활동 보고
* **책 순위 보고**: 매일 07:00 YES24·교보문고·알라딘 순위와 전날 대비 변동
    - Telegram에서 `/kyobo 117`처럼 수동 기록도
* **스스로 늘어나는 skill**: 대화 중 만든 skill을 저장소에 자동 커밋

<!--
- cron 정의: cron_jobs/*.json (ai-cost-news, english-random-expressions, weekly-git-activity)
- 책 순위: scripts/book_rank.py. 교보문고는 클라우드 IP에 빈 응답을 줘서 Jina Reader 로 다시 받음.
- 날짜별 순위 표: https://benelog--book-rank.modal.run
-->

---

## 나를 위한 프로그램 만들기

---
layout: two-cols-header
---

### Flashcard

::left::

* **목적**: 단어·문장·개념의 뜻을 카드로 뒤집으며 익히는 학습 앱과, 이 앱으로 웹 개발을 설명하는 책
* **기술 스택**
    - Go, Gin, html/template, htmx, PWA
    - 책: AsciiDoc
* **인프라**
    - Vercel (서버리스 함수)
    - Supabase (PostgreSQL, OAuth)
    - GitHub Pages (책)

[benelog.github.io/flashcard](https://benelog.github.io/flashcard/) · [GitHub](https://github.com/benelog/flashcard)

::right::

![](./case-flashcard.png)

---
layout: two-cols-header
---

### Book Play

::left::

* **목적**: 삽화가 있는 영어 책으로 영어를 배우는 텍스트 어드벤처
* **기술 스택**
    - HTML, CSS, JavaScript (빌드 없음)
    - Web Speech API, PWA
    - 녹음 도구: Python, OpenAI TTS, Kokoro
* **인프라**
    - GitHub Pages, Netlify DNS

[book-play.benelog.net](https://book-play.benelog.net/) · [GitHub](https://github.com/benelog/book-play)

::right::

![](./case-book-play.jpg)

---
layout: two-cols-header
---

### Sim Office

::left::

* **목적**: 미국 바닷가 도시의 IT 회사 직원이 되어 출퇴근·회의·점심·장보기를 하는 오픈 월드 3D 게임
    - 대사를 듣고 네 가지 보기에서 알맞은 대답 고르기
    - 15일 미션: 스탠드업, 코드 리뷰, 고객 협상, 출장 등
* **기술 스택**
    - HTML, CSS, JavaScript (빌드 없음), three.js
    - 브라우저 TTS, DoltHub (대화 데이터 공개 사본)
* **인프라**: GitHub Pages

[sim-office.benelog.net](https://sim-office.benelog.net/) · [GitHub](https://github.com/benelog/sim-office)

::right::

![](./case-sim-office.png)

---
layout: two-cols-header
---

### Habit Chain

::left::

* **목적**: 매일 칸을 채우며 습관의 사슬을 끊지 않게 돕는 기록 앱
* **기술 스택**
    - TypeScript, htmx
* **인프라**
    - Cloudflare Pages (`_worker.js`)
    - DoltHub (버전 관리되는 DB)
    - Netlify DNS

[chain.benelog.net](https://chain.benelog.net/) · [GitHub](https://github.com/benelog/habit-chain)

::right::

![](./case-habit-chain.png)

<style>
img { max-height: 430px; }
</style>

---
layout: two-cols-header
---

### TIL

::left::

* **목적**: Markdown으로 쓰는 Today I Learned 기록장
* **기술 스택**
    - Go (표준 `net/http`), htmx, PWA
    - distroless 컨테이너 이미지
* **인프라**
    - Google Cloud Run (도쿄)
    - Turso (도쿄)
    - GitHub Actions (자동 배포)

[til.benelog.net](https://til.benelog.net/) · [GitHub](https://github.com/benelog/til)

::right::

![](./case-til.png)

<style>
img { max-height: 430px; }
</style>

---
layout: two-cols-header
---

### PDF Refinery

::left::

* **목적**: 스캔한 책 PDF에 OCR로 검색 가능한 텍스트를 입히는 명령줄 도구
* **기술 스택**
    - Python, PaddleOCR, pikepdf
* **인프라**
    - PyPI (GitHub Actions에서 배포)
    - 실행은 내 PC에서

[pypi.org/project/pdf-refinery](https://pypi.org/project/pdf-refinery/) · [GitHub](https://github.com/benelog/pdf-refinery)

::right::

![](./case-pdf-refinery.png)

---
layout: two-cols-header
---

### PDF Bindery

::left::

* **목적**: ScanSnap으로 스캔한 책을 PDF 한 권으로 묶고, OCR 텍스트를 고치는 리눅스 데스크톱 앱
* **기술 스택**
    - Go, Fyne
    - OCR: PDF Refinery, Tesseract, Codex·Claude CLI
* **인프라**
    - GitHub Actions (CI)

[GitHub](https://github.com/benelog/pdf-bindery)

::right::

![](./case-pdf-bindery.png)

---
layout: two-cols-header
---

### Casual Games

::left::

* **목적**: 브라우저에서 바로 하는 간단한 게임 22종 (포커, 볼링, 당구, 윷놀이, 주차 등)
* **기술 스택**
    - HTML, CSS, JavaScript (ES 모듈, 빌드 없음)
    - three.js (3D), cannon-es (물리)
    - PWA (홈 화면에 설치)
* **인프라**
    - Netlify

[casual-games.benelog.net](https://casual-games.benelog.net/) · [GitHub](https://github.com/benelog/casual-games)

::right::

![](./case-casual-games.png)

---

## 동창 모임을 위한 서비스 만들기

---
layout: two-cols-header
---

### 1997년 신촌 캠퍼스 산책 게임

::left::

* **목적**: 1997년의 연세대 신촌 캠퍼스를 걸어 다니는 웹 3D 게임
* **기술 스택**
    - three.js, Vite
    - Blender Python 스크립트 (3D 에셋 생성)
* **인프라**
    - GitHub Pages
    - Cloudflare Workers (쪽지 쓰기)
    - DoltHub

[yonsei-1997.benelog.net](http://yonsei-1997.benelog.net/) · [GitHub](https://github.com/yonsei-reunion/campus-1997)

::right::

![](./case-campus-1997.jpg)

---
layout: two-cols-header
---

### ABC 도서관

::left::

* **목적**: 북클럽 밴드 글에서 책을 찾아 책·저자·태그별로 보여 주는 사이트
* **기술 스택**
    - Go, htmx, Bun (PostgreSQL)
    - Playwright (밴드 읽기), Claude API (책 정보 추출)
* **인프라**
    - Firebase Hosting, Cloud Run (웹, 배치 Job)
    - Cloud Scheduler, Neon (PostgreSQL)

[abc-lib.web.app](https://abc-lib.web.app/) · [GitHub](https://github.com/yonsei-reunion/abc-library)

::right::

![](./case-abc-library.png)

---
layout: two-cols-header
---

### ABC 도서관: Telegram으로 운영

::left::

* 운영자와 봇의 Telegram 대화방에서 명령
    - `/renew`: 밴드 다시 로그인. 1회용 링크를 폰에서 열어 로그인
    - `/scrap`: 밴드 수집(일일 배치) 실행
    - `/weekly`: 카카오톡 대화방 주간 요약 실행
* 배치 결과와 밴드 세션 만료를 Telegram으로 알림
* **인프라**: Cloud Run 서비스(Telegram webhook), Secret Manager(밴드 로그인 세션)

::right::

![](./case-abc-telegram.png)

<!--
- 밴드 세션은 로그인 후 48시간에 끝난다. 배치가 끝날 때 만료가 24시간 안이면 Telegram 으로 알린다.
- /renew: Cloud Run 서비스 abc-band-login 이 서울에서 창 없는 브라우저로 로그인 화면을 열고, 폰이 그 화면을 보며 직접 로그인. 새 세션을 Secret Manager 에 새 버전으로 올린다.
- /scrap, /weekly: Cloud Run Admin API 로 abc-batch Job 을 인자를 바꿔 실행. 오늘 성공한 일일 배치가 있으면 /scrap 은 실행하지 않는다.
- 밴드 글이나 회원 정보는 Telegram 으로 보내지 않는다.
-->


---
layout: two-cols-header
---

### Kakao to Sheet

::left::

* **목적**: 카카오톡 단체방 메시지를 Google Sheet에 모아 주간 요약에 쓰는 Android 앱
    - 공식 API가 없어 내 폰이 접근성 서비스로 말풍선을 읽음
* **기술 스택**
    - Kotlin (Android 접근성 서비스)
    - Google Apps Script (시트 웹 앱)
* **인프라**: Google Sheets

[GitHub](https://github.com/benelog/kakao-to-google-sheet)

::right::

```text
[폰: Kakao to Sheet 앱]
  방을 열어 보는 동안 말풍선을 읽음
        │ 묶어서 POST
        ▼
[Apps Script 웹 앱]
        │
        ▼
[Google Sheet: 달마다 탭]
        ▲ GET (기간별 메시지)
        │
[ABC 도서관 주간 요약 배치]
```

<!--
- 원래 benelog/hermes-modal 의 kakao-collector/ 였다. 예전에는 Modal 에 저장하고 Hermes 가 요약했다.
- 읽기 전용. 카톡에 글을 쓰지 않는다. 긴 메시지는 '전체보기'를 열어 전문을 읽고 바로 닫는다. 지난 대화는 자동 스크롤로 백필.
- 시트는 이번 달·지난 달 탭만 남긴다. Apps Script 배포는 clasp.
- 폰 DB 에는 30일 보관. 같은 메시지가 고쳐지면(잘린 본문 → 전문, 빈 날짜 → 날짜) uid 로 같은 행을 고친다.
- 웹 앱이 하루 한 번 중복 행을 지우고 빈 날짜·시각을 앞뒤 행으로 추정한다(arrange).
- 카카오톡 업데이트로 화면 id 가 바뀌면 캘리브레이션 모드로 다시 맞춘다.
-->

---
layout: two-cols-header
---

### Bank Sheet

::left::

* **목적**: 신한은행 모임통장 입금 내역을 모임장이 아닌 사람도 엑셀로 내려받게 해 주는 데스크톱 앱
* **기술 스택**
    - Go, Fyne
    - Playwright (Chrome 로그인 프로필로 은행 사이트 접속)
    - goquery (거래 내역 파싱), excelize (xlsx 생성)
* **배포**
    - GitHub Releases (Linux, Windows 실행 파일)

[GitHub](https://github.com/benelog/bank-sheet)

::right::

![](./case-bank-sheet.png)

<style>
img { max-height: 430px; display: block; margin: 0 auto; }
</style>

---

## 개발자를 위한 오픈 소스 만들기

---
layout: two-cols-header
---

### Spider Sense (미완성)

::left::

* **목적**: 로컬 개발 중인 앱의 요청·SQL·오류·로그·JVM 지표를 1초 안에 브라우저로 보여 주는 관측 도구
    - 같은 jar가 AI 코딩 에이전트용 CLI도 됨: N+1, 인덱스 없는 쿼리를 trace와 함께 순위로 알려 줌
* **기술 스택**
    - Java 25, OpenTelemetry (OTLP/HTTP), H2
    - jar 하나, JVM 옵션 하나

[데모](https://spider-sense.benelog.net/demo/) · [매뉴얼](https://spider-sense.benelog.net/) · [GitHub](https://github.com/benelog/spider-sense)

::right::

![](./case-spider-sense.png)

---
layout: two-cols-header
---

### Spider Silk (미완성)

::left::

* **목적**: Jakarta Servlet API 위의 얇은 웹 프레임워크
    - 리플렉션·애너테이션 스캔·프록시 없음 → 빠른 시작, GraalVM native image 설정 불필요
    - 핸들러는 `WebResponse handle(WebRequest request)` 하나
* **기술 스택**: Java 25, Jetty, jte (선택: Tomcat, Undertow, Thymeleaf 등)
* **배포**: Maven Central (1.1.0)

[spider-silk.benelog.net](https://spider-silk.benelog.net/) · [GitHub](https://github.com/benelog/spider-silk)

::right::

![](./case-spider-silk.png)

---
layout: two-cols-header
---

### MD Lens

::left::

* **목적**: Markdown 파일을 터미널에서 보기 좋게 출력하는 명령줄 뷰어 (`mdl`)
    - 제목은 큰 글꼴 이미지로, 그림은 터미널 안에 바로 표시
    - 코드 문법 강조, 표, 체크 목록, 클릭되는 링크
    - kitty·iTerm2 이미지 프로토콜이 없으면 반각 블록(`▀`)으로 대신 그림
* **기술 스택**
    - Go, goldmark (Markdown 파싱)
* **배포**
    - GitHub Releases (Linux, Windows 실행 파일)

[GitHub](https://github.com/benelog/md-lens)

::right::

![](./case-md-lens.png)

---
layout: two-cols-header
---

### Obsidian Site

::left::

* **목적**: Obsidian 노트 저장소를 정적 웹 사이트로 만드는 생성기
    - 노트 사이의 링크 그래프, `[[위키링크]]`, 역링크 자동 생성
* **기술 스택**
    - TypeScript, Node.js, marked
* **배포**
    - npm (`npx obsidian-site build`)
    - GitHub Action (`benelog/obsidian-site@v1`)
    - 바로 쓰는 [템플릿 저장소](https://github.com/benelog/obsidian-site-template)

[npm](https://www.npmjs.com/package/obsidian-site) · [GitHub](https://github.com/benelog/obsidian-site)

::right::

![](./case-obsidian-site.png)

---
layout: two-cols-header
---

### One FTP Server

::left::

* **목적**: 명령 한 줄로 띄우는 FTP 서버
    - 설정 파일 없이 옵션만으로, 접속 명령을 출력
    - FTPS 인증서도 메모리에서 만듦
* **기술 스택**: 2012년 Java → Go, ftpserverlib
* **배포**: GitHub Releases

[GitHub](https://github.com/benelog/one-ftpserver)

::right::

![](./case-one-ftpserver.png)

<style>
img { max-height: 430px; display: block; margin: 0 auto; }
</style>

<!--
- 접속할 curl·wget 명령을 시작할 때 출력. --ssl 만 주면 FTPS, 키 저장소(.jks) 불필요.
- 예전 버전은 jar 안의 ftpkeystore.jks 를 매번 작업 디렉터리에 복사했고 그 비밀번호가 소스에 있었다.
- --timeout=30m 처럼 정해진 시간 뒤 스스로 종료. --cert/--key 로 Let's Encrypt 인증서도.
- 캡처: ~/Public 을 홈으로 띄우고 curl 로 올린 뒤 목록을 받은 실제 출력.
-->

---
layout: two-cols-header
---

### Uploader

::left::

* **목적**: 웹 브라우저로 서버에 파일을 올리는 도구
    - 비밀번호는 시작할 때마다 새로 만들어 출력
    - 큰 파일도 디스크로 바로 씀 (1GiB에 RSS 10MiB)
* **기술 스택**: 2011년 Java(WAR) → Go, `net/http`
* **배포**: GitHub Releases

[GitHub](https://github.com/benelog/uploader)

::right::

![](./case-uploader.png)

<style>
img { max-height: 430px; display: block; margin: 0 auto; }
</style>

<!--
- SSH 를 쓸 수 없을 때 받는 쪽에서 실행. 사용자는 OS 계정, 비밀번호는 128비트 난수. HTML 템플릿은 go:embed.
- 예전에는 WAR 를 서블릿 컨테이너에 배포해야 했다. URL(/form.html, /upload.html)은 그대로 유지.
- --no-auth 로 예전처럼 인증 없이도 띄울 수 있다. TLS 는 없으니 믿을 수 있는 네트워크에서만.
-->

---
layout: two-cols-header
---

### Shell Proxy

::left::

* **목적**: HTTP로 셸 명령을 실행하는 서버
    - 기본: 명령 하나 → 결과 JSON
    - `--interactive`: 브라우저 터미널에서 `vi`·`top` 실행
* **기술 스택**: 2014년 Java → Go, PTY, WebSocket, xterm.js
* **배포**: GitHub Releases

[GitHub](https://github.com/benelog/shell-proxy)

::right::

![](./case-shell-proxy.png)

<!--
- HTTP Basic 인증은 끌 수 없다. creack/pty, gorilla/websocket.
- 캡처: --interactive 로 띄워 /term 에서 vi 로 main.go 를 연 화면.
- TLS 없음 → localhost, 사설망, 내 컨테이너에서만.
-->

---

## 종합 소감

---

### 느낀 점
* 만드는 재미가 있다.
    * 회사 일에 비하면 책임 없는 쾌락
* AI의 초안과 만족하고 배포할 수 있는 수준의 차이는 크다.
    * 많은 버그 갯수 :https://github.com/benelog/spider-sense/issues?q=is%3Aissue+state%3Aclosed
* 내가 만들고 나도 안 쓰는 도구도 많아진다.
* 발산은 쉽고 마무리는 어렵다

---

### 만족도가 가장 높았던 활동은?
* 과거 블로그글 최신화
* 과거 자료 정리
* 동창회 활동
    * https://yonsei-1997.benelog.net/
    * http://abc-lib.web.app/
* 오픈 소스 기여
    * https://benelog.net/opensource/

---

## 무료 인프라

---
class: cover-grid
---

### 개념을 알기 위한 추천 도서

* [![](https://image.yes24.com/goods/187173505/XL)](https://www.yes24.com/product/goods/187173505) **바이브 코더를 위한 최소한의 AI/IT 지식**

---

### 필요한 인프라

AI로 만든 개인 앱을 무료로 운영하라면

* **정적 페이지 서빙** : 고정된 콘텐츠만 공유한다면 이것만 있어도 됨.
    * GitHub Pages
    * Surge.sh
    * Netlify
* **앱 서버**, **DB**: 데이터 저장까지 필요 할때
* AI와의 대화를 통해 무료 인프라를 찾으면 됨

---

### 앱 서버를 고르는 기준

* **카드 등록**: 무료 한도만 써도 결제 수단을 요구하는 곳이 많다
* **상시 가동**: 요청이 없을 때 인스턴스를 정지하는 곳은, 다음 요청이 재시작을 30초~1분 기다린다
* **리전**: 한국과 가까운 리전을 무료로 쓸 수 있는가
* **도메인**: 무료 플랜에서 내 도메인을 붙일 수 있는가

---

### 카드 없이 쓰는 앱 서버

| 서비스 | 무료 한도 | 주의할 점 |
|---|---|---|
| [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/pricing/) | 하루 요청 10만, 호출당 CPU 10ms | V8 런타임 전용. 유휴 정지 없음 |
| [Render](https://render.com/docs/free) | 512MB RAM, 0.1 CPU, 월 750시간 | 15분 유휴 후 정지, 재시작에 30초~1분 |
| [Hugging Face Spaces](https://huggingface.co/pricing) | 2 vCPU, 16GB RAM | 공개 Space만. 유휴 시 정지 |
| [Back4app Containers](https://www.back4app.com/pricing/container-as-a-service) | 컨테이너 1개, 256MB RAM | 임시 URL이 만료되면 배포가 삭제됨 |
| [Vercel](https://vercel.com/pricing) Hobby | 함수 호출 월 100만, 전송 월 100GB | 비상업 용도. 프런트엔드 특화 |
| [Netlify](https://www.netlify.com/pricing/) | 대역폭 월 100GB, 빌드 300분 | 정적 호스팅·프록시용. Go 함수는 2027.7 종료 |

<style>
table { font-size: 21px; }
</style>

<!--
- Render, Vercel Hobby 는 '대체로' 카드 불필요.
- Cloudflare Workers: 정적 자산 요청은 무제한 무료. 번들 3MB(gzip), 메모리 128MB.
- Hugging Face Spaces: SDK를 docker 로 지정하면 임의의 Dockerfile 을 돌릴 수 있다. 포트 7860. 영구 스토리지는 유료.
- Back4app: 대시보드에 'URL is temporary and will be live for 60 minutes' 표시. 만료되면 URL만이 아니라 배포가 삭제됨. 커스텀 도메인은 유료.
- Netlify: Go 함수는 Lambda 호환 모드로만 동작하고, 2027-07-01부터 이 모드의 함수가 포함된 배포는 거부된다. Netlify Edge Function 월 100만 호출.
-->

---

### 카드 등록이 필요한 앱 서버

| 서비스 | 무료 한도 (월) | 주의할 점 |
|---|---|---|
| [Google Cloud Run](https://cloud.google.com/run/pricing) | 요청 200만, 180,000 vCPU-초 | 도쿄 리전(서울은 커스텀 도메인 직접 연결 불가). 결제 계정 연결 필수 |
| [Azure Container Apps](https://azure.microsoft.com/pricing/details/container-apps/) | 요청 200만, 180,000 vCPU-초 | scale-to-zero. Cloud Run과 비슷 |
| [AWS Lambda](https://aws.amazon.com/lambda/pricing/) | 요청 100만, 400,000 GB-초 | Lambda 런타임 인터페이스 구현 필요 |
| [Oracle Cloud](https://www.oracle.com/cloud/free/) | ARM 4 OCPU, 24GB RAM | VM. Coolify·Dokploy를 올리면 무료 PaaS |
| [Northflank](https://northflank.com/pricing) | 서비스 2개, 잡 2개, addon 1개 | 유휴 정지 없음. 무료 리전은 미국·유럽뿐 |

<style>
table { font-size: 21px; }
</style>

<!--
- Cloud Run 메모리: 월 360,000 GiB-초. 결제 계정이 닫혀 있으면 API가 활성화되지 않는다(billingEnabled: False).
- Azure Container Apps 메모리: 월 400,000 GiB-초. Dapr, 리비전 기반 트래픽 분할이 강점.
- Oracle Cloud Always Free: 블록 스토리지 200GB. 무료 티어 중 사양이 가장 좋다. 리전별 ARM 재고 문제, 유휴 자원 회수 정책 주의.
- Northflank: 'Developer Sandbox 사용 중에는 과금하지 않는다'고 하지만 카드 없이는 리소스를 못 만든다. 무료 컴퓨트 0.1 vCPU / 256MB. 아시아(싱가포르)는 유료.
-->

---

### 앱 서버 고르기

* 카드 없이 상시 가동 → **Cloudflare Workers**
    - V8 런타임과 호출당 CPU 10ms 제약 안에서
* 카드 없이, 유휴 정지 후 첫 응답이 30초~1분 늦어도 괜찮다 → **Render**, **Hugging Face Spaces**
* 결제 계정이 있고 응답 속도가 중요하다 → **Google Cloud Run** 도쿄 리전
* ARM 4코어·24GB RAM을 상시 켜 두고 싶다 → **Oracle Cloud** VM + Coolify / Dokploy
* 정적 사이트, 도메인, DNS → **Netlify**

<!--
Back4app Containers 가 유일한 후보였지만 임시 URL 만료 시 배포가 삭제되어 상시 운영은 불가. 카드 없는 짧은 데모용으로는 쓸 만하다.
Go 서버라면 Netlify Functions 는 피할 것.
-->

---

### Cloudflare Workers

* 무료: 하루 요청 10만, 호출당 CPU 10ms, 카드 불필요
    - CPU가 실제로 계산한 시간만 10ms 한도에 포함. 외부 API 응답을 기다리는 시간은 빠진다
    - 정적 자산 요청은 무제한 무료
* 제약: 번들 3MB(gzip), 메모리 128MB, 파일 시스템 없음

<!--
- Workers Paid($5/월): 월 1천만 요청 + 3천만 CPU-ms, 호출당 CPU 최대 30초(설정 시 5분).
- Go 는 GOOS=js GOARCH=wasm 으로 빌드하면 무료 번들 3MB를 금방 넘는다. TinyGo 권장.
- Postgres/MySQL 같은 TCP 드라이버는 Hyperdrive 같은 중계가 필요.
- 커스텀 도메인은 DNS가 Cloudflare 에 있어야 한다. 다른 곳에 있으면 Cloudflare Pages 를 CNAME으로 붙인다.
-->

---

### 무료 DB 비교

| 서비스 | 정체 | 무료 한도 | 유휴 시 |
|---|---|---|---|
| [Turso](https://turso.tech/pricing) | SQLite(libSQL), HTTP 접속 | DB 100개, 5GB, 월 5억 행 읽기 | 영향 없음 |
| [Neon](https://neon.com/docs/introduction/plans) | 서버리스 Postgres | 0.5GB, 월 100 CU-시간 | 5분 후 정지 |
| [Supabase](https://supabase.com/pricing) | Postgres + REST + 인증 | 500MB, 활성 프로젝트 2개 | 7일 후 정지 |
| [InstantDB](https://www.instantdb.com/pricing) | 실시간 동기화 DB | 1GB, API 요청 무제한 | 정지 없음 |
| [DoltHub](https://www.dolthub.com/pricing) | 버전 관리되는 MySQL 호환 DB | 공개 무료, 비공개 100MB | 영향 없음 |
| [Back4app BaaS](https://www.back4app.com/pricing/backend-as-a-service) | Parse + MongoDB | 월 요청 25,000, 250MB | |

모두 카드 없이 시작할 수 있다

<style>
table { font-size: 20px; }
</style>

<!--
- Turso: 월 1천만 행 쓰기. 텍스트 기록용이면 5GB는 글 1건을 10KB로 잡아도 50만 건.
- Neon: 프로젝트 100개. 2025년 Databricks 인수 후 무료 컴퓨트가 50 → 100 CU-시간으로 늘었다. 재개에 수백 ms.
- Supabase: egress 5GB, MAU 5만. 7일간 DB 요청이 없으면 프로젝트 자동 정지 → 정지를 막으려면 7일 안에 한 번씩 크론으로 쿼리를 보내야 한다. 브라우저가 DB API를 직접 호출하는 구조라 Row Level Security를 설정하지 않으면 공개된 키로 누구나 테이블을 읽고 쓸 수 있다.
- InstantDB: 상업적 사용도 허용. 서버 측 공식 SDK는 JS, Python 뿐.
- DoltHub: Git처럼 commit / branch / merge / diff. 비공개 초과 시 Pro $5/월(5GB). 상시 MySQL 엔드포인트(Hosted Dolt)는 무료 티어 없음.
- Back4app BaaS: 월 25,000 요청은 하루 약 830건. 파일 1GB. 컨테이너 호스팅(Back4app Containers)과는 별개 상품.
-->

---

### DB 고르기

* 서버리스·무료 PaaS 위의 개인 프로젝트 → **Turso**
    - 요청마다 HTTP로 접속해서, 인스턴스가 새로 뜰 때 DB 커넥션을 맺느라 기다리는 시간이 없다
    - 로컬은 SQLite 파일, 배포는 Turso. 접속 URL만 바꾸면 같은 코드로 실행된다
* Postgres 기능이 필요하고, 요청 간격이 5분(유휴 정지 기준)보다 짧다 → **Neon**
* 인증·스토리지·실시간까지 한 번에 → **Supabase** (7일 정지 주의)
* 브라우저끼리 데이터를 실시간으로 동기화하는 협업 앱 → **InstantDB**
* 데이터의 변경 이력이 중요하다 → **Dolt / DoltHub**
* 앱 호스팅이 함께 주는 DB는 제약이 크다
    - Render Postgres는 30일 제한, Koyeb Postgres는 기존 사용자만

<!--
- Turso 실무 팁: libsql:// 스킴은 웹소켓. 서버리스에서는 https:// 로 바꿔 요청 단위 HTTP로 쓴다.
  Go 에서는 CGO가 필요한 go-libsql 대신 순수 Go 인 libsql-client-go 를 쓴다(정적 바이너리, distroless 이미지).
- 그 밖의 PaaS 내장 DB: Netlify DB(Neon 기반, 2026.4 GA, 크레딧 기반 플랜 전용), Northflank addon(상시 가동, 무료 슬롯 1개).
-->

---

### 조합 예시 1

```text
til.benelog.net   Netlify DNS의 CNAME → ghs.googlehosted.com
  → Cloud Run     도쿄 (asia-northeast1), 커스텀 도메인 매핑
  → Turso         도쿄 (aws-ap-northeast-1)
```

* 결제 계정은 필요하지만 Cloud Run 무료 한도 안이라 실질 $0
* 서울 + Netlify 프록시에서 도쿄 + 직접 매핑으로 옮김: 응답 347ms → 224ms (중앙값)
    - 서울 리전은 Cloud Run 커스텀 도메인 매핑을 지원하지 않아 프록시가 필요했다
* 배포처를 여러 번 옮기는 동안 코드는 그대로 (컨테이너 기술)

<!--
- 2026-08-22 전환. 한국에서 워밍업 1회 후 20회씩 잰 전체 응답 시간 중앙값: 서울 + Netlify 프록시 347.1ms, 도쿄 + 도메인 매핑 224.2ms(전환 직후).
- Cloud Run 커스텀 도메인 매핑은 Preview 기능. Google도 프로덕션 사용을 권장하지 않는다.
- Netlify 프록시가 응답에 적용하던 Brotli 압축이 없어져서 앱이 직접 gzip 으로 압축한다.
- 서울 서비스와 Netlify 프록시(proxy/_redirects 한 줄)는 롤백 경로로 남겨 둠.
- 거쳐 간 배포처: Back4app(URL 만료로 배포 삭제), Northflank(카드 필요), Netlify Functions(Go 런타임 2027.7 종료) → Cloud Run 서울 → Cloud Run 도쿄.
-->

---

### 조합 예시 2

```text
chain.benelog.net       Netlify DNS의 CNAME
  → Cloudflare Pages    _worker.js: SSR + 정적 자산
  → DoltHub HTTP API    요청 단위 HTTP, 커넥션 없음
```

* TypeScript + HTMX로 만든 [습관 기록 앱](https://github.com/benelog/habit-chain). 앱 서버 프로세스가 없다
* 카드 없음, 콜드스타트 없음, 유휴 정지 없음
* 대가: Workers 런타임 안에서만 동작 (임의의 Go 바이너리는 못 올린다)
* Workers 대신 Pages: 도메인 DNS가 Cloudflare에 없어도 CNAME으로 붙일 수 있다

<!--
- Worker 가 DoltHub SQL API 를 읽어 HTML 문자열을 돌려주고, HTMX 가 카드 하나씩 교체한다.
- Pages advanced mode: 빌드된 _worker.js 가 모든 요청을 먼저 받고, 처리하지 않는 경로는 env.ASSETS 로 넘긴다.
- DB 주소와 토큰은 사용자 설정에서 헤더로 받아서 배포물에 비밀값이 없다.
- 호출당 CPU 10ms 제약이 있지만 DoltHub 응답을 기다리는 시간은 CPU 시간에 포함되지 않는다.
-->

---

## Q&A
