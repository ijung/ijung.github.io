---
title: "AI 데일리 리포트 — 2026-12-02"
date: "2026-12-02 06:00:39 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-02/
---

검수 기준: 2026-12-02 06:06 KST

## 30초 브리핑

- Amazon이 소프트웨어 개발·업무용 AI 모델 Ergo를 공개하고, 자체 장비에서 실행할 수 있도록 모델 가중치를 배포한다고 발표했습니다.<a href="#source-1">[1]</a>
- OpenAI는 AWS에서 장기 작업용 관리형 에이전트를 공개 미리보기로 제공하고, 보안 모델 이용 범위를 넓혔다고 발표했습니다.<a href="#source-2">[2]</a>
- Google은 Antigravity에 논문 데이터 수집·인용 검증 기능을 추가했습니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### Amazon Ergo 공개, 클라우드 이용과 자체 실행을 함께 제공

**Amazon이 개발·다단계 업무를 위한 AI 모델 Ergo를 발표하고, Amazon Bedrock 이용과 모델 다운로드를 함께 안내했습니다.**<a href="#source-1">[1]</a>

<p id="def-agent">AI 에이전트는 목표에 따라 여러 단계의 작업을 자율적으로 수행하는 소프트웨어입니다.<a href="#source-1">[1]</a></p>

<p id="def-openweights">오픈웨이트는 사용자가 모델의 가중치를 받아 자체 하드웨어에서 실행하거나 맞춤화할 수 있도록 공개하는 방식입니다.<a href="#source-1">[1]</a></p>

- **달라진 점:** 공식 안내는 자체 장비 실행과 기존 코딩 도구 연결을 지원한다고 명시했습니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 이용자가 클라우드 서비스 호출만이 아니라 모델을 직접 운영하는 방식도 선택할 수 있다는 의미가 있습니다.<a href="#source-1">[1]</a> ‘빠르고 저렴하다’는 비교 평가는 Amazon의 자체 주장이며, 이번 보고서에서는 성능 우열이나 비용 절감률을 확정하지 않습니다.

<p class="news-source"><a href="https://www.aboutamazon.com/amazon-ergo">Amazon · Introducing Amazon Ergo</a><br><span class="source-published">게시: 2026-12-02 02:45 KST</span></p>

### OpenAI·AWS, 관리형 에이전트 미리보기와 보안 모델 접근 확대

**Amazon Bedrock Managed Agents for OpenAI가 긴 작업의 맥락을 유지하는 에이전트를 만들도록 돕는 공개 미리보기로 제공됩니다.**<a href="#source-2">[2]</a>

- **달라진 점:** 자격을 충족한 AWS 고객은 Daybreak Red에서 GPT-6 Cyber를, Daybreak Blue에서 GPT-6 Sol·Luna를 이용할 수 있다고 발표했습니다.<a href="#source-2">[2]</a> GPT-6.2 Cyber의 Bedrock 제공은 아직 ‘곧 제공’ 단계입니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 같은 제휴 발표 안에서도 이미 이용 가능한 모델과 제공 예정 모델이 나뉩니다.<a href="#source-2">[2]</a> 취약점 발견·수정 검토를 연결하는 방향이며, 보안 효과를 독립 검증한 결과는 아닙니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://openai.com/index/openai-aws-reinvent-2026">OpenAI · OpenAI and AWS expand partnership at re:Invent</a><br><span class="source-published">게시: 2026-12-01 · 시각 미공개</span></p>

### Antigravity, 논문 속 데이터와 인용 근거를 확인하는 기능 추가

**Google은 Scientific Literature 플러그인에 데이터 정리와 인용 검증 기능을 제공한다고 발표했습니다.**<a href="#source-3">[3]</a>

<p id="def-curator">Dataset Curator는 논문 본문·그림·보충자료의 데이터를 모으고 각 값의 원문 위치를 연결하는 이번 발표의 기능입니다.<a href="#source-3">[3]</a></p>

<p id="def-checker">Citation Checker는 참고문헌의 존재와 인용된 논문이 실제 주장을 뒷받침하는지를 나누어 점검하는 이번 발표의 기능입니다.<a href="#source-3">[3]</a></p>

- **달라진 점:** 단순 논문 요약을 넘어 데이터의 출처 위치와 주장·참고문헌의 대응을 확인하는 작업을 제공합니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 결과만 받는 대신 근거로 돌아가 확인하는 흐름을 지원한다는 의미가 있습니다.<a href="#source-3">[3]</a> Google도 미결론 항목의 추가 검토와 사람의 전문 판단이 필요하다고 설명했습니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity">Google DeepMind · Accurate scientific data curation and citation verification with Google Antigravity</a><br><span class="source-published">게시: 2026-12-02 02:00 KST</span><br><span class="source-modified">수정: 2026-12-02 01:58 KST · 원문 메타데이터상 게시 시각보다 앞섭니다</span></p>

### CellGemma 공개, 약물 후보에 대한 세포 반응 예측 지원

**Google DeepMind가 치료 후보에 대한 세포 반응을 예측하는 연구용 모델 CellGemma와 모델 다운로드 경로를 공개했습니다.**<a href="#source-4">[4]</a>

- **달라진 점:** Google은 Apache 2.0 라이선스로 배포하며, 연구자가 단일 워크스테이션 GPU에서 가상 실험을 수행하도록 설계했다고 설명했습니다.<a href="#source-4">[4]</a>
- **왜 중요한지:** 실제 실험에 앞서 어떤 후보를 시험할지 좁히는 연구 도구라는 의미가 있습니다.<a href="#source-4">[4]</a> 발표의 실험실 개념 입증을 환자 대상 치료 효과가 확인된 것으로 해석해서는 안 됩니다.<a href="#source-4">[4]</a>

<p class="news-source"><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma">Google DeepMind · CellGemma: Predicting cell responses to help accelerate cancer research</a><br><span class="source-published">게시: 2026-12-02 02:00 KST</span></p>

## 기타 뉴스

<ul>
<li><strong>AWS Greenlight, 에이전트 규칙 적용 기능 미리보기</strong> — AWS는 자연어로 정한 규칙을 고정된 규칙으로 바꾸어 에이전트에 적용하는 Greenlight를 미리보기로 발표했습니다.<a href="#source-5">[5]</a> 회사의 안전성·보장 주장을 서비스 전체의 안전성 검증으로 받아들이지는 않습니다.
<p class="news-source"><a href="https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates">Amazon · AWS re:Invent 2026: AI innovations, AWS news and launches</a><br><span class="source-published">게시: 2026-12-01 12:31 KST</span><br><span class="source-modified">수정: 2026-12-02 01:34 KST</span></p>
</li>
<li><strong>Claude의 고객 데이터센터 제공 경로 발표</strong> — Yahoo Tech에 실린 보도는 AWS·Anthropic이 AI Factories와 Bedrock을 통한 고객 데이터센터 내 Claude 제공을 발표했다고 전했습니다.<a href="#source-6">[6]</a> 모든 고객의 현재 이용 가능 여부와 지역별 조건은 추가 확인이 필요합니다.
<p class="news-source"><a href="https://tech.yahoo.com/ai/claude/articles/aws-making-anthropic-claude-available-140000600.html">Yahoo Tech · AWS is making Anthropic Claude available on-premises for the first time</a><br><span class="source-published">게시: 2026-12-01 23:00 KST</span></p>
</li>
<li><strong>금융 AI 거래 실증·책임 규율 정비 계획 보도</strong> — 조선비즈는 금융위원회가 AI의 대리 금융 거래를 단계적으로 시험하고 행위 규범·사고 책임 체계를 마련할 계획을 발표했다고 보도했습니다.<a href="#source-7">[7]</a> 법령 개정이나 서비스 시행이 완료됐다는 의미는 아닙니다.
<p class="news-source"><a href="https://biz.chosun.com/stock/finance/2026/12/01/LUDJUA2AHJBTBPSAXJOD52OUEU">조선비즈 · 국민성장펀드, AI에 매년 10조 이상 공급… 금융권 망분리 규제도 완화</a><br><span class="source-published">게시: 2026-12-01 10:31 KST · 게시 메타데이터 기준, 본문 입력 16:00와 상충</span><br><span class="source-modified">수정: 2026-12-01 16:00 KST</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **관찰 신호 — 실행 방식의 선택:** Ergo의 자체 실행과 OpenAI의 관리형 제공은 모델 성능뿐 아니라 ‘어디서, 어떤 운영 방식으로 쓸 것인가’가 제품 선택지가 되는 사례입니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a>
- **관찰 신호 — 근거와 통제:** Antigravity의 출처 추적과 Greenlight의 규칙 적용은 결과 생성 외에 확인·통제를 제품 기능으로 제공하는 사례입니다.<a href="#source-3">[3]</a><a href="#source-5">[5]</a> 시장 전체의 관심도 상승을 측정한 결과는 아닙니다.
- **전날 대비:** 전날 다룬 Copilot 정기 실행·기존 API 요금 일정과 달리, 이번에는 새 모델 공개와 관리형 제공·연구 검증 도구의 실질 변화를 중심으로 정리했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-3">[3]</a> 핵심 키워드는 ‘자체 실행’, ‘공개 미리보기’, ‘원문 추적’입니다.

## 조사 한계

- 수집 마감은 2026-12-02 06:06:40 KST입니다. 최근 24시간을 우선하고 최대 72시간 안의 미보도 중요 발표를 검토했습니다.
- 네 공식 목록을 직접 읽었으나 첫 화면·월 단위 날짜·목록 내 상충 표기 때문에 전체 기간의 누락 여부는 확정하지 못했습니다. Anthropic 목록의 최신 날짜를 기존 모델의 새 출시일로 간주하지 않았습니다.
- 기업 발표의 기능·제공 안내를 중심으로 확인했으며, 제품을 직접 시험하거나 성능·보안·치료 효과를 검증하지 않았습니다. 국내 금융 정책은 언론 보도 기준이며 정부 원문과 시행 일정을 확인하지 못했습니다.
- 조선비즈 기사는 본문의 입력 시각과 게시 메타데이터가 다릅니다. 아래 출처에는 메타데이터의 최초 게시·수정 시각을 구분해 표시했습니다.<a href="#source-7">[7]</a>

## Sources

<p id="source-1" markdown="0">[1] <a href="https://www.aboutamazon.com/amazon-ergo">Amazon · Introducing Amazon Ergo</a></p>

<p id="source-2" markdown="0">[2] <a href="https://openai.com/index/openai-aws-reinvent-2026">OpenAI · OpenAI and AWS expand partnership at re:Invent</a></p>

<p id="source-3" markdown="0">[3] <a href="https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity">Google DeepMind · Accurate scientific data curation and citation verification with Google Antigravity</a></p>

<p id="source-4" markdown="0">[4] <a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma">Google DeepMind · CellGemma: Predicting cell responses to help accelerate cancer research</a></p>

<p id="source-5" markdown="0">[5] <a href="https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates">Amazon · AWS re:Invent 2026: AI innovations, AWS news and launches</a></p>

<p id="source-6" markdown="0">[6] <a href="https://tech.yahoo.com/ai/claude/articles/aws-making-anthropic-claude-available-140000600.html">Yahoo Tech · AWS is making Anthropic Claude available on-premises for the first time</a></p>

<p id="source-7" markdown="0">[7] <a href="https://biz.chosun.com/stock/finance/2026/12/01/LUDJUA2AHJBTBPSAXJOD52OUEU">조선비즈 · 국민성장펀드, AI에 매년 10조 이상 공급… 금융권 망분리 규제도 완화</a></p>
