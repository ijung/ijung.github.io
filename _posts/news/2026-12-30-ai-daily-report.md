---
title: "AI 데일리 리포트 — 2026-12-30"
date: "2026-12-30 06:13:30 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-30/
---

검수 기준: 2026-12-30 06:13 KST

## 30초 브리핑

- 카카오는 ‘하츠’를 선정된 소수 이용자에게 순차 시험 제공한다고 밝혔습니다.<a href="#source-1">[1]</a>
  메시지 전송·송금은 이용자 확인을 거쳐 실행하는 방식입니다.<a href="#source-2">[2]</a>
- MiniCPM-o 5.5의 모델 가중치 공개를 확인했습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>
  기존 서비스 호출뿐 아니라 직접 실행하는 선택지가 생겼다는 의미가 있습니다.<a href="#source-4">[4]</a>
- Dexmal은 추론과 로봇 동작 제어를 결합한 DM1-Flash를 소개하고 가중치·실행 코드 공개를 밝혔습니다.<a href="#source-5">[5]</a>
  12월 28일 발표를 이번에 확인한 소식입니다.<a href="#source-5">[5]</a>

## 오늘의 주요 AI 뉴스

### 카카오 ‘하츠’, 카카오톡 안에서 비공개 시험 제공

**카카오는 12월 29일 오후부터 개인용 AI 비서 ‘하츠’의 비공개 시험을 순차 진행한다고 밝혔습니다.**<a href="#source-1">[1]</a><a href="#source-2">[2]</a>

- **달라진 점:** 별도 앱 설치 없이 카카오톡 화면에서 호출해 메시지 요약·작성과 일정 관리 등을 요청하는 서비스입니다.<a href="#source-1">[1]</a>
  <span id="def-ai-agent">이 기사에서 AI 에이전트는 이용자의 요청에 따라 메시지 전송이나 일정 관리 같은 앱 기능을 수행하는 AI 비서입니다.</span><a href="#source-1">[1]</a><a href="#source-2">[2]</a>
  메시지 전송·읽음 처리·통화 발신·송금은 이용자가 확인해야 실행된다고 보도됐습니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 답변을 받는 기능에서 실제 앱 작업을 맡기는 기능으로 이용 범위가 넓어진다는 의미가 있습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>
  다만 선정된 소수 이용자 대상이며, 전체 이용자에게 정식 출시된 상태는 아닙니다.<a href="#source-1">[1]</a>
  카카오가 제시한 정식 출시 계획은 2027년 상반기입니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://www.yna.co.kr/view/AKR20261229089500017">연합뉴스 · 카카오 AI비서 &#x27;하츠&#x27; 비공개테스트 개시…내년 상반기 공식출시</a><br><span class="source-published">게시: 2026-12-29 11:48 KST</span></p>

<p class="news-source"><a href="https://biz.chosun.com/it-science/ict/2026/12/29/ZW6CE6NM3RH75OVJBZ54N4EUTM">조선비즈 · 카카오 AI 에이전트 ‘하츠’ 비공개 테스트 시작… 내년 상반기 정식 출시</a><br><span class="source-published">게시: 2026-12-29 13:20 KST</span><br><span class="source-modified">수정: 2026-12-29 13:21 KST</span></p>

### MiniCPM-o 5.5, 모델 가중치 공개로 직접 실행 경로 확대

**OpenBMB의 공식 모델 카드에서 MiniCPM-o 5.5의 가중치와 코드가 Apache License 2.0으로 공개됐음을 확인했습니다.**<a href="#source-3">[3]</a>

- **달라진 점:** OrcaRouter는 한국 시각 12월 30일 새벽 가중치 공개를 확인했으며, 기존 서비스 호출만 가능했던 단계가 바뀌었다고 보도했습니다.<a href="#source-4">[4]</a>
  <span id="def-open-weights">가중치 공개는 학습된 모델의 매개변수를 내려받아 직접 실행할 수 있도록 제공하는 방식입니다.</span><a href="#source-3">[3]</a><a href="#source-4">[4]</a>
  이번에 읽은 공식 모델 카드에는 가중치와 실행 안내가 실려 있습니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 실시간 대화와 도구 실행을 자체 환경에서 검토할 수 있는 경로가 생겼다는 의미가 있습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>
  <span id="def-full-duplex">이 모델의 전이중 상호작용은 영상·음성을 계속 받아들이면서 말하기와 도구 실행을 함께 진행하는 방식입니다.</span><a href="#source-3">[3]</a>
  성능·메모리 절감 수치는 개발사 자체 평가이므로 독립 실측 결과로 소개하지 않았습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

공개일은 OrcaRouter의 확인 보도 기준입니다. 공식 모델 카드의 최초 게시일과 실제 모델 실행 결과는 확인하지 않았습니다.

<p class="news-source"><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">OpenBMB · openbmb/MiniCPM-o-5_5</a><br><span class="source-published">게시: 확인 필요 (가중치 공개 시점: 2026-12-30 새벽 KST, OrcaRouter 확인 보도 기준)</span></p>

<p class="news-source"><a href="https://www.orcarouter.ai/blog/minicpm-o-5-5-open-weights">OrcaRouter · MiniCPM-o 5.5 Open Weights: 35B-A3B Agent, Apache 2.0</a><br><span class="source-published">게시: 2026-12-30 00:33 KST</span></p>

### Dexmal DM1-Flash, 추론과 로봇 동작 제어를 한 모델로 통합

**Dexmal 연구진은 DM1-Flash가 추론과 정밀 동작 제어를 결합한 로봇 모델이라고 설명하고, 가중치와 실행 코드 공개를 밝혔습니다.**<a href="#source-5">[5]</a>

- **달라진 점:** 문자 인식·논리 추론·작업 계획과 실제 조작, 동작 오류 수정을 함께 다루도록 설계했다고 설명했습니다.<a href="#source-5">[5]</a>
  논문 최초 제출은 12월 28일이며, 이번 보고서에서 뒤늦게 확인한 발표입니다.<a href="#source-5">[5]</a>
- **왜 중요한지:** 로봇에게 무엇을 할지 판단하게 하는 기능과 어떻게 움직일지 제어하는 기능을 함께 다룬다는 의미가 있습니다.<a href="#source-5">[5]</a>
  성능은 연구진 자체 평가이며, 공개 코드의 실행이나 다른 로봇에서의 재현까지 확인한 것은 아닙니다.

<p class="news-source"><a href="https://arxiv.org/abs/2612.44337">Dexmal · arXiv · [2612.44337] DM1-Flash: Towards Dexterous Intelligence</a><br><span class="source-published">게시: 2026-12-28 15:43 KST</span></p>

## 기타 뉴스

- **‘찾아가는 AI 교육’ 도입 제안:** 이재명 대통령은 12월 29일 국무회의에서 ‘모두의 AI’를 통한 독자 생태계 구축을 강조하고, 일자리 사업과 연계해 학교·경로당 등을 찾아가는 AI 교육 방안을 검토하도록 제안했습니다.<a href="#source-6">[6]</a><a href="#source-7">[7]</a>
  새 교육 사업의 시행 확정이나 예산 확정 발표는 아닙니다.

  <p class="news-source"><a href="https://www.yna.co.kr/view/AKR20261229076000001">연합뉴스 · 李대통령 &quot;AI, 핵무기에 비교하기도…독자적 생태계 만들어야&quot;</a><br><span class="source-published">게시: 2026-12-29 11:20 KST</span><br><span class="source-modified">수정: 2026-12-29 11:23 KST</span></p>

  <p class="news-source"><a href="https://www.m-economynews.com/news/article.html?no=74932">M이코노미뉴스 · 李대통령 “직장인 스텔스 증세 막겠다”...소득세 물가연동제 추진</a><br><span class="source-published">게시: 2026-12-29 17:34 KST</span></p>

## AI 트렌드와 변화 신호

- **대화에서 실행으로:** 하츠는 카카오톡 작업을, MiniCPM-o 5.5는 실시간 대화 중 도구 실행을 다룹니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a>
  답변 품질뿐 아니라 실행 범위와 이용자 확인 절차를 구분해 볼 필요가 있다는 의미가 있습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a>
- **제공 상태를 구분하는 날입니다:** 하츠의 제한된 시험 제공과 MiniCPM-o 5.5의 가중치 공개는 서로 다른 변화입니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a><a href="#source-4">[4]</a>
  제품 소개만으로 전체 이용자 제공이나 일반 기기에서의 실행을 보장하지는 않습니다.
- **전날 대비:** 전날 원문 검증을 마치지 못했던 하츠의 시험 제공 발표를 이번에 확인했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>
  한국 AI 정책은 전날의 방향 설명에 이어 대통령의 현장 교육 검토 제안이 추가됐지만, 시행 확정으로 해석하지 않았습니다.<a href="#source-6">[6]</a><a href="#source-7">[7]</a>

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간 안의 미보도 발표를 보완했습니다. DM1-Flash는 12월 28일 발표의 후속 확인이며, 전날 다룬 중국 법안과 Claude 장애를 새 사건으로 반복하지 않았습니다.
- 공식 발표 목록 네 곳을 직접 읽었지만 일부는 첫 화면이나 월 단위 날짜만 확인됐습니다. 시장 전체의 신규 발표 부재나 이전 미확인 구간의 해소를 보장하지 않습니다.
- 하츠는 카카오 발표를 전하는 연합뉴스·조선비즈 보도를 대조했으며, 실제 이용 시험은 하지 않았습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>
  MiniCPM-o 5.5의 공개 시점은 상업적 모델 중개업체 OrcaRouter의 확인 보도를 보조 근거로 삼았습니다.<a href="#source-4">[4]</a>
  로봇·모델 성능의 독립 재현과 투자·파트너십 후보의 추가 검증은 마치지 못했습니다.
- ZDNet 원문 추출 두 건은 차단돼 다른 보도로 대체했습니다. Kimi의 새로운 API 제공 여부와 Claude 데스크톱 정보 수집 논란은 핵심 원자료 검증이 부족해 뉴스로 확정하지 않았습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://www.yna.co.kr/view/AKR20261229089500017">연합뉴스 · 카카오 AI비서 &#x27;하츠&#x27; 비공개테스트 개시…내년 상반기 공식출시</a></p>

<p id="source-2" markdown="0">[2] <a href="https://biz.chosun.com/it-science/ict/2026/12/29/ZW6CE6NM3RH75OVJBZ54N4EUTM">조선비즈 · 카카오 AI 에이전트 ‘하츠’ 비공개 테스트 시작… 내년 상반기 정식 출시</a></p>

<p id="source-3" markdown="0">[3] <a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">OpenBMB · openbmb/MiniCPM-o-5_5</a></p>

<p id="source-4" markdown="0">[4] <a href="https://www.orcarouter.ai/blog/minicpm-o-5-5-open-weights">OrcaRouter · MiniCPM-o 5.5 Open Weights: 35B-A3B Agent, Apache 2.0</a></p>

<p id="source-5" markdown="0">[5] <a href="https://arxiv.org/abs/2612.44337">Dexmal · arXiv · [2612.44337] DM1-Flash: Towards Dexterous Intelligence</a></p>

<p id="source-6" markdown="0">[6] <a href="https://www.yna.co.kr/view/AKR20261229076000001">연합뉴스 · 李대통령 &quot;AI, 핵무기에 비교하기도…독자적 생태계 만들어야&quot;</a></p>

<p id="source-7" markdown="0">[7] <a href="https://www.m-economynews.com/news/article.html?no=74932">M이코노미뉴스 · 李대통령 “직장인 스텔스 증세 막겠다”...소득세 물가연동제 추진</a></p>
