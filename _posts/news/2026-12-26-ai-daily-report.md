---
title: "AI 데일리 리포트 — 2026-12-26"
date: "2026-12-26 06:00:55 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-26/
---

검수 기준: 2026-12-26 06:06 KST

## 30초 브리핑

- Tencent는 Hy4.1 flash의 가중치를 공개하고 WorkBuddy에서 컴퓨터 사용 기능을 제공한다고 설명했습니다.<a href="#source-1">[1]</a>
- Nace.AI는 Drex Max v2.5를 제공하며, `drex-latest`나 모델명 없는 요청도 새 버전으로 연결한다고 발표했습니다.<a href="#source-2">[2]</a>

## 오늘의 주요 AI 뉴스

### Tencent, Hy4.1 flash 공개…업무 문서와 컴퓨터 조작에 초점

**Tencent는 텍스트·이미지를 받아 텍스트를 생성하는 Hy4.1 flash를 공개하고, 이전 Hy4 flash보다 업무 처리와 화면 조작을 개선했다고 설명했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** <span id="def-open-weights">오픈웨이트는 모델을 직접 실행하는 데 필요한 학습된 값을 내려받아 사용할 수 있도록 공개하는 방식입니다.</span><a href="#source-1">[1]</a> 이번 모델과 경량화 버전의 가중치를 제공하며, 사용 시 Tencent Hy License를 확인할 필요가 있습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** <span id="def-computer-use">컴퓨터 사용은 AI가 웹사이트 이동·양식 입력·파일 정리 같은 화면상의 작업을 수행하는 기능입니다.</span><a href="#source-1">[1]</a> Tencent는 이를 WorkBuddy에서 제공한다고 밝혔지만, 여러 앱을 함께 다루거나 전문 업무를 처리하는 능력은 여전히 개선 중이라고 설명했습니다.<a href="#source-1">[1]</a>

문서·슬라이드·스프레드시트와 프런트엔드 제작의 개선은 회사 자체 설명이며, 이번 조사에서 직접 시험하지 않았습니다.<a href="#source-1">[1]</a> 출시일은 12월 24일로 보도됐으며, 이번 보고서에서 뒤늦게 확인한 소식입니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://huggingface.co/tencent/Hy4.1-flash">Tencent · Hy4.1 flash 모델 카드</a><br><span class="source-published">게시: 확인 필요 · 최초 게시일 미확인</span></p>
<p class="news-source"><a href="https://www.testingcatalog.com/tencent-releases-open-source-hy4-1-flash-ai-model">TestingCatalog · Hy4.1 flash 출시 보도</a><br><span class="source-published">게시: 2026-12-25 08:52 KST</span></p>

### Drex Max v2.5 제공 시작…기본 모델 연결도 새 버전으로 변경

**Nace.AI는 Drex Max v2.5의 제공을 시작하고, 최신 버전 별칭과 모델명을 지정하지 않은 요청을 v2.5로 연결한다고 발표했습니다.**<a href="#source-2">[2]</a>

- **달라진 점:** <span id="def-decision-model">의사결정 모델은 사례·질문·선택지를 입력받아 각 선택지의 확률을 돌려주는 모델입니다.</span><a href="#source-2">[2]</a> Drex Max v2.5는 텍스트와 이미지를 읽으며, 일반적인 자유 형식 답변보다 정해진 선택지의 판단에 초점을 둡니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** `drex-latest`를 쓰면 버전을 직접 바꾸지 않아도 판단 결과가 달라질 수 있습니다.<a href="#source-2">[2]</a> 기존 버전을 유지하려면 `drex-max-v2`, 새 버전을 명시하려면 `drex-max-v2.5`를 사용할 수 있습니다.<a href="#source-2">[2]</a>

요청·응답 형식은 유지되지만, 회사는 확률 기준으로 자동 처리 여부를 정하는 경우 전환 전에 실제 사례로 점검하라고 안내했습니다.<a href="#source-2">[2]</a> 발표일은 12월 24일이며, 이번 보고서에서 뒤늦게 확인했습니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://www.nace.ai/blog/drex-max-v2-5">Nace.AI · Drex Max v2.5 출시</a><br><span class="source-published">게시: 2026-12-24 · 시각 미공개</span></p>

## AI 트렌드와 변화 신호

- **답변 생성 외의 작업 제어:** 오늘 확인한 두 발표는 화면에서 일을 수행하는 기능과 정해진 선택지의 판단을 각각 다룹니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 기능의 범위·제약과 실제 업무 결과를 함께 확인하는 것이 중요하다는 의미가 있습니다.
- **전날 대비:** 전날 소개한 Copilot 예약·중단 기능과 EIM-1 후속 조사는 반복 게재하지 않았습니다. 오늘은 가중치 공개와 기본 모델 연결 변경을 새로 확인했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 두 사례만으로 시장 전체의 관심도가 상승했다고 판단하지 않았습니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간 안의 미보도 발표를 보완했습니다. 오늘 채택한 소식은 모두 12월 24일 발표이며, 오늘 발생한 사건으로 바꾸지 않았습니다.<a href="#source-3">[3]</a><a href="#source-2">[2]</a>
- 공식 목록 네 곳을 직접 확인했지만 첫 화면이나 월 단위 날짜만 보이는 구간이 있어 전체 발표의 누락 부재를 보장하지 않습니다. 이전 미확인 구간도 남아 있습니다.
- Tencent 모델 카드의 최초 게시일은 확인되지 않았습니다. 출시일은 전문 매체가 인용한 공식 발표로 보완했으며, 해당 매체의 보도는 성능을 독립 검증한 자료가 아닙니다.<a href="#source-3">[3]</a> Nace의 성능 순위·비용 우월성은 독립 측정을 대조하지 못해 싣지 않았습니다.
- 국내 보안 사고와 해외 반도체 정책·투자 후보는 원자료·발생 경위·날짜 또는 출처 연결을 충분히 대조하지 못해 제외했습니다. 해당 분야에 새 소식이 없다는 뜻은 아닙니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://huggingface.co/tencent/Hy4.1-flash">Tencent · Hy4.1-flash model card</a></p>

<p id="source-2" markdown="0">[2] <a href="https://www.nace.ai/blog/drex-max-v2-5">Nace.AI · Drex Max v2.5 ties for first on the Artificial Analysis Decision Index</a></p>

<p id="source-3" markdown="0">[3] <a href="https://www.testingcatalog.com/tencent-releases-open-source-hy4-1-flash-ai-model">TestingCatalog · Tencent releases open-source Hy4.1 flash AI model</a></p>
