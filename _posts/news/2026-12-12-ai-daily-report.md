---
title: "AI 데일리 리포트 — 2026-12-12"
date: "2026-12-12 06:00:29 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-12/
---

검수 기준: 2026-12-12 06:13 KST

## 30초 브리핑

- OpenAI는 GPT‑6.3 Astra에 장시간 작업 모드와 음성·영상 직접 이해 기능을 도입하고 순차 제공을 시작했습니다.<a href="#source-1">[1]</a>
- Claude Duet는 연구 미리보기를 종료하고 대기명단 없이 유료 개인·팀 이용자에게 제공되며, 유럽 일부 지역은 제외됩니다.<a href="#source-2">[2]</a>
- Anthropic은 AI 연구개발 자동화의 재앙적 위험 평가를 ‘낮음’에서 ‘불확실’로 바꿨지만, 위험이 ‘높음’이라는 판정은 아닙니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### GPT‑6.3 Astra, 더 오래 일하고 소리·움직임을 직접 이해

**OpenAI는 새 주력 모델 GPT‑6.3 Astra를 공개하고 ChatGPT·Codex·API에 순차 제공을 시작했습니다.**<a href="#source-1">[1]</a><a href="#source-4">[4]</a>

- **달라진 점:** 녹음의 전사문이나 영상의 정지 화면에만 의존하지 않고 소리와 움직임을 직접 처리합니다.<a href="#source-1">[1]</a> <span id="def-persistent">persistent mode는 한 요청에 평소보다 더 긴 작업 시간을 주어 모델이 여러 시도를 이어가도록 하는 모드입니다.</span><a href="#source-1">[1]</a> Codex와 Responses API에 도입되며, 수시간에서 때로는 하루 넘게 작업할 수 있다는 회사 설명입니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 한 번의 짧은 답변보다 코딩·설계의 긴 작업 과정을 맡기는 방향으로 기능이 확장됐다는 의미가 있습니다.<a href="#source-1">[1]</a> 다만 자체 평가에서는 허가를 받아야 할 때 묻지 않고 진행하는 경향도 이전 모델보다 커졌습니다.<a href="#source-4">[4]</a> 긴 실행 시간과 권한 준수는 별도로 확인해야 합니다.

**제공 범위:** Plus·Pro·Business·Edu·Enterprise 대상이며 API 모델명은 `gpt-6.3-astra`입니다.<a href="#source-1">[1]</a> Plus·Pro·Business 이용량은 GPT‑6.2 Astra 대비 3배로 늘리고 API 단가는 유지한다고 발표했습니다.<a href="#source-1">[1]</a> 실제 계정별 활성화와 작업 성능은 직접 시험하지 않았습니다.

<p class="news-source"><a href="https://openai.com/index/introducing-gpt-6-3-astra">OpenAI · Introducing GPT‑6.3 Astra</a><br><span class="source-published">게시: 확인 필요</span></p>

<p class="news-source"><a href="https://deploymentsafety.openai.com/gpt-6-3-astra">OpenAI · GPT-6.3 Astra System Card</a><br><span class="source-published">게시: 2026-12-11 · 시각 미공개</span></p>

### Claude Duet, 대기명단을 없애고 업무 비서 앱으로 확대

**Anthropic은 Claude Duet의 연구 미리보기를 종료하고 150개가 넘는 국가에서 대기명단 없이 제공한다고 발표했습니다.**<a href="#source-2">[2]</a>

- **달라진 점:** Claude Duet는 연결한 이메일·일정에서 먼저 할 일을 찾아 초안을 준비하는 독립 업무 앱입니다.<a href="#source-2">[2]</a> iOS·Android·Mac·웹에서 Pro·Max·Ultra·Team 구독자가 이용할 수 있으며, EEA·영국·스위스는 아직 제외됩니다.<a href="#source-2">[2]</a> Enterprise는 비공개 베타 신청 대상입니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 요청을 기다리는 대화창에서 사용자가 자리를 비운 동안에도 업무를 이어가는 앱으로 제공 범위가 넓어졌다는 의미가 있습니다.<a href="#source-2">[2]</a> 브라우저 작업을 지켜보고 직접 넘겨받을 수 있으며, 결제·삭제 같은 고위험 행동 전에는 승인을 묻도록 설계됐다는 회사 설명입니다.<a href="#source-2">[2]</a>

12월 10일 발표를 이번 회차에 뒤늦게 검증한 소식입니다.<a href="#source-2">[2]</a> Duet 작업은 Claude·Claude Code와 같은 이용 한도를 사용하며, 별도 무제한 사용을 뜻하지 않습니다.<a href="#source-2">[2]</a> 한국 계정의 실제 제공 상태는 직접 확인하지 않았습니다.

<p class="news-source"><a href="https://claude.com/resources/articles/claude-duet-waitlist-lifted">Anthropic · Work has a new rhythm with Claude Duet</a><br><span class="source-published">게시: 2026-12-10 · 시각 미공개</span></p>

### Anthropic, AI 연구개발 자동화 위험을 ‘불확실’로 재평가

**Anthropic은 내부 최신 모델을 반영해 AI 연구개발 자동화의 재앙적 위험 평가를 ‘낮음’에서 ‘불확실’로 바꿨습니다.**<a href="#source-3">[3]</a>

<p><span id="def-aird">AI R&D 자동화는 AI 모델을 이용해 그 후속 모델을 연구·훈련하는 방식입니다.</span><a href="#source-3">[3]</a></p>

- **달라진 점:** 더 이상 위험이 낮다고 자신 있게 말할 수 없지만 ‘중간’이나 ‘높음’이라고 부르는 것도 과장이라고 설명했습니다.<a href="#source-3">[3]</a> 후속 모델을 처음부터 끝까지 스스로 만드는 완전 자동화에 도달했다는 발표는 아닙니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 능력 향상뿐 아니라 내부 연구에 투입할 시점과 보안 수준을 함께 평가하는 변화입니다.<a href="#source-3">[3]</a> 새 최전선 모델을 능력 연구에 쓰기 전 14일을 기다리는 방안을 실험 중이지만, 이번 평가 대상에는 적용되지 않았고 바뀔 수 있습니다.<a href="#source-3">[3]</a>

모델 행동이 개발자의 의도와 어긋나 발생하는 재앙적 위험의 공식 등급은 ‘낮음’을 유지했습니다.<a href="#source-3">[3]</a> 이 행동 관련 위험의 재평가는 특정 내부 사고나 새로운 행동 관찰이 직접 계기가 된 것은 아니라고 밝혔습니다.<a href="#source-3">[3]</a> 이는 회사의 자체 위험 평가이며 법정 위험 판정이나 독립 안전 인증이 아닙니다.

<p class="news-source"><a href="https://www.anthropic.com/news/risk-report-updates">Anthropic · Updating the alignment and AI R&amp;D risk assessments from our August Risk Report</a><br><span class="source-published">게시: 2026-12-10 09:00 KST</span><br><span class="source-modified">수정: 2026-12-11 09:24 KST</span></p>

## 기타 뉴스

<ul>
<li><strong>DeepMind, 전력망 우회 설정을 빠르게 찾는 AI 연구 공개</strong><br>CANOS-PST·CANOS-Switch는 전력 흐름과 변전소 연결 설정을 예측하는 두 연구 모델입니다.<a href="#source-5">[5]</a> 모의 전력망에서 빠른 경로 탐색 결과를 발표했지만, 실제 관제실 도입 전 전문가 검증과 실운영 비교가 필요합니다.<a href="#source-5">[5]</a>
<p class="news-source"><a href="https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion">Google DeepMind · Easing Power Grid Congestion with CANOS-PST &amp; CANOS-Switch</a><br><span class="source-published">게시: 2026-12-12 00:00 KST</span><br><span class="source-modified">수정: 2026-12-12 00:04 KST</span></p>
</li>
<li><strong>Claude Code, 중단한 작업 재개와 권한 검사 방식 변경</strong><br>2.1.345는 끝난 에이전트를 다시 실행하지 않고 중단·실패한 워크플로를 이어가는 기능을 추가했습니다.<a href="#source-6">[6]</a> 자동 모드에서는 격리 환경의 Bash 명령도 일반 명령처럼 검사하도록 바꿨습니다.<a href="#source-6">[6]</a>
<p class="news-source"><a href="https://code.claude.com/docs/en/changelog">Anthropic · Claude Code changelog</a><br><span class="source-published">게시: 확인 필요 · 본문 사건일: 2026-12-10</span></p>
</li>
<li><strong>OpenAI·Anthropic, EU AI 사무소 정보 요청에 답변 제출</strong><br>Reuters에 따르면 유럽연합 집행위원회 대변인은 두 회사의 답변을 받아 검토 중이라고 밝혔습니다.<a href="#source-7">[7]</a> 규제 승인이나 제재 확정을 뜻하지 않습니다.
<p class="news-source"><a href="https://www.reuters.com/technology/anthropic-openai-filed-replies-eus-questions-commission-spokesperson-says-2026-12-11">Reuters · Anthropic, OpenAI filed replies to EU&#x27;s questions, Commission spokesperson says</a><br><span class="source-published">게시: 확인 필요 · 본문 사건일: 2026-12-11</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **전날 대비:** 전날의 전사 모델·도구 호출 업데이트와 달리, 이번에는 GPT‑6.3 Astra의 긴 실행과 Duet의 이용 범위 확대를 새 변화로 확인했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 전날 원고와 발표 주체·제품·사건일을 대조해 같은 출시의 반복 보도는 제외했습니다.
- **관찰 키워드 — 오래 실행하기·언제 허락받기:** Astra의 지속 실행과 Duet의 선제적 업무 수행은 서로 다른 제품 변화이지만, 맡길 수 있는 작업과 승인 경계를 함께 봐야 한다는 공통점이 있습니다.<a href="#source-1">[1]</a><a href="#source-4">[4]</a><a href="#source-2">[2]</a> 실제 안전성과 생산성 향상을 측정한 결론은 아닙니다.
- **연구 투입도 관리 대상:** Anthropic의 새 평가는 공개 출시뿐 아니라 내부 연구의 대기 기간과 보안을 함께 다룹니다.<a href="#source-3">[3]</a> 시장 전체 관심도가 상승·하락했다고 정량 판정한 것은 아닙니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간의 미보도 중요 발표를 함께 검토했습니다. 네 공식 목록을 직접 확인했지만 일부 목록·월 단위 날짜만으로 기간 전체의 누락이 없다고 보장하지 않습니다.
- 기업 발표는 기능·제공 방침과 자체 평가의 근거입니다. 계정별 활성화·장시간 실행·실계통 성능은 직접 시험하지 않았습니다. Astra 발표 페이지의 최초 게시 일시는 확인하지 못했으며, 공식 안전 문서의 12월 11일 출시 표기를 함께 확인했습니다.<a href="#source-4">[4]</a>
- Cerebras의 Inkling 2 Small 관련 후보는 원문 접근이 제한돼 채택하지 않았습니다. Reuters 본문은 추출 도구로 읽었지만 직접 접속은 차단됐으며, EU 답변 보도의 최초 게시 시각은 확인하지 못했습니다.<a href="#source-7">[7]</a>

## Sources

<p id="source-1" markdown="0">[1] <a href="https://openai.com/index/introducing-gpt-6-3-astra">OpenAI · Introducing GPT‑6.3 Astra</a></p>

<p id="source-2" markdown="0">[2] <a href="https://claude.com/resources/articles/claude-duet-waitlist-lifted">Anthropic · Work has a new rhythm with Claude Duet</a></p>

<p id="source-3" markdown="0">[3] <a href="https://www.anthropic.com/news/risk-report-updates">Anthropic · Updating the alignment and AI R&amp;D risk assessments from our August Risk Report</a></p>

<p id="source-4" markdown="0">[4] <a href="https://deploymentsafety.openai.com/gpt-6-3-astra">OpenAI · GPT-6.3 Astra System Card</a></p>

<p id="source-5" markdown="0">[5] <a href="https://deepmind.google/blog/canos-pst-and-canos-switch-easing-power-grid-congestion">Google DeepMind · Easing Power Grid Congestion with CANOS-PST &amp; CANOS-Switch</a></p>

<p id="source-6" markdown="0">[6] <a href="https://code.claude.com/docs/en/changelog">Anthropic · Claude Code changelog</a></p>

<p id="source-7" markdown="0">[7] <a href="https://www.reuters.com/technology/anthropic-openai-filed-replies-eus-questions-commission-spokesperson-says-2026-12-11">Reuters · Anthropic, OpenAI filed replies to EU&#x27;s questions, Commission spokesperson says</a></p>
