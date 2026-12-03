---
title: "AI 데일리 리포트 — 2026-12-04"
date: "2026-12-04 06:00:40 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-04/
---

검수 기준: 2026-12-04 06:10 KST

## 30초 브리핑

- GitHub Copilot이 Azure DevOps·Trello·Cypress 등 외부 서비스 17개의 연결 기능을 공개 미리보기로 추가했습니다.<a href="#source-1">[1]</a>
- OpenAI는 Salesforce 고객 정보를 활용하는 영업·마케팅·견적 업무의 ChatGPT 연동 확대를 발표했습니다.<a href="#source-2">[2]</a> 개선된 플러그인은 시험 제공 단계입니다.<a href="#source-2">[2]</a>
- EU 집행위원회는 비동의 성적 합성물 등을 만드는 AI의 금지 규정이 12월 2일부터 적용된다고 안내했습니다.<a href="#source-3">[3]</a> 오늘 새로 시행된 규정은 아닙니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### Copilot, 업무·테스트 서비스 17개 연결 추가

**GitHub가 Copilot에서 Azure DevOps 작업 항목과 Cypress 테스트 결과 등을 활용할 수 있는 연결 대상을 늘렸습니다.**<a href="#source-1">[1]</a>

<p id="def-copilot-connector">Copilot 커넥터는 외부 서비스를 연결하는 GitHub 검증 서버 기반 기능입니다.<a href="#source-1">[1]</a></p>

- **달라진 점:** Azure DevOps·Trello·Todoist·Cypress·Semgrep 등을 포함한 17개 서비스가 추가됐습니다.<a href="#source-1">[1]</a> GitHub는 작업 항목 구현부터 실패한 테스트의 원인 확인과 코드 수정까지 같은 대화에서 요청하는 사례를 제시했습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 코드뿐 아니라 업무 지시와 테스트 결과도 개발 에이전트의 작업 맥락으로 연결하는 선택지가 넓어졌다는 의미가 있습니다.<a href="#source-1">[1]</a> 실제 작업 정확도나 생산성 향상을 독립 측정한 결과는 아닙니다.

<p id="def-public-preview">공개 미리보기는 이번 기능을 정식 제공 전에 시험해 볼 수 있는 제공 단계입니다.<a href="#source-1">[1]</a> 모든 Copilot 요금제가 대상이지만 Business·Enterprise는 관리자의 Editor preview features 정책 활성화가 필요하며, 서비스별 연결 허용목록과 계정 조건도 적용됩니다.<a href="#source-1">[1]</a></p>

<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot">GitHub · Connect Azure DevOps, Trello, Cypress, and more to Copilot</a><br><span class="source-published">게시: 2026-12-04 05:05 KST</span></p>

### Salesforce 연동 확대, 고객 정보 조회에서 후속 업무까지

**OpenAI가 개선된 Salesforce 플러그인을 시험 제공하면서 ChatGPT와 dots에서 영업·마케팅·견적 업무를 이어갈 수 있다고 발표했습니다.**<a href="#source-2">[2]</a>

- **달라진 점:** 기존 영업 정보 활용에 Marketing Cloud·Revenue Cloud 업무가 더해집니다.<a href="#source-2">[2]</a> 견적을 작성하거나 수정한 뒤 Salesforce 승인 절차로 보내고, 대화 사이에도 일을 이어가는 개인 에이전트 dots에 고객 브리핑 갱신 등을 맡기는 사례를 제시했습니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 고객 정보를 요약하는 데서 기존 업무 시스템의 후속 작업으로 연결 범위가 넓어진다는 의미가 있습니다.<a href="#source-2">[2]</a> 관리자가 쓰기 동작을 허용해야 하며, 연결 계정의 권한·업무 규칙·승인이 적용되고 사용자가 제안된 기록 변경을 검토·승인합니다.<a href="#source-2">[2]</a>
- **제공 상태:** 요금제와 작업공간 설정에 따라 접근 여부가 달라집니다.<a href="#source-2">[2]</a> 12월 2일 발표를 이번에 보완한 소식이며, 전날 보도한 dots의 Plus 확대와는 별개의 업무 연동 변화입니다.

<p class="news-source"><a href="https://openai.com/index/expanding-our-salesforce-partnership">OpenAI · OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots</a><br><span class="source-published">게시: 2026-12-02 · 시각 미공개</span></p>

### EU, 비동의 성적 합성물 AI 금지 적용과 유통 경로 점검

**EU 집행위원회는 비동의 성적·사적 합성물과 아동 성착취물을 생성하는 AI에 대한 금지 규정의 적용 개시를 안내했습니다.**<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

- **달라진 점:** 적용일은 12월 2일입니다.<a href="#source-3">[3]</a> 집행위원회는 Google Play·Apple App Store·Google Search·Meta에 관련 앱의 유통 가능성과 방지 조치에 관한 정보도 요청했다고 밝혔습니다.<a href="#source-4">[4]</a>
- **왜 중요한지:** 유해 합성물의 삭제뿐 아니라 생성 도구와 유통 경로를 함께 다루는 규제 집행 사례라는 의미가 있습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a> 정보 요청을 해당 기업의 위반 확정이나 제재 결정으로 해석해서는 안 됩니다.
- **적용 조건:** 집행위원회 설명은 해당 콘텐츠 생성을 막는 적절한 기술적 안전장치가 없는 시스템의 EU 시장 제공을 금지하고, 이런 목적의 운영·사용에도 금지가 적용된다는 내용입니다.<a href="#source-3">[3]</a> 모든 범용 이미지 생성 AI가 일괄 금지됐다는 뜻은 아닙니다. 12월 2일 발표·시행 소식을 이번 확인에서 보완했습니다.

<p class="news-source"><a href="https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en">European Commission · AI Act ban on nudification apps starts applying</a><br><span class="source-published">게시: 2026-12-02 21:00 KST</span></p>

<p class="news-source"><a href="https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply">European Commission · EU ban on AI ‘nudification&#x27; apps starts to apply</a><br><span class="source-published">게시: 2026-12-02 · 시각 미공개</span></p>

## 기타 뉴스

<ul>
<li><strong>국내 AI 연구·개발 예산 4조원 편성 보도</strong> — 경향신문은 과기정통부 발표를 인용해 내년 정부 연구·개발 예산이 12월 2일 국회에서 확정됐고, 그중 AI 분야에 4조원을 투입한다고 보도했습니다.<a href="#source-5">[5]</a> 이는 정부 전체 AI 관련 지출과 같은 범위의 수치로 단정할 수 없습니다.
<p class="news-source"><a href="https://www.khan.co.kr/article/202612031129011">경향신문 · 내년 정부 R&amp;D 예산 ‘역대 최대’ 39.4조원…AI에 4조원 집중 투입</a><br><span class="source-published">게시: 2026-12-03 11:29 KST</span><br><span class="source-modified">수정: 2026-12-03 11:40 KST</span></p>
</li>
<li><strong>OpenAI, 모델 행동 측정의 세 접근과 한계 공개</strong> — 고정된 시험 과제, 실제 운영 관찰, AI를 이용해 실패를 유도하는 감사의 조합을 설명했습니다.<a href="#source-6">[6]</a> 회사의 현재 연구 방법을 공개한 자료이며 새 모델 출시나 서비스 전체의 안전성 입증은 아닙니다.<a href="#source-6">[6]</a>
<p class="news-source"><a href="https://openai.com/index/how-we-measure-alignment">OpenAI · How we measure alignment</a><br><span class="source-published">게시: 2026-12-03 · 시각 미공개</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **관찰 신호 — 외부 업무 맥락의 연결:** Copilot의 테스트·업무 관리 연결과 Salesforce의 고객 업무 연동은 모델 자체보다 기존 시스템과의 연결 범위를 넓힌 사례입니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 시장 전체 관심도가 상승했다는 정량 결론은 아닙니다.
- **관찰 신호 — 권한과 실제 행동을 함께 점검:** Salesforce의 기록 변경 승인과 OpenAI의 운영 행동 관찰은 기능 제공 여부와 별도로 실제 동작·통제를 살펴야 한다는 점을 보여줍니다.<a href="#source-2">[2]</a><a href="#source-6">[6]</a> 통제 절차가 있다는 사실만으로 안전성이 보장되지는 않습니다.
- **전날 대비:** 전날의 개인 비서 이용 범위 확대·실시간 음성 발표에서, 이번 선별은 업무 시스템 연결과 규제 적용으로 무게중심이 옮겨졌습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-3">[3]</a> 전날 사건의 새 출시로 바꾸지 않고, 뒤늦게 확인한 발표는 원래 날짜를 유지했습니다.

## 조사 한계

- 수집 마감은 2026-12-04 06:04:06 KST입니다. 최근 24시간을 우선하고 최대 72시간 안의 미보도 중요 발표를 보완했습니다.
- 네 공식 목록을 직접 읽었으나 첫 화면·월 단위 날짜·일부 상충 표기로 전체 기간의 누락 여부는 확정하지 못했습니다.
- 기업 자료는 공식 제공 안내와 자체 설명이며 기능·성능을 독립 시험하지 않았습니다. 국내 예산은 경향신문 취재 기준으로, 정부 원문을 확보하지 못했습니다. ZDNet 원문 접근은 차단됐습니다.
- EU 내용은 집행위원회 공개 안내 기준이며 개별 서비스의 법적 적합성을 판단한 결과가 아닙니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot">GitHub · Connect Azure DevOps, Trello, Cypress, and more to Copilot</a></p>

<p id="source-2" markdown="0">[2] <a href="https://openai.com/index/expanding-our-salesforce-partnership">OpenAI · OpenAI and Salesforce expand partnership to bring Salesforce workflows to ChatGPT and dots</a></p>

<p id="source-3" markdown="0">[3] <a href="https://commission.europa.eu/news-and-media/news/ai-act-ban-nudification-apps-starts-applying-2026-12-02_en">European Commission · AI Act ban on nudification apps starts applying</a></p>

<p id="source-4" markdown="0">[4] <a href="https://digital-strategy.ec.europa.eu/en/news/eu-ban-ai-nudification-apps-starts-apply">European Commission · EU ban on AI ‘nudification&#x27; apps starts to apply</a></p>

<p id="source-5" markdown="0">[5] <a href="https://www.khan.co.kr/article/202612031129011">경향신문 · 내년 정부 R&amp;D 예산 ‘역대 최대’ 39.4조원…AI에 4조원 집중 투입</a></p>

<p id="source-6" markdown="0">[6] <a href="https://openai.com/index/how-we-measure-alignment">OpenAI · How we measure alignment</a></p>
