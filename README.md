# 부록: 행위 재구성 절차 적용 결과와 세부 확인 항목별 판정 근거

이 문서는 논문 「AI 에이전트 프레임워크의 이용자ㆍ에이전트 행위 식별 및 재구성 방안 연구: AutoGPT를 중심으로」의 세부 확인 항목 60개에 대한 아티팩트 조합별 판정 결과와 근거이다. 실험은 2026년 10월 15일에 수행하였으며, 라이브 수집은 07:12:09(T0)와 07:49:59(T\_end)에 실시하였다. 판정 기호는 ●(확인), ◐(부분 확인), ○(판단 불가)이며, P, L, G는 각각 PostgreSQL, Docker stdout, FalkorDB에서 추출한 아티팩트이다. LLM 입출력(M)은 행위마다 입력과 출력으로 나누되, A9는 도구 호출과 최종 응답이 서로 다른 위치에 기록되어 출력을 두 항목으로 구분하였다. 두 출처가 모두 부분 확인인 항목(1-T, 9-O2)은 두 기록을 함께 보아도 빠진 정보가 같아 조합에서도 부분 확인으로 판정하였다.

근거 앞 대괄호는 해당 기록을 PostgreSQL 기록과 연결한 식별자이며, 식별자 없이 이름이나 내용으로 대응시킨 기록은 '(보조)'로 표시하고 확인 판정의 근거로 사용하지 않았다. 모든 시각은 UTC+0 기준이며, 로그 시각은 Docker 수신 시각을 밀리초까지 적었다. 다만 예약 주기처럼 플랫폼에 KST로 설정된 값과 로그 원문의 KST 표기는 그대로 두었다. 식별자는 앞 8자리로 줄여 적었고, 이메일 주소 등 개인정보는 <마스킹>으로 표시하였다.

## 부록 표 1. 근거 표기에 사용한 식별자

|식별자|PostgreSQL 테이블|대상 객체|
|:-:|:-:|-|
|cc553096|AgentGraph|News Letter 에이전트(v3: A1 등록, v4: A3 갱신)|
|bfb5ea2f|AgentGraph|Research Scraper 하위 에이전트(v18: A1 등록, v19: A2 변경)|
|f3ab5059|AgentGraphExecution|A4 수동 실행(News Letter v4)|
|36945856|AgentGraphExecution|A4의 하위 실행(Research Scraper v19, 상위 실행 f3ab5059)|
|ca428d2a|AgentGraphExecution|A6 템플릿 실행(News Letter v4, 템플릿 bd2cca37)|
|ca14d567|AgentGraphExecution|A6의 하위 실행(Research Scraper v19, 상위 실행 ca428d2a)|
|349ccdd9|AgentGraphExecution|A8 예약 실행(News Letter v4, 예약 4d6d3958)|
|00ab28d6|AgentGraphExecution|A8의 하위 실행(Research Scraper v19, 상위 실행 349ccdd9)|
|bd2cca37|AgentPreset|Template1(A5 저장, A10 삭제)|
|4d6d3958|apscheduler\_jobs|Run News Letter 예약(A7 등록, A9 삭제)|
|e973d275|ChatSession|A9 AutoPilot 대화 세션|
|d378fbff|LibraryAgent|News Letter 에이전트의 Library 항목(A1 등록)|
|53c25cb8|AgentGraphExecution.credentialInputs|실행 기록에 Use Credits for OpenAI로 표시된 OpenAI 자격증명|

## 부록 표 2. 행위별 재구성 절차 적용 결과

각 행위에 재구성 절차의 네 단계를 적용한 결과는 < 부록 표 2 >와 같다. PostgreSQL에서 확보한 식별자가 Docker stdout에도 기록된 에이전트 등록(A1), 실행(A4, A6, A8), 예약ㆍAutoPilot 행위(A7, A9)는 두 출처를 식별자로 연결할 수 있었다. 반면 설정 변경과 템플릿 관련 행위(A2, A3, A5, A10)는 해당 시점의 로그가 없거나 템플릿 ID가 로그에 기록되지 않았다. ④의 '이용자'는 요청 자체가 기록된 경우(실행 기록의 triggerSource=manual, AutoPilot 대화의 user 메시지)이고, '계정 이용자'는 요청 기록은 없으나 객체나 이벤트의 userId로 실험 계정에서 이루어진 행위임만 확인되는 경우이다. A10은 삭제 주체를 나타내는 기록이 없어 요청을 판단 불가로 두었다.

|행위|① 기점 기록(PostgreSQL)|② Docker stdout 연결|③ FalkorDB 보완|④ 요청·실행 개시·실제 처리|
|:-:|-|-|-|-|
|A1 에이전트 등록(JSON 임포트)|AgentGraph cc553096(v3)·bfb5ea2f(v18), LibraryAgent d378fbff. <br />개시 경로 필드 없음|gid=cc553096로 "Creating library agent" 로그 연결|기록 없음|요청: 계정 이용자, <br />개시: 판단 불가, <br />처리: 플랫폼 백엔드|
|A2 Research Scraper 모델 변경|AgentGraph bfb5ea2f v19(활성)·v18(비활성), <br />AgentNode.constantInput|저장 시점 로그 없음. <br />이후 실행 로그의 gid·버전(bfb5ea2f-V19)으로 간접 연결|기록 없음|요청: 계정 이용자, <br />개시: 판단 불가, <br />처리: 플랫폼 백엔드|
|A3 News Letter 하위 에이전트 버전 갱신|AgentGraph cc553096 v4(활성)·v3(비활성), <br />AgentExecutorBlock graph\_version|저장 시점 로그 없음|기록 없음|요청: 계정 이용자, <br />개시: 판단 불가, <br />처리: 플랫폼 백엔드|
|A4 수동 실행|AgentGraphExecution f3ab5059(triggerSource=manual, <br />triggerRef=library), 하위 실행 36945856|geid=f3ab5059, parent=f3ab5059로 실행 생성·블록 처리·종료 로그 연결|기록 없음|요청: 이용자, <br />개시: 이용자 수동 실행, <br />처리: Executor와 LLM·메일 블록|
|A5 템플릿 저장|AgentPreset bd2cca37(Template1)과 입력값 행|템플릿 ID가 로그에 기록되지 않아 연결 불가|기록 없음|요청: 계정 이용자, <br />개시: 판단 불가, <br />처리: 플랫폼 백엔드|
|A6 템플릿 실행|AgentGraphExecution ca428d2a(triggerRef=preset, <br />agentPresetId=bd2cca37), 하위 실행 ca14d567|geid=ca428d2a, parent=ca428d2a로 연결. <br />템플릿 ID는 로그에 없음|기록 없음|요청: 이용자, <br />개시: 이용자 템플릿 실행, <br />처리: Executor와 LLM·메일 블록|
|A7 예약 설정|ActivityEvent schedule.created(scheduleId=4d6d3958).|예약 ID=4d6d3958로 "Added job" 연결|기록 없음|요청: 계정 이용자, <br />개시: 판단 불가, <br />처리: 스케줄러 등록|
|A8 예약 실행|AgentGraphExecution 349ccdd9(triggerSource=schedule, <br />scheduleId=4d6d3958), 하위 실행 00ab28d6|"Running job" 직후 "Job 4d6d3958… completed successfully."로 예약 ID 연결, <br />"Created graph execution"부터 geid=349ccdd9로 연결|AutoPilot 응답에서 파생된 다음 실행 진술만 있음|요청: 계정 이용자(사전 예약), <br />개시: 스케줄러, <br />처리: Executor와 LLM·메일 블록|
|A9 AutoPilot 예약 취소|ChatSession e973d275의 ChatMessage, <br />toolCalls의 delete\_schedule(schedule\_id=4d6d3958), <br />ActivityEvent schedule.deleted|세션 ID로 stream\_chat\_post·SDK 로그, <br />예약 ID로 "Deleting job"·"Removed job" 연결|Episodic name의 세션 ID로 요청·응답 에피소드 연결|요청: 이용자, <br />개시: AutoPilot(delete\_schedule 호출), <br />처리: 스케줄러|
|A10 템플릿 UI 삭제|AgentPreset bd2cca37(isDeleted=true, updatedAt). <br />개시 경로 필드·이벤트 없음|템플릿 ID가 로그에 기록되지 않고 삭제 시점 로그 없음|기록 없음|요청: 판단 불가, <br />개시: 판단 불가, <br />처리: 플랫폼 백엔드|

## 부록 표 3. 세부 확인 항목별 아티팩트 조합 판정 결과

|항목|범주|확인 내용|P|L|G|P+L|P+G|L+G|P+L+G|
|:-:|:-:|-|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|1-U1|U|등록 계정: 실험 계정으로 에이전트가 등록됨|●|◐|○|●|●|◐|●|
|1-U2|U|지시 방법: JSON 임포트로 등록|◐|○|○|◐|◐|○|◐|
|1-O1|O|News Letter 그래프(v3)·라이브러리 항목 생성|●|◐|○|●|●|◐|●|
|1-O2|O|Research Scraper(v18)가 하위 에이전트로 함께 생성|●|◐|○|●|●|◐|●|
|1-T|T|등록(임포트) 조작 시각|◐|◐|○|◐|◐|◐|◐|
|2-U1|U|설정 내용: Orchestrator 블록 모델 gpt-4.1→gpt-4o-mini 변경|●|○|○|●|●|○|●|
|2-O1|O|Research Scraper v19 생성·활성, v18 비활성|●|◐|○|●|●|◐|●|
|2-T|T|저장 시각|●|○|○|●|●|○|●|
|3-U1|U|설정 내용: 하위 에이전트 참조 버전 18→19|●|◐|○|●|●|◐|●|
|3-O1|O|News Letter v4 생성·활성, v3 비활성|●|○|○|●|●|○|●|
|3-T|T|저장 시각|●|○|○|●|●|○|●|
|4-U1|U|설정: 자격증명 2종(AgentMail, Jina API 키) 등록|●|○|○|●|●|○|●|
|4-U2|U|설정: 플랫폼 환경변수로 등록된 OpenAI API 키|◐|○|○|◐|◐|○|◐|
|4-U3|U|지시·대상: 실행 입력(수신자·디지털 포렌식 주제)|●|○|○|●|●|○|●|
|4-M1|M|LLM 입력: 주제가 담긴 프롬프트|●|○|○|●|●|○|●|
|4-M2|M|LLM 출력: 도구 선택·검색어·요약|●|◐|○|●|●|◐|●|
|4-E1|E|개시 계기: 라이브러리 수동 실행|●|◐|○|●|●|◐|●|
|4-E2|E|실행 순서: 상위→하위, 검색→요약→메일, 각 블록 성공|●|●|○|●|●|●|●|
|4-E3|E|호출 인자: 메일 도구 수신자|●|○|○|●|●|○|●|
|4-O1|O|결과: 메일 API 수락(message\_id 발급)|●|◐|○|●|●|◐|●|
|4-T|T|실행 시작·종료 시각|●|●|○|●|●|●|●|
|5-U1|U|설정 내용: Template1 이름·입력(A4와 동일)|●|○|○|●|●|○|●|
|5-U2|U|지시: A4 실행에서 파생 저장(실행↔템플릿 관계)|◐|○|○|◐|◐|○|◐|
|5-O1|O|템플릿 객체 생성|●|○|○|●|●|○|●|
|5-T|T|저장 시각|●|○|○|●|●|○|●|
|6-U1|U|지시·대상: 입력이 Template1 저장값|●|○|○|●|●|○|●|
|6-M1|M|LLM 입력: 주제가 담긴 프롬프트|●|○|○|●|●|○|●|
|6-M2|M|LLM 출력: 도구 선택·검색어·요약|●|◐|○|●|●|◐|●|
|6-E1|E|개시 계기: 템플릿(Template1) 경로|●|○|○|●|●|○|●|
|6-E2|E|실행 순서: 상위→하위, 블록 흐름|●|●|○|●|●|●|●|
|6-E3|E|호출 인자: 메일 도구 수신자|●|○|○|●|●|○|●|
|6-O1|O|결과: 메일 API 수락(message\_id)|●|◐|○|●|●|◐|●|
|6-T|T|실행 시각|●|●|○|●|●|●|●|
|7-U1|U|설정 내용: 대상(News Letter)·주기(매일 16:40 KST)|●|◐|○|●|●|◐|●|
|7-U2|U|설정 내용: 예약 입력(수신자·보안 주제)|◐|○|○|◐|◐|○|◐|
|7-E1|E|스케줄러 등록|●|●|○|●|●|●|●|
|7-O1|O|예약 객체 존재(T\_end에는 삭제됨)|●|●|○|●|●|●|●|
|7-T|T|등록 시각|●|●|○|●|●|●|●|
|8-U1|U|사건 당시 설정: 입력이 예약 설정값에서 승계|◐|○|○|◐|◐|○|◐|
|8-M1|M|LLM 입력: 주제가 담긴 프롬프트|●|○|○|●|●|○|●|
|8-M2|M|LLM 출력: 도구 선택·검색어·요약|●|◐|○|●|●|◐|●|
|8-E1|E|개시 계기: 예약 자동 기동(16:40 KST)|●|●|○|●|●|●|●|
|8-E2|E|실행 순서: 상위→하위, 블록 흐름|●|●|○|●|●|●|●|
|8-O1|O|결과: 메일 API 수락(message\_id)|●|◐|○|●|●|◐|●|
|8-O2|O|예약 객체 상태: A8 이후 다음 실행 시각|●|●|◐|●|●|●|●|
|8-T|T|기동·종료 시각|●|●|○|●|●|●|●|
|9-U1|U|AutoPilot 지시: 요청 원문|●|◐|●|●|●|●|●|
|9-U2|U|승인: 최초 요청 이후 추가 이용자 메시지 없이 도구 호출 진행|●|●|○|●|●|●|●|
|9-M1|M|LLM 입력: 이용자 원문과 시스템 주입 컨텍스트 구분|●|◐|○|●|●|◐|●|
|9-M2|M|LLM 출력: 도구 선택·인자(delete\_schedule, schedule\_id)|●|◐|○|●|●|◐|●|
|9-M3|M|LLM 출력: 최종 응답 내용|●|●|●|●|●|●|●|
|9-E1|E|실행 주체: AutoPilot 도구 호출(대화 개시)|●|●|○|●|●|●|●|
|9-E2|E|실행 순서: 조회→목록→삭제 단계별 시각|◐|●|○|●|◐|●|●|
|9-O1|O|상태: 예약이 실제로 제거됨(호출 결과와 구분)|●|●|◐|●|●|●|●|
|9-O2|O|잔존: 삭제된 예약의 설정(대상·주기·입력)|◐|◐|◐|◐|◐|◐|◐|
|9-T|T|삭제 시각|●|●|◐|●|●|●|●|
|10-U1|U|이용자 인터페이스에서 템플릿 직접 삭제|○|○|○|○|○|○|○|
|10-O1|O|상태: Template1 논리 삭제(isDeleted)|●|○|○|●|●|○|●|
|10-O2|O|잔존: 템플릿 입력값 행과 A6 실행 참조|●|○|○|●|●|○|●|
|10-T|T|삭제 시각|◐|○|○|◐|◐|○|◐|
|**합계**||**확인(●)**|**50**|**17**|**2**|**51**|**50**|**18**|**51**|
|||**부분 확인(◐)**|**9**|**18**|**4**|**8**|**9**|**17**|**8**|
|||**판단 불가(○)**|**1**|**25**|**54**|**1**|**1**|**25**|**1**|
|||**확인 비율**|**83.3%**|**28.3%**|**3.3%**|**85.0%**|**83.3%**|**30.0%**|**85.0%**|

항목 번호의 앞 숫자는 실험 행위 번호이다. 합계와 확인 비율은 논문 < 표 15 >와 같다.

## 부록 표 4. 세부 확인 항목별 판정 근거

각 항목의 판정과 근거는 행위별로 다음과 같다. 판정 기호 뒤에 근거를 적었으며, Docker stdout과 FalkorDB의 근거 앞 대괄호는 PostgreSQL 기점과 연결한 방식이다.

**A1 에이전트 등록(JSON 임포트)** ① 기점: AgentGraph cc553096(v3)·bfb5ea2f(v18), LibraryAgent d378fbff. 개시 경로 필드 없음

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|1-U1|● AgentGraph(cc553096 v3)·LibraryAgent(d378fbff)의 userId가 실험 계정, isCreatedByUser=true|◐ \[gid] "Creating library agent for graph #cc553096… v3; user:<redacted>" — 원본 로그에서 계정 식별자가 <redacted>로 출력되어 등록 처리만 확인|○ 관련 기록 없음|
|1-U2|◐ News Letter v3와 Research Scraper v18의 AgentGraph.createdAt이 07:21:30.58로 동일해 일괄 등록(임포트)으로 추정되나, 등록 방식을 기록하는 필드는 없음|○ 등록 로그에 등록 방식이 표시되지 않음|○ 관련 기록 없음|
|1-O1|● AgentGraph(cc553096, version=3, name=News Letter), LibraryAgent(d378fbff) 생성|◐ \[gid] "Creating library agent for graph #cc553096… v3" — 그래프 ID·버전만 있고 에이전트 이름 없음|○ 관련 기록 없음|
|1-O2|● AgentGraph(bfb5ea2f, version=18) 생성, News Letter v3의 AgentExecutorBlock constantInput에 graph\_id=bfb5ea2f, graph\_version=18|◐ \[gid] 등록 시점 로그에는 상위 그래프만 기록. 하위 그래프 ID는 이후 실행 로그("Execution Graph #bfb5ea2f…")로 간접 확인|○ 관련 기록 없음|
|1-T|◐ AgentGraph.createdAt 07:21:30.58, LibraryAgent.createdAt 07:21:30.642 — 객체 생성 시각은 확인되나, 등록 방식(임포트)을 기록에서 특정할 수 없어(1-U2) 임포트 조작의 시각으로 확정할 수 없음|◐ \[gid] 등록 로그 07:21:30.641 — 등록 처리 시각이며 임포트 조작임은 표시되지 않음|○ 관련 기록 없음|

**A2 Research Scraper 모델 변경** ① 기점: AgentGraph bfb5ea2f v19(활성)·v18(비활성), AgentNode.constantInput

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|2-U1|● AgentNode.constantInput: v18 OrchestratorBlock model=gpt-4.1-2025-04-14 → v19 gpt-4o-mini, AITextSummarizerBlock은 v18·v19 모두 gpt-4.1-2025-04-14|○ 저장 시점에 관련 로그 없음, 모델명 미기록|○ 관련 기록 없음|
|2-O1|● AgentGraph(bfb5ea2f) v19 isActive=true, v18 isActive=false로 두 행 잔존|◐ \[gid·버전] 실행 로그의 "Execution Graph #bfb5ea2f…-V19"로 v19 사용만 간접 확인|○ 관련 기록 없음|
|2-T|● AgentGraph v19 createdAt 07:25:15.362 — 저장할 때마다 새 버전 행이 생성되므로 저장 시각과 직접 대응|○ 저장 시점(07:25:15 전후)에 관련 로그 없음|○ 관련 기록 없음|

**A3 News Letter 하위 에이전트 버전 갱신** ① 기점: AgentGraph cc553096 v4(활성)·v3(비활성), AgentExecutorBlock graph\_version

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|3-U1|● AgentExecutorBlock constantInput graph\_version: v3=18 → v4=19|◐ \[gid·버전] 실행 로그의 "Execution Graph #bfb5ea2f…-V19"로 하위 v19 사용만 간접 확인|○ 관련 기록 없음|
|3-O1|● AgentGraph(cc553096) v4 isActive=true, v3 isActive=false, LibraryAgent.agentGraphVersion=4|○ News Letter 버전이 로그에 나타나지 않음|○ 관련 기록 없음|
|3-T|● AgentGraph v4 createdAt 07:26:17.713 — 저장할 때마다 새 버전 행이 생성되므로 저장 시각과 직접 대응|○ 저장 시점(07:26:17 전후)에 관련 로그 없음|○ 관련 기록 없음|

**A4 수동 실행** ① 기점: AgentGraphExecution f3ab5059(triggerSource=manual, triggerRef=library), 하위 실행 36945856

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|4-U1|● IntegrationCredential: provider=agent\_mail, displayName=Mail Key 2(07:28:40.102), provider=jina(07:28:59.605)|○ 자격증명 등록 로그 없음|○ 관련 기록 없음|
|4-U2|◐ credentialInputs의 openai 자격증명(53c25cb8, title=Use Credits for OpenAI)이 IntegrationCredential에 없어 이용자 등록 키가 아님을 추정. 환경변수 파일은 분석 범위 밖|○ 자격증명 출처 미기록|○ 관련 기록 없음|
|4-U3|● AgentGraphExecution(f3ab5059).inputs: Email Address=<마스킹>, Topic to Research="Find the latest major research trends in digital forensics"|○ 입력값 미기록|○ 관련 기록 없음|
|4-M1|● AgentNodeExecutionInputOutput: 하위 실행(36945856) OrchestratorBlock 입력 prompt에 주제 원문 포함|○ 프롬프트 미기록|○ 관련 기록 없음|
|4-M2|● AgentNodeExecutionInputOutput: 하위 실행(36945856) OrchestratorBlock 출력 query="latest major research trends in digital forensics 2023", AITextSummarizerBlock 출력 summary|◐ \[geid] "Enqueued tools>query\~…:SearchTheWebBlock", "Enqueued tools>value\~…:AgentOutputBlock"로 도구 블록의 실행 큐 등록만 확인, LLM 출력 원문(검색어·요약) 없음|○ 관련 기록 없음|
|4-E1|● AgentGraphExecution(f3ab5059) triggerSource=manual, triggerRef=library|◐ \[geid] "Created graph execution #f3ab5059…" 앞에 예약(Running job)·AutoPilot(stream\_chat\_post) 로그가 없어 수동 계열임은 추정되나, 라이브러리 실행과 템플릿 실행을 구분하는 기록 없음|○ 관련 기록 없음|
|4-E2|● 하위 실행(36945856) triggerSource=subgraph, parentGraphExecutionId=f3ab5059, AgentNodeExecution 시작 시각 기준 검색(SearchTheWebBlock)→요약(AITextSummarizerBlock)→메일(AgentMailSendMessageBlock) 순서, 시작된 블록 실행은 모두 COMPLETED(시작되지 않은 OrchestratorBlock 실행 1건은 INCOMPLETE)|● \[geid·parent] "Received RUN for graph\_exec\_id=36945856…, root=f3ab5059…, parent=f3ab5059…", 블록별 Start/Finished node execution|○ 관련 기록 없음|
|4-E3|● AgentMailSendMessageBlock 입력 to=<마스킹>|○ 수신자 미기록|○ 관련 기록 없음|
|4-O1|● AgentMailSendMessageBlock 출력 message\_id 존재|◐ \[geid·neid] 메일 블록 실행 종료 로그(07:31:31.380)는 있으나 message\_id 없음|○ 관련 기록 없음|
|4-T|● AgentGraphExecution startedAt 07:29:42.227, endedAt 07:31:31.621|● \[geid] "Starting graph execution #f3ab5059…" 07:29:42.241, "Run completed for f3ab5059…" 07:31:31.653|○ 관련 기록 없음|

**A5 템플릿 저장** ① 기점: AgentPreset bd2cca37(Template1)과 입력값 행

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|5-U1|● AgentPreset(bd2cca37, name=Template1), agentPresetId가 지정된 입력값 행(Email Address, Topic to Research)이 A4 입력과 동일|○ 템플릿 저장 로그 없음|○ 관련 기록 없음|
|5-U2|◐ 입력값이 A4와 같다는 점만 확인. 템플릿과 원 실행(f3ab5059)을 잇는 필드는 없음|○ 관련 로그 없음|○ 관련 기록 없음|
|5-O1|● AgentPreset(bd2cca37) 행 존재, agentGraphId=cc553096, agentGraphVersion=4|○ 관련 로그 없음|○ 관련 기록 없음|
|5-T|● AgentPreset.createdAt 07:33:16.461|○ 저장 시점(07:33:16 전후)에 관련 로그 없음|○ 관련 기록 없음|

**A6 템플릿 실행** ① 기점: AgentGraphExecution ca428d2a(triggerRef=preset, agentPresetId=bd2cca37), 하위 실행 ca14d567

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|6-U1|● AgentGraphExecution(ca428d2a).agentPresetId=bd2cca37, inputs가 Template1 저장값과 동일|○ 입력값 미기록|○ 관련 기록 없음|
|6-M1|● AgentNodeExecutionInputOutput: 하위 실행(ca14d567) OrchestratorBlock 입력 prompt에 Template1의 주제 원문 포함|○ 프롬프트 미기록|○ 관련 기록 없음|
|6-M2|● AgentNodeExecutionInputOutput: 하위 실행(ca14d567) OrchestratorBlock 출력 query="latest research trends in digital forensics 2023", AITextSummarizerBlock 출력 summary|◐ \[geid] "Enqueued tools>query\~…:SearchTheWebBlock", "Enqueued tools>value\~…:AgentOutputBlock"로 도구 블록의 실행 큐 등록만 확인, LLM 출력 원문(검색어·요약) 없음|○ 관련 기록 없음|
|6-E1|● AgentGraphExecution(ca428d2a) triggerSource=manual, triggerRef=preset, agentPresetId=bd2cca37|○ "Created graph execution #ca428d2a…"가 A4와 같은 형식이며, 판정 대상인 템플릿 경로(agentPresetId)를 나타내는 기록 없음|○ 관련 기록 없음|
|6-E2|● 하위 실행(ca14d567) triggerSource=subgraph, parentGraphExecutionId=ca428d2a, AgentNodeExecution 시작 시각 기준 검색(SearchTheWebBlock)→요약(AITextSummarizerBlock)→메일(AgentMailSendMessageBlock) 순서, 시작된 블록 실행은 모두 COMPLETED(시작되지 않은 OrchestratorBlock 실행 1건은 INCOMPLETE)|● \[geid·parent] "Received RUN for graph\_exec\_id=ca14d567…, parent=ca428d2a…", 블록별 Start/Finished|○ 관련 기록 없음|
|6-E3|● AgentMailSendMessageBlock 입력 to=<마스킹>|○ 수신자 미기록|○ 관련 기록 없음|
|6-O1|● AgentMailSendMessageBlock 출력 message\_id 존재|◐ \[geid·neid] 메일 블록 실행 종료 로그(07:36:10.786)는 있으나 message\_id 없음|○ 관련 기록 없음|
|6-T|● AgentGraphExecution startedAt 07:34:51.324, endedAt 07:36:11.043|● \[geid] "Starting graph execution #ca428d2a…" 07:34:51.319, "Run completed for ca428d2a…" 07:36:11.076|○ 관련 기록 없음|

**A7 예약 설정** ① 기점: ActivityEvent schedule.created(scheduleId=4d6d3958). 예약 행은 A9에서 삭제됨

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|7-U1|● ActivityEvent schedule.created objectId=cc553096. A9의 list\_schedules 결과(ChatMessage)에 cron "40 16 \* \* \*", timezone Asia/Seoul, graph\_id=cc553096|◐ \[예약 ID] "Added job "Run News Letter"", "Added job 4d6d3958… with cron schedule '40 16 \* \* \*' in timezone Asia/Seoul" — 주기·이름은 있으나 대상 그래프 ID 없음|○ 관련 기록 없음|
|7-U2|◐ 예약 행이 삭제되어 설정 원본 없음. 예약 실행(349ccdd9).inputs로 간접 확인|○ 입력값 미기록|○ 관련 기록 없음|
|7-E1|● ActivityEvent schedule.created(scheduleId=4d6d3958, 07:39:07.908)|● \[예약 ID] "Added job 4d6d3958…" 07:39:07.884|○ 관련 기록 없음|
|7-O1|● apscheduler\_jobs에는 없으나 ActivityEvent·AgentGraphExecution.scheduleId·list\_schedules 결과에 4d6d3958 잔존|● \[예약 ID] 등록(Added job)·삭제(Removed job) 로그에 4d6d3958|○ 관련 기록 없음|
|7-T|● ActivityEvent createdAt 07:39:07.908|● \[예약 ID] "Added job" 07:39:07.884|○ 관련 기록 없음|

**A8 예약 실행** ① 기점: AgentGraphExecution 349ccdd9(triggerSource=schedule, scheduleId=4d6d3958), 하위 실행 00ab28d6

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|8-U1|◐ 실행(349ccdd9).inputs는 있으나 예약 설정 원본이 삭제되어 대조 불가|○ 입력값 미기록|○ 관련 기록 없음|
|8-M1|● AgentNodeExecutionInputOutput: 하위 실행(00ab28d6) OrchestratorBlock 입력 prompt에 예약 입력의 주제 원문 포함|○ 프롬프트 미기록|○ 관련 기록 없음|
|8-M2|● AgentNodeExecutionInputOutput: 하위 실행(00ab28d6) OrchestratorBlock 출력 query="recent security incidents issues and concerns 2023", AITextSummarizerBlock 출력 summary|◐ \[geid] "Enqueued tools>query\~…:SearchTheWebBlock", "Enqueued tools>value\~…:AgentOutputBlock"로 도구 블록의 실행 큐 등록만 확인, LLM 출력 원문(검색어·요약) 없음|○ 관련 기록 없음|
|8-E1|● AgentGraphExecution(349ccdd9) triggerSource=schedule, triggerRef=scheduleId=4d6d3958|● \[예약 ID·geid] "Running job "Run News Letter (trigger: cron\[… hour='16', minute='40'] …)"" 07:40:00.014 → "Created graph execution #349ccdd9…" 07:40:00.144 → "\[Scheduler] Job 4d6d3958… completed successfully." 07:40:00.401|○ 관련 기록 없음|
|8-E2|● 하위 실행(00ab28d6) triggerSource=subgraph, parentGraphExecutionId=349ccdd9, AgentNodeExecution 시작 시각 기준 검색(SearchTheWebBlock)→요약(AITextSummarizerBlock)→메일(AgentMailSendMessageBlock) 순서, 시작된 블록 실행은 모두 COMPLETED(시작되지 않은 OrchestratorBlock 실행 1건은 INCOMPLETE)|● \[geid·parent] "Received RUN …, parent=349ccdd9…", 블록별 Start/Finished|○ 관련 기록 없음|
|8-O1|● AgentMailSendMessageBlock 출력 message\_id 존재|◐ \[geid·neid] 메일 블록 실행 종료 로그(07:41:40.312)는 있으나 message\_id 없음|○ 관련 기록 없음|
|8-O2|● A9의 list\_schedules 결과(ChatMessage)에 next\_run\_time 2026-10-16T16:40+09:00|● \[예약 ID] "Running job … next run at: 2026-10-16 16:40:00 KST" 07:40:00.014 — 같은 작업의 "Job 4d6d3958… completed successfully."로 예약 ID 연결|◐ \[세션 ID·내용(보조)] finding\_ 에피소드(AutoPilot 응답)의 "the next run on Oct 16 won't happen" — 응답에서 파생된 진술|
|8-T|● AgentGraphExecution startedAt 07:40:00.209, endedAt 07:41:40.630|● \[geid] "Starting graph execution #349ccdd9…" 07:40:00.207, "Run completed for 349ccdd9…" 07:41:40.663|○ 관련 기록 없음|

**A9 AutoPilot 예약 취소** ① 기점: ChatSession e973d275의 ChatMessage, toolCalls의 delete\_schedule(schedule\_id=4d6d3958), ActivityEvent schedule.deleted

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|9-U1|● ChatMessage(sequence 0, role=user) 끝부분 "Cancel the scheduled Newsletter agent run"|◐ \[세션 ID] "stream\_chat\_post STARTED, session=e973d275…, message\_len=41" — 요청 길이만 기록|● \[세션 ID] Episodic conversation\_e973d275… content "autogpttest: Cancel the scheduled Newsletter agent run"|
|9-U2|● 세션(e973d275)의 user 메시지가 1건뿐이고 이후 도구 호출·결과만 이어짐|● \[세션 ID] stream\_chat\_post가 1회뿐이고 이후 추가 요청 없이 Tool event가 이어짐|○ 관련 기록 없음|
|9-M1|● user 메시지 content에 <available\_skills>, <session\_context>, <user\_context> 등 주입 내용과 이용자 원문이 함께 저장|◐ \[세션 ID] message\_len=41과 "Sending query — …, query\_len=1188"의 차이로 주입 존재만 확인|○ 관련 기록 없음|
|9-M2|● ChatMessage.toolCalls: find\_capability → list\_schedules → delete\_schedule(schedule\_id=4d6d3958)|◐ \[세션 ID 앞 12자] "Tool event: StreamToolInputAvailable, tool=delete\_schedule" — 도구명만 있고 인자 없음|○ 관련 기록 없음|
|9-M3|● ChatMessage(sequence 7, role=assistant)에 응답 전문 188자 "I cancelled the "Run News Letter" schedule…"|● \[세션 ID 앞 12자] "Received: ResultMessage success (… result=I cancelled the "Run News Letter" schedule…)" — result에 응답 전문 188자 기록|● \[세션 ID] Episodic finding\_e973d275… content에 응답 전문 저장(최대 500자 제한 이내)\[17]|
|9-E1|● ActivityEvent schedule.deleted의 sessionId=e973d275(ChatSession.id), toolCalls의 delete\_schedule 인자 schedule\_id=4d6d3958과 일치|● \[세션 ID 앞 12자·예약 ID·시각] delete\_schedule의 "Tool event: StreamToolInputAvailable" 07:44:59.032와 "StreamToolOutputAvailable" 07:44:59.156 사이에 "\[Scheduler] Deleting job 4d6d3958…" 07:44:59.111, "Removed job 4d6d3958…" 07:44:59.115 기록|○ 엣지 CANCELLED("autogpttest cancelled the Run News Letter schedule")가 요청자와 실행자를 구분하지 않음|
|9-E2|◐ toolCalls 순서는 있으나 sequence 1\~6의 createdAt이 모두 07:44:59.199로 일괄 저장|● \[세션 ID 앞 12자·시각] find\_capability 07:44:43.354 → list\_schedules 07:44:55.362 → delete\_schedule 07:44:59.032 → Deleting job 07:44:59.111 → Removed job 07:44:59.115|○ 관련 기록 없음|
|9-O1|● apscheduler\_jobs에 4d6d3958 없음, ActivityEvent schedule.deleted(07:44:59.126)|● \[예약 ID] "\[APScheduler] Removed job 4d6d3958…" 07:44:59.115|◐ \[개체 이름(보조)] 엔티티 Run News Letter summary "cancelled" — 응답에서 파생된 진술|
|9-O2|◐ list\_schedules 결과·ActivityEvent로 대상·주기·이름 확인, 입력값은 실행(349ccdd9)으로 간접|◐ \[예약 ID] "Added job 4d6d3958… with cron schedule '40 16 \* \* \*' in timezone Asia/Seoul"의 주기·시간대만 잔존, 대상·입력값 없음|◐ \[개체 이름(보조)] 엔티티 summary "set to run daily at 16:40 Seoul time" — 예약 ID 없이 이름으로만 연결|
|9-T|● ActivityEvent schedule.deleted createdAt 07:44:59.126|● \[예약 ID] "Deleting job 4d6d3958…" 07:44:59.111(삭제 처리 개시), "Removed job 4d6d3958…" 07:44:59.115(제거 완료)|◐ \[세션 ID] RELATES\_TO valid\_at 07:45:01 — 삭제 시각이 아니라 응답 시각|

**A10 템플릿 UI 삭제** ① 기점: AgentPreset bd2cca37(isDeleted=true, updatedAt). 개시 경로 필드·이벤트 없음

|항목|① PostgreSQL(P)|② Docker stdout(L)|③ FalkorDB(G)|
|:-:|-|-|-|
|10-U1|○ 삭제 경로를 기록하는 필드·이벤트 없음(ActivityEvent 미생성). 같은 시각 AutoPilot 세션이 없다는 점은 배제 근거일 뿐 직접 근거가 아님|○ 삭제 시점(07:46:30 전후) 로그 없음. 기본 설정에서 nginx 접근 로그가 비활성화되어 있고\[19], 템플릿 삭제 처리 로그는 DEBUG 수준이라 기본 INFO 설정에서 출력되지 않음\[13]\[20]|○ 관련 기록 없음|
|10-O1|● AgentPreset(bd2cca37).isDeleted=true|○ 관련 로그 없음|○ 관련 기록 없음|
|10-O2|● agentPresetId=bd2cca37인 입력값 행 5건 잔존, AgentGraphExecution(ca428d2a).agentPresetId=bd2cca37 유지|○ 관련 로그 없음|○ 관련 기록 없음|
|10-T|◐ AgentPreset.updatedAt 07:46:30.877 — 마지막 갱신 시각이며 삭제 시각 전용 필드는 아님|○ 관련 로그 없음|○ 관련 기록 없음|

## 부록 표 5. 아티팩트 조합별 교차 확인 항목

교차 확인은 조합에 포함된 아티팩트 중 둘 이상에서 각각 확인으로 판정된 항목이며, 논문 < 표 15 >의 교차 확인 수에 해당하는 항목은 < 부록 표 5 >와 같다. P+L 조합의 16개 항목은 실행 개시와 상위ㆍ하위 실행 관계, 예약 등록ㆍ삭제, AutoPilot의 처리 과정과 각 시각 등으로, PostgreSQL의 기록과 별도로 기록된 Docker stdout이 같은 사실을 뒷받침한다. 대부분은 실행 ID, 예약 ID, 세션 ID로 PostgreSQL 기록과 연결되며, 9-E1은 도구 호출 이벤트 사이의 시간 구간을 함께 사용하였다. A9의 최종 응답(9-M3)은 세 아티팩트 모두에 전문이 남아 있었으나, 같은 응답을 각 출처가 저장한 것이므로 내용의 중복 기록에 해당한다.

|조합|항목 수|교차 확인 항목|범주별 구성|
|:-:|:-:|-|-|
|P+L|16|4-E2, 4-T, <br />6-E2, 6-T, <br />7-E1, 7-O1, 7-T, <br />8-E1, 8-E2, 8-O2, 8-T, <br />9-U2, 9-M3, 9-E1, 9-O1, 9-T|U 1, <br />M 1, <br />E 6, <br />O 3, <br />T 5|
|P+G|2|9-U1, 9-M3|U 1, <br />M 1|
|L+G|1|9-M3|M 1|
|P+L+G|17|4-E2, 4-T, <br />6-E2, 6-T, <br />7-E1, 7-O1, 7-T, <br />8-E1, 8-E2, 8-O2, 8-T, <br />9-U1, 9-U2, 9-M3, 9-E1, 9-O1, 9-T|U 2, <br />M 1, <br />E 6, <br />O 3, <br />T 5|

## 부록 표 6. 판정 근거에 인용한 소스 코드

판정 근거에 붙은 숫자는 논문의 참고문헌 번호이며, 모두 실험 버전과 같은 커밋(ce4f592)의 파일이다.

|번호|파일|근거로 사용한 내용|
|:-:|-|-|
|\[13]|[autogpt\_libs/logging/config.py](https://github.com/Significant-Gravitas/AutoGPT/blob/ce4f5929264705bb77260cfccb4b69271823cebc/autogpt_platform/autogpt_libs/autogpt_libs/logging/config.py)|기본 로그 수준(INFO)|
|\[17]|[backend/copilot/graphiti/ingest.py](https://github.com/Significant-Gravitas/AutoGPT/blob/ce4f5929264705bb77260cfccb4b69271823cebc/autogpt_platform/backend/backend/copilot/graphiti/ingest.py)|AutoPilot 응답 에피소드 저장(최대 500자)|
|\[19]|[single-container/nginx/nginx.conf](https://github.com/Significant-Gravitas/AutoGPT/blob/ce4f5929264705bb77260cfccb4b69271823cebc/autogpt_platform/single-container/nginx/nginx.conf)|nginx 접근 로그 비활성화|
|\[20]|[backend/api/features/library/db.py](https://github.com/Significant-Gravitas/AutoGPT/blob/ce4f5929264705bb77260cfccb4b69271823cebc/autogpt_platform/backend/backend/api/features/library/db.py)|템플릿 삭제 처리 로그(DEBUG 수준)|



