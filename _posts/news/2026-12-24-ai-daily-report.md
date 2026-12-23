---
title: "AI 데일리 리포트 — 2026-12-24"
date: "2026-12-24 06:00:58 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-24/
---

검수 기준: 2026-12-24 06:11 KST

## 30초 브리핑

- OpenAI는 금융기관용 ChatGPT에 기업 선별·금융 검색과 데이터 연계를 보강했습니다.<a href="#source-1">[1]</a> 개인용 ChatGPT 전체에 열린 기능은 아닙니다.<a href="#source-1">[1]</a>
- OpenAI는 추론이 포함된 모든 내부 연구 작업에 승인된 안전성 근거를 요구한다고 공개했습니다.<a href="#source-2">[2]</a>
- 국내에서는 내년 AI 신약개발·정밀의료 관련 신규 사업에 420억 원을 투입한다는 시행계획이 발표됐습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

## 오늘의 주요 AI 뉴스

### 금융기관용 ChatGPT, 검색부터 Office 작업 연결까지 보강

**OpenAI는 12월 22일 ChatGPT for Financial Services를 업데이트하고 기업 선별 도구와 금융 데이터·검색 기능을 확대했다고 발표했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** <span id="def-company-screeners">이번 업데이트의 Company Screeners는 투자 조건에 맞는 기업 후보를 추리고 근거 공시와 함께 분석할 수 있는 기능입니다.</span><a href="#source-1">[1]</a> LSEG의 시장 예상치와 Grata의 비상장기업 데이터도 추가했습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** Excel·Word·PowerPoint 추가 기능에서 대화 이력 등을 공유하도록 해, 검색 결과를 문서·분석 작업으로 이어가는 데 초점을 맞췄다는 의미가 있습니다.<a href="#source-1">[1]</a>

금융기관 대상 서비스이며, 기존 Enterprise 고객도 계정 담당자를 통해 접근을 요청해야 합니다.<a href="#source-1">[1]</a> 회사가 제시한 성능·비용 비교는 내부 평가이므로 일반 업무의 절감률로 옮기지 않았습니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://openai.com/index/chatgpt-financial-services-updates">OpenAI · 금융기관용 ChatGPT 업데이트</a><br><span class="source-published">게시: 2026-12-22 · 시각 미공개</span></p>

### OpenAI, 연구 실행 승인과 중단 조건을 담은 안전 절차 공개

**OpenAI는 12월 22일 모든 추론 포함 내부 연구 작업이 승인된 안전성 검토의 적용 범위 안에 있어야 하며, 중앙 관리 시스템이 이를 강제한다고 설명했습니다.**<a href="#source-2">[2]</a>

<span id="def-safety-case">안전성 입증서(safety case)는 특정 작업의 위험을 관리할 수 있다는 주장을 평가·보안·감시 근거와 연결해 검토받는 문서입니다.</span><a href="#source-2">[2]</a>

- **달라진 점:** 최근 비공개 모델 훈련에 사용한 입증서의 일부를 가린 공개본을 소개하고, 실행 전 검토와 실행 중 중단 기준을 설명했습니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 안전 목표를 선언하는 데서 그치지 않고 승인 범위와 작동 중인 감시를 연구 실행 조건으로 연결했다는 의미가 있습니다.<a href="#source-2">[2]</a> 공개된 사례에서는 최상위 경보가 해결되지 않으면 승인된 검토자의 계속 허용 판단이 없는 한 30분 안에 출력을 멈추도록 했습니다.<a href="#source-2">[2]</a>

절차의 현재 운영 상태를 공개한 소식이며, 모든 규칙이 12월 22일 처음 도입됐다는 뜻은 아닙니다.<a href="#source-2">[2]</a> 공개본에서 민감한 기술 세부사항과 일부 근거 링크가 제거돼 외부에서 전체 안전성을 재검증한 것은 아닙니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://openai.com/index/openai-safety-cases-update">OpenAI · 안전성 입증서 운영 공개</a><br><span class="source-published">게시: 2026-12-22 · 시각 미공개</span></p>

### DeepMind, 에이전트 행동 직전의 보안 감독을 단계적으로 적용

**Google DeepMind는 12월 21일 공개한 보안 감독 체계를 Antigravity의 자동 판단 모드와 Gemini 앱의 코드 실행에 초기 적용하기 시작했다고 밝혔습니다.**<a href="#source-5">[5]</a> 이번 보고서에서 뒤늦게 확인한 발표입니다.

- **달라진 점:** <span id="def-security-oversight">이번 발표의 보안 감독 에이전트는 명령 실행·웹 접근 같은 실제 행동 전에 코드 기반 규칙, 보안 도구와 선택적 AI 판단을 결합해 허용·승인 요청·차단을 결정하는 방어 계층입니다.</span><a href="#source-5">[5]</a>
- **왜 중요한지:** <span id="def-prompt-injection">프롬프트 인젝션은 웹페이지·문서 등에 숨긴 지시로 에이전트가 본래 권한을 악용하게 유도하는 공격입니다.</span><a href="#source-5">[5]</a> 답변 문구뿐 아니라 실제 실행을 살핀다는 점이 핵심입니다.<a href="#source-5">[5]</a>

내부 사용과 일부 외부 제품의 점진적 적용을 구분해야 합니다. 모든 사용자에게 적용됐다고 확인한 것은 아니며, 공격 감소 수치는 회사가 보고한 평가 결과입니다.<a href="#source-5">[5]</a>

<p class="news-source"><a href="https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents">Google DeepMind · 실행 전 보안 감독</a><br><span class="source-published">게시: 2026-12-21 23:00 KST</span><br><span class="source-modified">수정: 2026-12-22 23:02 KST</span></p>

### 국내 AI 신약개발·정밀의료, 내년 연구거점과 예산 구체화

**인공지능신문·조선비즈 보도에 따르면 과기정통부는 12월 23일 내년 바이오·의료기술개발 시행계획을 확정하고, AI 신약개발·정밀의료 관련 신규 사업에 420억 원을 투입한다고 밝혔습니다.**<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

- **달라진 점:** AI 바이오 연구거점 2곳을 추가하고, AI의 후보물질 설계와 로봇 실험을 연결하는 연구체계 등을 추진합니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a> <span id="def-lab-loop">AI-실험 순환체계(Lab-in-the-Loop)는 AI가 설계하고 로봇이 실험한 결과를 다시 AI가 학습하는 반복 연구 방식입니다.</span><a href="#source-3">[3]</a>
- **왜 중요한지:** 분석 모델 개발뿐 아니라 실험 결과를 다음 설계에 반영하는 연구 기반에 예산을 배정했다는 의미가 있습니다.<a href="#source-3">[3]</a> 전체 바이오·의료 R&D 8,736억 원을 모두 AI 신약 예산으로 읽으면 안 됩니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

내년 사업 계획이며 연구 성과나 집행 완료를 뜻하지 않습니다.<a href="#source-3">[3]</a> 정부 원문은 확보하지 못해 두 매체의 동일 정부 발표 보도를 대조했으며, 독립적인 효과 검증은 아닙니다. 조선비즈는 본문 입력시각과 게시 메타데이터가 달라 최초 게시시각을 확정하지 않았습니다.<a href="#source-4">[4]</a>

<p class="news-source"><a href="https://www.aitimes.kr/news/articleView.html?idxno=43392">인공지능신문 · AI 신약·정밀의료 시행계획</a><br><span class="source-published">게시: 2026-12-23 13:36 KST</span></p>
<p class="news-source"><a href="https://biz.chosun.com/science-chosun/science/2026/12/23/MRXZZBM22NDV5CKCL6PK2I4HCQ">조선비즈 · 바이오·의료 R&amp;D 시행계획</a><br><span class="source-published">게시: 2026-12-23 · 시각 확인 필요（본문·메타데이터 상충）</span><br><span class="source-modified">수정: 2026-12-23 12:00 KST</span></p>

## 기타 뉴스

- **Mistral, 과학 연구 전담 조직 Discovery 공개:** 12월 22일 과학자·AI 연구자·엔지니어가 함께 연구하고 개방형 모델·도구 개발에 결과를 반영하는 조직을 발표했습니다.<a href="#source-6">[6]</a> 이미 수개월 운영 중이던 조직의 공개이며, 이날 모델을 새로 출시한 소식과는 구분합니다.<a href="#source-6">[6]</a>

  <p class="news-source"><a href="https://mistral.ai/news/mistral-discovery">Mistral · 과학 연구 조직 Discovery</a><br><span class="source-published">게시: 2026-12-22 21:00 KST</span><br><span class="source-modified">수정: 2026-12-24 02:17 KST</span></p>

- **GPT-Ada, 수정 가능한 3D 애니메이션 제작 사례 공개:** OpenAI는 등장인물·배경·카메라 요소를 따로 수정하는 제작 사례를 추가 공개했습니다.<a href="#source-7">[7]</a> Voyager를 통한 일부 조직 대상 미리보기이며 일반 공개 출시가 아닙니다.<a href="#source-7">[7]</a> 공식 News 목록의 발표일은 12월 23일이지만, 개별 페이지의 최초 게시일은 확인하지 못했습니다.<a href="#source-8">[8]</a>

  <p class="news-source"><a href="https://openai.com/index/animating-worlds">OpenAI · 수정 가능한 애니메이션 사례</a><br><span class="source-published">게시: 확인 필요 · 공식 News 발표일: 2026-12-23 · 시각 미공개</span></p>

- **Anthropic, AI 연구 14일 대기기간의 첫 시범 결과 공개:** 12월 21일 첫 운영 경험과 내부 정책의 공개본을 소개했습니다.<a href="#source-9">[9]</a> <span id="def-waiting-period">이번 시범 정책의 14일 대기기간은 새 모델을 안전 연구에는 쓰되 후속 모델의 능력 향상 연구에는 14일 동안 사용하지 않는 제한입니다.</span><a href="#source-9">[9]</a> 법적 의무가 아닌 회사 자체 시험이며, 안전성 개선을 독립 검증한 결과는 아닙니다.<a href="#source-9">[9]</a>

  <p class="news-source"><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Anthropic · AI 연구 대기기간 시범 결과</a><br><span class="source-published">게시: 2026-12-21 09:00 KST</span><br><span class="source-modified">수정: 2026-12-22 09:51 KST</span></p>

## AI 트렌드와 변화 신호

- **실행을 조건부로 허용하는 안전 설계:** 연구 작업의 사전 승인과 에이전트 행동 직전 감독은 적용 대상은 다르지만, 능력 향상과 함께 실행 경계를 설계한다는 공통 신호로 읽힙니다.<a href="#source-2">[2]</a><a href="#source-5">[5]</a> 두 사례로 업계 전체의 안전성이 개선됐다고 단정하지 않았습니다.
- **도메인 업무와 연구 과정에 더 깊이 연결:** 금융 공시 검색·Office 작업 연결, AI 설계·실험의 순환은 대화 자체보다 다음 작업과의 연결에 초점을 둡니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a> Mistral의 조직 공개도 과학 현장의 문제가 모델·도구 개발로 이어지도록 하겠다는 방향입니다.<a href="#source-6">[6]</a>
- **전날 대비:** 전날 AI 보고서가 없어 직접 비교 기준이 없습니다. 12월 22일 보고서에 이미 실린 모델 출시와 다른 사건을 중심으로 선별했으며, 날짜가 지난 발표는 본문에 실제 발표일을 밝혔습니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간 안에서 미보도 중요 발표를 보완했습니다. 공식 목록 일부는 첫 화면이나 월 단위 날짜만 확인돼 발표 전체의 누락 부재를 보장하지 않으며, 이전 미확인 구간도 남아 있습니다.
- 기업 발표는 제공 범위와 회사 자체 성능 주장을 구분했습니다. 계정별 활성화·국내 제공 범위·효과는 직접 시험하지 않았습니다. 국내 바이오 정책은 정부 원문 대신 두 매체의 보도를 사용했습니다.
- 날짜만 공개된 OpenAI 금융·안전 발표의 시각은 추정하지 않았습니다. 애니메이션 사례는 공식 목록의 발표일을 최신성 근거로 제한적으로 사용했습니다.<a href="#source-8">[8]</a> 해외 규제·투자 등 다른 후보는 원자료와 시점을 충분히 확인하지 못해 제외했으며, 관련 소식이 없다는 뜻은 아닙니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://openai.com/index/chatgpt-financial-services-updates">OpenAI · The new ChatGPT for Financial Services gets smarter with GPT-6.3 Astra</a></p>

<p id="source-2" markdown="0">[2] <a href="https://openai.com/index/openai-safety-cases-update">OpenAI · An update on OpenAI’s approach to safety cases</a></p>

<p id="source-3" markdown="0">[3] <a href="https://www.aitimes.kr/news/articleView.html?idxno=43392">인공지능신문 · 정부, 미래 바이오 기술 선점에 8736억원 투입…AI 신약부터 뇌-컴퓨터 인터페이스까지</a></p>

<p id="source-4" markdown="0">[4] <a href="https://biz.chosun.com/science-chosun/science/2026/12/23/MRXZZBM22NDV5CKCL6PK2I4HCQ">조선비즈 · 내년 바이오·의료 R&amp;D에 8736억원… 전년比 15% 확대</a></p>

<p id="source-5" markdown="0">[5] <a href="https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents">Google DeepMind · Bringing real-time security oversight to AI agents</a></p>

<p id="source-6" markdown="0">[6] <a href="https://mistral.ai/news/mistral-discovery">Mistral · Mistral Discovery: Frontier AI in the hands of scientists</a></p>

<p id="source-7" markdown="0">[7] <a href="https://openai.com/index/animating-worlds">OpenAI · Animating worlds</a></p>

<p id="source-8" markdown="0">[8] <a href="https://openai.com/news">OpenAI · OpenAI News</a></p>

<p id="source-9" markdown="0">[9] <a href="https://www.anthropic.com/news/piloting-a-speed-limit">Anthropic · Piloting a speed limit on AI self-improvement</a></p>
