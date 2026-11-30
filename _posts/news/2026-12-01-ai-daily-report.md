---
title: "AI 데일리 리포트 — 2026-12-01"
date: "2026-12-01 06:00:36 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-01/
---

검수 기준: 2026-12-01 06:08 KST

## 30초 브리핑

- GitHub Copilot for JetBrains에 정기 실행 작업을 만드는 자동화 기능이 미리보기로 추가됐습니다.<a href="#source-1">[1]</a>
- Google은 Gemini 4 Carbon·Argon의 유료 API 표준 요금을 12월 1일부터 변경한다고 명시했으며, 정확한 적용 시각·시간대는 공개하지 않았습니다.<a href="#source-2">[2]</a>
- AWS는 Quick에 AI가 작업하는 문서·시트·슬라이드를 예고했으며, 제공은 앞으로 수주 내 시작할 예정입니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### Copilot for JetBrains, 정기 실행 자동화 미리보기 추가

**GitHub가 Copilot for JetBrains에서 자동 작업을 만들고 정해진 일정으로 실행하는 기능을 미리보기로 제공한다고 발표했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** 요청할 때마다 실행하는 작업 외에 정기 실행 작업을 설정할 수 있습니다.<a href="#source-1">[1]</a> Copilot 에이전트에서 Microsoft Foundry·Azure OpenAI 모델을 설정하는 선택지도 추가했습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 개발 보조 도구의 사용 방식이 개별 요청에서 반복 작업의 예약으로 넓어졌다는 의미가 있습니다.<a href="#source-1">[1]</a> 다만 자동화 기능은 정식 일반 제공이 아닌 미리보기입니다.<a href="#source-1">[1]</a>

**이용 조건:** GitHub는 JetBrains IDEs 2025.2 지원을 종료했으며, Copilot 업데이트를 계속 받으려면 2025.3 이상으로 올려야 한다고 안내했습니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains">GitHub · Automation and more in GitHub Copilot for JetBrains</a><br><span class="source-published">게시: 2026-12-01 04:59 KST</span><br><span class="source-modified">수정: 2026-12-01 05:01 KST</span></p>

### Gemini 4 Carbon·Argon, 12월 1일 표준 API 요금 변경 예고

**Google 공식 요금표는 두 모델의 유료 표준 요금을 입력 100만 토큰당 2달러에서 4달러, 출력 100만 토큰당 10달러에서 20달러로 변경한다고 명시했습니다.**<a href="#source-2">[2]</a>

<p id="def-token">토큰은 이 요금표에서 모델이 처리하는 입력·출력량을 세어 요금을 매기는 단위입니다.<a href="#source-2">[2]</a></p>

- **달라진 점:** 기존 가격은 11월 30일까지, 변경 가격은 12월 1일부터로 표시돼 있습니다.<a href="#source-2">[2]</a> 출력 가격에는 모델이 답을 만들며 내부적으로 처리하는 토큰도 포함됩니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 같은 입력·출력량이라도 적용 요금에 따라 비용이 달라집니다.<a href="#source-2">[2]</a> 이 비교는 두 모델의 유료 표준 요금이며, 실제 요청 전체 비용이나 다른 처리 방식의 가격을 뜻하지 않습니다.<a href="#source-2">[2]</a>

**확인 필요:** 요금표에 정확한 전환 시각·시간대가 없어 이번 KST 검수 시점의 실제 청구 전환 완료는 확인하지 못했습니다. 새 모델 출시가 아니라 기존에 공지된 가격 일정의 도래입니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://aistudio.google.com/docs/pricing">Google AI Studio · Gemini Developer API pricing</a><br><span class="source-published">게시: 확인 필요 · 공식 요금표의 적용 예정일: 2026-12-01, 적용 시각·시간대 미공개</span></p>

### AWS Quick, AI가 갱신하는 문서·시트·슬라이드 예고

**Reuters는 AWS가 Quick에 AI 에이전트를 활용하는 시트·문서·슬라이드 기능을 추가하고, 앞으로 수주 내 제공을 시작할 예정이라고 보도했습니다.**<a href="#source-3">[3]</a>

<p id="def-agent">AI 에이전트는 사람의 개입을 줄이면서 사용자를 대신해 작업을 수행하는 소프트웨어입니다.<a href="#source-3">[3]</a></p>

- **달라진 점:** AWS가 제시한 작업 예시는 새 데이터 반영과 업무 환경 변화에 맞춘 발표자료 재구성입니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 답변 생성에 그치지 않고 업무 산출물 자체를 갱신하는 방식의 경쟁입니다.<a href="#source-3">[3]</a> 발표와 이용 가능 시점을 구분해야 하며, 지금 모든 이용자에게 제공된다는 뜻은 아닙니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://cio.economictimes.indiatimes.com/news/artificial-intelligence/amazons-aws-adds-tools-to-quick-productivity-software-to-rival-google-microsoft/136287562">Reuters / ETCIO · Amazon&#x27;s AWS adds tools to Quick productivity software to rival Google, Microsoft</a><br><span class="source-published">게시: 2026-11-30 19:30 KST</span></p>

## 기타 뉴스

<ul>
<li><strong>OpenAI Agent Builder, 공지된 종료일 도래</strong> — 여러 단계 AI 작업을 화면에서 연결하는 Agent Builder의 종료 예정일은 11월 30일입니다.<a href="#source-4">[4]</a> 공식 문서는 ChatKit은 계속 제공된다고 명시했습니다.<a href="#source-4">[4]</a> 서버에 저장한 지시문을 재사용하는 <code>v1/prompts</code>도 같은 날 종료 예정으로 안내했습니다.<a href="#source-5">[5]</a> 종료 시각·시간대와 실제 차단 완료는 확인하지 못했으며, 오늘 새로 발표된 폐지는 아닙니다.
<p class="news-source"><a href="https://developers.openai.com/api/docs/guides/agent-builder">OpenAI · Agent Builder</a><br><span class="source-published">게시: 확인 필요 · 공식 문서의 종료 예정일: 2026-11-30, 시각·시간대 미공개</span></p>
<p class="news-source"><a href="https://developers.openai.com/api/docs/guides/prompting/migrate-from-prompt-object">OpenAI · Migrate from prompt objects</a><br><span class="source-published">게시: 확인 필요 · 공식 문서의 종료 예정일: 2026-11-30, 시각·시간대 미공개</span></p>
</li>
<li><strong>OpenAI, 고도 AI의 공통 안전 기준 제안</strong> — OpenAI는 AI가 사람보다 얼마나 더 똑똑해질 수 있는지에 가변적 한계를 두고, 다음 능력 단계로 넘어가기 전에 충분한 안전장치를 입증하도록 하는 원칙을 제안했습니다.<a href="#source-6">[6]</a> 회사의 정책 제안이며, 업계 합의나 법규 시행이 확인된 것은 아닙니다.
<p class="news-source"><a href="https://openai.com/index/people-must-remain-in-control-of-the-future">OpenAI · People must remain in control of the future</a><br><span class="source-published">게시: 2026-11-30 · 시각 미공개</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **관찰 신호 — 예약과 산출물 갱신:** Copilot의 정기 실행과 Quick의 문서 작업 예고는 ‘답변하는 AI’에서 ‘반복 업무를 수행하는 AI’로 사용 범위를 넓히는 사례입니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a> 시장 전체의 이용률 증가를 측정한 결과는 아닙니다.
- **전날 대비:** 전날의 Rocket 종료 예고·OpenAI와 Apple의 분쟁을 반복 소개하지 않고, 이번에는 개발 도구의 새 기능과 기존 API의 가격·종료 일정 도래를 구분해 정리했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-4">[4]</a> 핵심 키워드는 ‘정기 실행’, ‘적용 시점’, ‘제공 예정’입니다.

## 조사 한계

- 수집 기준은 2026-12-01 06:08:14 KST입니다. 최근 24시간을 우선하고, 최대 72시간 안의 미보도 중요 발표와 현재 도래한 시행 일정을 검토했습니다.
- OpenAI·Anthropic·Google DeepMind·GitHub 공식 목록을 직접 읽었지만, 목록 첫 화면·서로 다른 날짜 표기·월 단위 표시 때문에 전체 기간의 누락 여부는 확정하지 못했습니다. 추가 정책·투자 후보는 구체적 새 결정이나 근거가 부족해 제외했습니다.
- Google 요금표와 OpenAI 종료 안내의 최초 게시일은 확인하지 못했습니다. 공식 문서의 시행·종료 예정일을 기준으로 제한적으로 채택했으며, 실제 과금·서비스 차단은 시험하지 않았습니다. Quick은 Reuters의 인터뷰 보도 기준이며, 기능을 직접 검증한 결과는 아닙니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains">GitHub · Automation and more in GitHub Copilot for JetBrains</a></p>

<p id="source-2" markdown="0">[2] <a href="https://aistudio.google.com/docs/pricing">Google AI Studio · Gemini Developer API pricing</a></p>

<p id="source-3" markdown="0">[3] <a href="https://cio.economictimes.indiatimes.com/news/artificial-intelligence/amazons-aws-adds-tools-to-quick-productivity-software-to-rival-google-microsoft/136287562">Reuters / ETCIO · Amazon&#x27;s AWS adds tools to Quick productivity software to rival Google, Microsoft</a></p>

<p id="source-4" markdown="0">[4] <a href="https://developers.openai.com/api/docs/guides/agent-builder">OpenAI · Agent Builder</a></p>

<p id="source-5" markdown="0">[5] <a href="https://developers.openai.com/api/docs/guides/prompting/migrate-from-prompt-object">OpenAI · Migrate from prompt objects</a></p>

<p id="source-6" markdown="0">[6] <a href="https://openai.com/index/people-must-remain-in-control-of-the-future">OpenAI · People must remain in control of the future</a></p>
