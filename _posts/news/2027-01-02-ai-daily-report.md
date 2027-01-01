---
title: "AI 데일리 리포트 — 2027-01-02"
date: "2027-01-02 06:05:08 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2027-01-02/
---

검수 기준: 2027-01-02 06:05 KST

## 30초 브리핑

- SpaceX Super Intelligence는 코딩·엔지니어링용 Grok 5를 신청형 베타로 공개했습니다.<a href="#source-1">[1]</a>
- River AI는 River-1-Base의 학습된 모델 파일을 내려받을 수 있도록 공개했습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a>
- Google은 1월 1일부터 Gemini 3.8 Flash의 표준 유료 입력·출력 단가를 출시 특가의 두 배로 전환한다고 안내했습니다.<a href="#source-4">[4]</a>

## 오늘의 주요 AI 뉴스

### Grok 5, 신청형 베타로 공개

**SpaceX Super Intelligence는 12월 31일 코딩·엔지니어링·지식 작업을 겨냥한 Grok 5의 베타를 발표했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** 베타는 신청 방식이며, 기업 고객에게는 담당 팀과 접근 권한을 협의하도록 안내했습니다.<a href="#source-1">[1]</a> 일반 공개나 한국 계정의 접근을 확인한 것은 아닙니다.
- **왜 중요한지:** 공급자의 자체 평가와 별도로 Artificial Analysis도 자체 종합 지표에서 Grok 5의 점수가 Grok 4.7보다 높았다고 보고했습니다.<a href="#source-5">[5]</a> 해당 시험의 결과이며 모든 실제 업무에서의 우위를 뜻하지 않습니다.

<p class="news-source"><a href="https://spacexsi.com/news/grok-5">SpaceX Super Intelligence · Introducing Grok 5</a><br><span class="source-published">게시: 2026-12-31 (시각 미공개)</span></p>

<p class="news-source"><a href="https://artificialanalysis.ai/articles/grok-5">Artificial Analysis · Grok 5 scores 60 on the Artificial Analysis Intelligence Index, in line with Gemini 4 Neon (xhigh) and behind only Anthropic and OpenAI models</a><br><span class="source-published">게시: 2026-12-31 (시각 미공개)</span></p>

### River-1-Base, 학습된 모델 파일 공개

**River AI는 12월 31일 River-1-Base를 공개하고 Hugging Face에서 파일을 내려받을 수 있도록 했습니다.**<a href="#source-2">[2]</a><a href="#source-3">[3]</a>

- **달라진 점:** <span id="def-open-weights">공개 가중치는 모델이 학습한 내부 값이 담긴 파일을 내려받을 수 있게 공개하는 방식입니다.</span><a href="#source-2">[2]</a><a href="#source-3">[3]</a> River AI에 따르면 이 모델을 바탕으로 만든 모델의 이름에는 ‘River’를 포함해야 합니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 개발팀이 공개한 가중치 파일은 약 5.32TB입니다.<a href="#source-3">[3]</a> 파일을 내려받을 수 있다는 사실과 이를 직접 운영하기 쉽다는 판단은 구분해야 합니다.

<span id="def-base-model">기본 모델은 사전학습을 마쳤지만 지시 응답에 맞춘 추가 조정을 거치지 않은 모델입니다.</span><a href="#source-2">[2]</a> River AI는 이번 공개본을 기본 모델로 설명했습니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://river.ai/river-1-base">River AI · Introducing River-1-Base</a><br><span class="source-published">게시: 2026-12-31 (시각 미공개)</span></p>

<p class="news-source"><a href="https://huggingface.co/riverai-org/River-1-Base">River AI · River-1-Base</a><br><span class="source-published">게시: 확인 필요 · 본문 사건일: 2026-12-31</span></p>

### Gemini 3.8 Flash, 출시 특가 종료

**Google의 Gemini API 가격표에 따르면 Gemini 3.8 Flash의 표준 유료 단가는 1월 1일부터 100만 토큰당 입력 0.75달러에서 1.50달러로, 출력 3.75달러에서 7.50달러로 바뀝니다.**<a href="#source-4">[4]</a>

- **달라진 점:** 9월 출시 때 안내한 특가가 끝난 것입니다.<a href="#source-6">[6]</a><a href="#source-4">[4]</a> <span id="def-token">토큰은 모델이 텍스트를 처리하고 API 사용량을 계산할 때 쓰는 단위입니다.</span><a href="#source-4">[4]</a>
- **왜 중요한지:** 같은 양의 입력과 출력에 표준 유료 단가를 적용하면 해당 비용은 두 배가 됩니다.<a href="#source-4">[4]</a> 무료 등급이나 저장·재사용을 위한 별도 요금까지 같은 방식으로 계산한 것은 아닙니다.<a href="#source-4">[4]</a>

<p class="news-source"><a href="https://aistudio.google.com/docs/pricing">Google AI for Developers · Gemini API Pricing</a><br><span class="source-published">게시: 확인 필요 · 본문 사건일: 2027-01-01</span></p>

<p class="news-source"><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber">Google · Introducing Gemini 3.8 Flash and 3.8 Flash Cyber</a><br><span class="source-published">게시: 2026-09-02 (시각 미공개)</span></p>

## 기타 뉴스

- **콜로라도, 자동화된 주요 결정에 쓰이는 기술의 문서 제공 요건 적용:** 주 의회는 1월 1일부터 채용·대출 등 개인에게 중요한 결정을 실질적으로 좌우하는 도구의 개발자가 이용 목적과 한계 등을 운영자에게 제공하도록 정했습니다.<a href="#source-7">[7]</a> <span id="def-admt">자동화 의사결정 기술(ADMT)은 개인정보를 처리해 판단에 쓰이는 예측·점수·추천 등을 만드는 기술입니다.</span><a href="#source-7">[7]</a>

  <p class="news-source"><a href="https://leg.colorado.gov/bills/sb26-189">Colorado General Assembly · SB26-189 Automated Decision-Making Technology</a><br><span class="source-published">게시: 확인 필요 · 본문 사건일: 2027-01-01</span></p>

## AI 트렌드와 변화 신호

- **모델을 써 보는 방식의 차이:** Grok 5는 신청 후 접근하는 베타이고, River-1-Base는 파일을 받아 직접 운영할 수 있는 공개본입니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-3">[3]</a> 두 발표에서 ‘공개’가 뜻하는 이용 범위는 다릅니다.
- **전날 대비:** 전날에는 Qwen의 이미지·음성 작업 방식과 LLaDA 공개를 다뤘습니다. 이번에는 두 모델의 이용 경로와 기존 API의 유료 단가 변경을 확인했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-4">[4]</a>

## 조사 한계

- 수집 마감은 2027-01-02 06:03 KST입니다. 최근 24시간을 우선했고, 그 밖의 72시간 이내 미보도 발표는 원래 날짜를 유지했습니다. 네 공식 발표 목록을 직접 확인했으나 일부는 최신 항목의 개별 날짜나 전체 기간을 확인할 수 없었습니다.
- 모델 성능은 공개 평가의 범위로 제한했습니다. API 요금은 공식 가격표 기준이며 실제 청구액은 확인하지 않았습니다.<a href="#source-4">[4]</a>

## Sources

<p id="source-1" markdown="0">[1] <a href="https://spacexsi.com/news/grok-5">SpaceX Super Intelligence · Introducing Grok 5</a></p>

<p id="source-2" markdown="0">[2] <a href="https://river.ai/river-1-base">River AI · Introducing River-1-Base</a></p>

<p id="source-3" markdown="0">[3] <a href="https://huggingface.co/riverai-org/River-1-Base">River AI · River-1-Base</a></p>

<p id="source-4" markdown="0">[4] <a href="https://aistudio.google.com/docs/pricing">Google AI for Developers · Gemini API Pricing</a></p>

<p id="source-5" markdown="0">[5] <a href="https://artificialanalysis.ai/articles/grok-5">Artificial Analysis · Grok 5 scores 60 on the Artificial Analysis Intelligence Index, in line with Gemini 4 Neon (xhigh) and behind only Anthropic and OpenAI models</a></p>

<p id="source-6" markdown="0">[6] <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber">Google · Introducing Gemini 3.8 Flash and 3.8 Flash Cyber</a></p>

<p id="source-7" markdown="0">[7] <a href="https://leg.colorado.gov/bills/sb26-189">Colorado General Assembly · SB26-189 Automated Decision-Making Technology</a></p>
