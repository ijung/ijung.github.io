---
title: "AI 데일리 리포트 — 2026-12-14"
date: "2026-12-14 06:00:19 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-14/
---

검수 기준: 2026-12-14 06:08 KST

## 30초 브리핑

- Google은 내년 1월 12일부터 Gemini 4의 캐시 쓰기를 기본 입력 요금의 1.25배로 유료화하되, 캐시 읽기 95% 할인은 유지한다고 예고했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>
- 히타치와 Sakana AI는 산업 설비의 취약점 탐지부터 수정까지 연결하는 공동 연구를 발표했으며, 실제 시스템 적용 전 전문가의 최종 판단을 유지합니다.<a href="#source-3">[3]</a>
- OpenAI는 의료 근거 검색을 지원하는 Healthcare 구성의 새 모델 제공을 발표했습니다. 적격 고객 대상이며 의료인의 판단을 대체하지 않습니다.<a href="#source-4">[4]</a><a href="#source-5">[5]</a>

## 오늘의 주요 AI 뉴스

### Gemini 4, 캐시 쓰기 유료화 예고…읽기 할인과 구분 필요

**Google은 12월 11일 변경 기록에서 Gemini 4의 캐시 과금 방식을 2027년 1월 12일부터 바꾸겠다고 예고했습니다.**<a href="#source-1">[1]</a> 오늘 시행된 변경이 아니라 이번 회차에서 보완 확인한 발표입니다.

<span id="def-cache">프롬프트 캐시는 반복되는 지시·문서 등 입력의 공통 앞부분을 저장해 다음 요청에서 재사용하는 방식입니다.</span><a href="#source-2">[2]</a> <span id="def-token">토큰은 이 문서에서 입력량과 과금을 세는 단위입니다.</span><a href="#source-2">[2]</a>

- **달라질 점:** 캐시에 새로 쓰는 토큰은 이용 중인 서비스 등급의 기본 입력 요금 대비 1.25배로 청구하며, 저장된 입력을 읽을 때는 95% 할인인 0.05배를 유지합니다.<a href="#source-2">[2]</a> <span id="def-ttl">TTL은 저장된 문맥을 캐시 읽기 할인 대상으로 유지하는 기간이며, 새 정책의 기본 최소 구간은 5분입니다.</span><a href="#source-2">[2]</a>
- **왜 중요한지:** 반복 문맥을 거의 재사용하지 않는 요청과 여러 차례 재사용하는 요청의 비용 조건이 달라진다는 의미가 있습니다.<a href="#source-2">[2]</a> 쓰기를 끄면 해당 요청의 새 캐시 쓰기는 생략하고 기본 입력 요금을 적용하지만, 이미 저장된 문맥의 읽기 조회는 가능합니다.<a href="#source-2">[2]</a>

이번 변경은 Gemini 3 이하 모델과 현재의 Batch API 작업에는 적용하지 않습니다.<a href="#source-2">[2]</a> 공식 문서상 현재 캐시 쓰기에는 추가 요금이 없으므로, 예고된 요금을 현행 요금으로 혼동해서는 안 됩니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://aistudio.google.com/docs/changelog">Google AI Studio · Release notes</a><br><span class="source-published">게시: 확인 필요 · 변경 기록: 2026-12-11 · 시각 미공개</span></p>
<p class="news-source"><a href="https://aistudio.google.com/docs/caching">Google AI Studio · Context caching</a><br><span class="source-published">게시: 확인 필요 · 시행 예고일: 2027-01-12</span></p>

### 히타치·Sakana AI, 산업 설비 보안을 위한 AI 공동 연구

**두 회사는 12월 11일 전략적 제휴를 발표하고, 취약점 탐지·설비 영향 분석·수정 코드 생성과 검증을 잇는 보안 플랫폼을 공동 연구하기로 했습니다.**<a href="#source-3">[3]</a> 이번 회차에서 뒤늦게 확인한 발표입니다.

- **달라진 점:** Sakana Fugu Cyber와 히타치의 산업 시스템 경험을 결합합니다.<a href="#source-3">[3]</a> <span id="def-ot">OT는 철도·에너지·공장처럼 물리적 설비를 운용하는 시스템을 뜻합니다.</span><a href="#source-3">[3]</a> 소스코드의 결함만 찾는 데서 나아가 생산 공정과 설비에 미치는 영향까지 분석하려는 계획입니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 수정 코드가 만들어졌다는 사실과 실제 설비에 안전하게 적용할 수 있다는 판단을 분리합니다.<a href="#source-3">[3]</a> 실제 시스템에 수정 사항을 적용하기 전에는 전문가가 사업 운영·물리 설비의 영향을 고려해 최종 결정하도록 명시했습니다.<a href="#source-3">[3]</a>

공식 보도자료상의 연구·검증 계획이며, 완성된 서비스의 상용 배포나 보안 효과가 입증됐다는 발표는 아닙니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://www.hitachi.com/content/dam/hitachi/global/en/press/files/2026/12/261211a.pdf">Hitachi · Hitachi and Sakana AI form strategic alliance in cybersecurity and sovereign AI to advance the safe deployment of Physical AI</a><br><span class="source-published">게시: 2026-12-11 · 시각 미공개</span></p>

## 기타 뉴스

<ul>
<li><strong>OpenAI, 의료 근거 검색용 모델 구성 확대</strong><br>12월 11일 변경 기록은 GPT-6.3 Astra Healthcare·GPT-6 Luna Healthcare·GPT-6.1 Terra Healthcare를 적격 고객에게 Responses API로 제공한다고 밝혔습니다.<a href="#source-4">[4]</a> 의료용 구성은 전용 지시와 임상 검색을 결합하며, 검색 기능을 켜면 전용 의료 색인에서 근거를 찾아 인용할 수 있습니다.<a href="#source-5">[5]</a> 의료인의 판단을 대체하지 않으며, 일반 Astra 출시와 구분되는 제공 범위의 변화입니다.<a href="#source-5">[5]</a>
<p class="news-source"><a href="https://help.openai.com/en/articles/9624314-model-release-notes">OpenAI · Model Release Notes</a><br><span class="source-published">게시: 확인 필요 · 변경 기록: 2026-12-11 · 시각 미공개</span></p>
</li>
<li><strong>Claude, 새 프로젝트 삭제 기능과 영향 범위 안내</strong><br>Anthropic은 12월 11일 변경 기록에 기업용 데이터 검토·삭제 인터페이스인 Compliance API의 새 프로젝트·파일 삭제 기능을 추가했습니다.<a href="#source-6">[6]</a><a href="#source-7">[7]</a> 프로젝트 삭제는 연결된 원격 세션과 진행 중인 대화에 영향을 줄 수 있지만, 일부 세션·예약 작업·공개 산출물 등이 남을 수 있어 전체 자료의 일괄 삭제와 같지는 않습니다.<a href="#source-7">[7]</a>
<p class="news-source"><a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · Claude Platform release notes</a><br><span class="source-published">게시: 확인 필요 · 변경 기록: 2026-12-11 · 시각 미공개</span></p>
<p class="news-source"><a href="https://platform.claude.com/docs/en/manage-claude/compliance-content-data">Anthropic · Retrieve and delete chats, files, and projects</a><br><span class="source-published">게시: 확인 필요 · 기능 변경은 2026-12-11 변경 기록으로 확인</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **비용은 단가보다 재사용 조건:** Gemini의 예고는 캐시 읽기 할인과 새 쓰기 비용을 나누어 봐야 함을 보여줍니다.<a href="#source-2">[2]</a> 모든 요청의 총비용이 같은 비율로 오르거나 내려간다고 해석할 수는 없습니다.
- **보안 자동화와 사람의 적용 판단:** 히타치·Sakana AI 제휴는 코드 수정의 자동화와 실제 설비 적용의 최종 승인을 구분하는 사례입니다.<a href="#source-3">[3]</a> 시장 전체의 채택 증가를 측정한 결과는 아닙니다.
- **전날 대비:** 전날 다룬 Copilot 결정 모델·Kanana 공개를 반복하지 않고, 캐시 과금 예고·산업 보안 제휴·용도별 모델 제공과 관리 기능의 미보도 변경을 보완했습니다. 오늘 새 대형 모델 출시를 추가로 확정했다는 의미는 아닙니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간의 미보도 중요 발표를 함께 확인했습니다. 오늘 채택한 변경은 12월 11일 자료이며, 당일 신규 발표로 표시하지 않았습니다.
- 네 공식 목록의 보이는 항목을 직접 확인했지만, 일부 목록의 페이지 범위·월 단위 날짜만으로 기간 전체의 누락이 없다고 보장할 수는 없습니다. 원문 시각이 없는 자료는 추정하지 않았습니다.
- 국내 ‘모두의 AI’의 이번 보도는 출시 전 홍보·예정 일정 중심이어서 실제 출시 완료로 채택하지 않았습니다. 일부 국내 매체 원문 접근이 제한됐으며, 신규 규제 확정·투자 거래를 충분히 검증하지 못한 것을 관련 소식이 없다는 뜻으로 해석해서는 안 됩니다.
- 기능·제공 조건은 공식 발표와 문서 기준입니다. 실제 계정 이용·청구·모델 성능·산업 설비 동작은 직접 시험하지 않았습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://aistudio.google.com/docs/changelog">Google AI Studio · Release notes</a></p>

<p id="source-2" markdown="0">[2] <a href="https://aistudio.google.com/docs/caching">Google AI Studio · Context caching</a></p>

<p id="source-3" markdown="0">[3] <a href="https://www.hitachi.com/content/dam/hitachi/global/en/press/files/2026/12/261211a.pdf">Hitachi · Hitachi and Sakana AI form strategic alliance in cybersecurity and sovereign AI to advance the safe deployment of Physical AI</a></p>

<p id="source-4" markdown="0">[4] <a href="https://help.openai.com/en/articles/9624314-model-release-notes">OpenAI · Model Release Notes</a></p>

<p id="source-5" markdown="0">[5] <a href="https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api">OpenAI · Healthcare model configurations in the OpenAI API</a></p>

<p id="source-6" markdown="0">[6] <a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · Claude Platform release notes</a></p>

<p id="source-7" markdown="0">[7] <a href="https://platform.claude.com/docs/en/manage-claude/compliance-content-data">Anthropic · Retrieve and delete chats, files, and projects</a></p>
