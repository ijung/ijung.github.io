---
title: "AI 데일리 리포트 — 2026-11-29"
date: "2026-11-29 06:00:40 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-11-29/
---

검수 기준: 2026-11-29 06:06 KST

## 30초 브리핑

- Liquid AI가 d1.3-ultra를 출시하고, 선택지 순위 매기기와 이미지·음성에서 숫자·날짜 읽기를 추가했다고 발표했습니다.<a href="#source-1">[1]</a>
- 회사 발표상 Liquid Console에서 이용할 수 있지만, OpenRouter·Vercel 지원은 예고 단계입니다.<a href="#source-1">[1]</a>

## 오늘의 주요 AI 뉴스

### Liquid AI, 답을 고르고 순서를 정하는 d1.3-ultra 출시

**Liquid AI가 결정 작업용 모델 d1.3-ultra를 공개하며 순위 매기기와 음성·이미지 정보 추출을 확장했습니다.**<a href="#source-1">[1]</a>

<span id="def-decision-model">결정 모델은 긴 답변을 생성하는 대신 정해진 선택지별 확률을 반환하도록 설계한 AI 모델입니다.</span><a href="#source-2">[2]</a>

- **달라진 점:** <span id="def-rankings">이번 발표의 Rankings는 선택지 전체를 순서대로 정렬하거나 상위 일부를 반환하는 기능입니다.</span><a href="#source-1">[1]</a> 회사는 이미지·음성에 담긴 숫자와 날짜를 읽고, 음성에서 특정 내용의 시작·종료 시점을 찾는 기능도 추가했다고 설명했습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 자유로운 글쓰기보다 문의 분류·우선순위 지정·문서 정보 추출처럼 답의 형태가 정해진 업무를 겨냥한 업데이트입니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 범용 대화 모델 전체를 대체한다는 의미는 아닙니다.<a href="#source-2">[2]</a>

**제공 상태:** 회사는 Liquid Console 제공을 발표했으며, OpenRouter·Vercel은 아직 “soon”으로 안내했습니다.<a href="#source-1">[1]</a> 현재 공식 문서의 최신 모델 목록에는 d1.2-ultra가 남아 있어, 새 버전의 상세 이용 조건은 추가 확인이 필요합니다.<a href="#source-2">[2]</a>

Artificial Analysis의 별도 결정 작업 평가에서도 상위권으로 분류됩니다.<a href="#source-3">[3]</a> 다만 회사가 설명한 음성 기능이나 실제 업무 전체의 안전성을 독립 검증한 결과로 확대하지 않습니다. 성능 개선과 입력에 심어진 지시를 데이터로 취급한다는 설명은 회사 자체 주장입니다.<a href="#source-1">[1]</a>

발표는 11월 27일 UTC이며, 한국 시각으로는 11월 28일입니다. 이번 회차에 뒤늦게 확인한 출시이며 오늘 발표로 집계하지 않았습니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://x.com/liquidai/status/2126374995399975380">Liquid AI · d1.3-ultra 출시 발표</a><br><span class="source-published">게시: 2026-11-28 02:57 KST</span></p>
<p class="news-source"><a href="https://docs.liquid.ai/lfm/models/decision-models">Liquid AI · Decision Models</a><br><span class="source-published">게시: 확인 필요</span><br><span class="source-modified">수정: 2026-11-17 09:46 KST</span></p>
<p class="news-source"><a href="https://artificialanalysis.ai/decision-models/d1-3-ultra">Artificial Analysis · d1.3-ultra</a><br><span class="source-published">게시: 확인 필요</span></p>

## AI 트렌드와 변화 신호

- **생성과 결정을 구분합니다:** 긴 문장 생성이 필요한 업무와, 선택·분류·정보 추출이 필요한 업무를 다른 모델에 맡기는 접근을 보여줍니다.<a href="#source-2">[2]</a> 이번 사례만으로 시장 전체의 관심도 상승을 단정하지 않습니다.
- **전날 대비:** 전날 다룬 GPT-6.2 사용량 계산 수정, Claude Duet 인도 확대, Private Inference 시험과는 별개로 결정 모델의 새 버전을 확인했습니다.<a href="#source-1">[1]</a> 출시 발표와 문서 반영, 다른 플랫폼의 지원 완료는 구분해야 합니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>

## 조사 한계

- 수집 기준은 2026-11-29 06:03:44 KST입니다. 최근 24시간을 우선 확인하고, 최대 72시간 안의 미보도 발표를 함께 검토했습니다. 검증된 출시 한 건만 선별했습니다.
- OpenAI·Anthropic·Google DeepMind·GitHub 공식 목록을 직접 읽었지만, 첫 화면 범위와 날짜 표시 불일치·월 단위 표기 때문에 전체 기간의 누락 여부는 확정하지 못했습니다. 다른 출시·정책 후보는 시점이나 원자료 확인이 부족해 제외했습니다.
- Liquid AI의 기능·제공 상태는 공식 발표 기준이며 실제 제품을 시험하지 않았습니다. 공식 문서와 독립 평가 페이지의 최초 게시일은 확인하지 못했습니다. 필요한 용어는 본문에서 설명했으며, 이해에 도움이 되는 권리 확인 미디어는 별도로 채택하지 않았습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://x.com/liquidai/status/2126374995399975380">Liquid AI · d1.3-ultra 출시 발표</a></p>

<p id="source-2" markdown="0">[2] <a href="https://docs.liquid.ai/lfm/models/decision-models">Liquid AI · Decision Models</a></p>

<p id="source-3" markdown="0">[3] <a href="https://artificialanalysis.ai/decision-models/d1-3-ultra">Artificial Analysis · d1.3-ultra</a></p>
