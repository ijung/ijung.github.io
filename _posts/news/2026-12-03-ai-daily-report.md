---
title: "AI 데일리 리포트 — 2026-12-03"
date: "2026-12-03 06:00:39 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-03/
---

검수 기준: 2026-12-03 06:05 KST

## 30초 브리핑

- OpenAI가 지속적인 일을 맡기는 개인 비서 dots를 ChatGPT Plus에 전 세계 제공한다고 발표했습니다.<a href="#source-1">[1]</a>
- Google은 실시간 음성·통역 모델 Gemini 4 Live와 Live Translate를 발표하고 앱·개발자 도구에 순차 제공하기 시작했습니다.<a href="#source-2">[2]</a>
- Anthropic은 AWS가 실행 환경과 진행 상태 저장을 운영하는 Claude Managed Agents의 Bedrock 공개 미리보기를 발표했습니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### ChatGPT Plus에도 dots 제공, 결제 기능은 미국으로 제한

**OpenAI가 먼저 요청하지 않아도 지속적인 업무를 살피는 개인 비서 dots의 이용 범위를 Plus까지 넓혔습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** Plus·Pro·Business Standard·Business Premium에서 전 세계 이용할 수 있고 Enterprise에서는 기본 활성화된다고 안내했습니다.<a href="#source-1">[1]</a> 작업 진행 상황과 결과를 확인하는 화면도 제공합니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 단발성 대화에서 반복 업무를 맡기고 진행 상황을 확인하는 이용 방식으로 선택지가 넓어진다는 의미가 있습니다.<a href="#source-1">[1]</a> 다만 결제용 ChatGPT Wallet은 미국 Plus·Pro 대상이며, 구매마다 사용자 검토와 승인이 필요합니다.<a href="#source-1">[1]</a>
- **이용 조건:** Plus·Pro·Business에는 일시적으로 확대된 사용량이 포함되지만, dots가 시작한 Codex·ChatGPT Work 작업은 기존 사용량 한도에 계산됩니다.<a href="#source-1">[1]</a> 전 세계 dots 제공을 모든 연계 기능의 국내 제공으로 해석해서는 안 됩니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://openai.com/index/bringing-dots-to-more-people-in-chatgpt">OpenAI · Bringing dots to more people in ChatGPT</a><br><span class="source-published">게시: 2026-12-02 · 시각 미공개</span></p>

### Gemini 4 Live·Live Translate 공개, 대화와 실시간 통역 개선

**Google은 실시간 음성 대화용 Gemini 4 Live와 음성 통역용 Live Translate의 배포를 시작했다고 발표했습니다.**<a href="#source-2">[2]</a>

<p id="def-proactive-video">proactive video는 실시간 카메라·화면을 분석하다 장면이 바뀌면 질문을 기다리지 않고 먼저 말하는 이번 발표의 기능입니다.<a href="#source-2">[2]</a></p>

- **달라진 점:** Google은 Gemini 4 Live가 이전 Gemini 3.8 Live보다 첫 음성이 나오는 대기 시간을 줄였다고 설명했습니다.<a href="#source-2">[2]</a> proactive video는 AI Studio에서 켤 수 있으며 Gemini Live API에서는 미리보기입니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 음성으로 요청한 뒤 결과를 기다리는 데 그치지 않고, 화면 변화를 알아채거나 작업 도중 대화로 방향을 바꾸는 도구로 확장된다는 의미가 있습니다.<a href="#source-2">[2]</a> Antigravity에서는 작업 중 음성 개입을 지원하되 중요한 동작은 클릭 승인을 요구한다고 안내했습니다.<a href="#source-2">[2]</a>
- **제공 상태:** Gemini 앱·번역·Meet 등에 순차 적용되며 개발자용 Gemini 4 Live는 미리보기입니다.<a href="#source-2">[2]</a> 기업용 Gemini for business API는 제공 예정으로 구분했습니다.<a href="#source-2">[2]</a> 속도·정확도 개선은 Google 자체 발표이며 독립 실측 결과가 아닙니다.

<p class="news-source"><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate">Google · Introducing Gemini 4 Live and Gemini 4 Live Translate</a><br><span class="source-published">게시: 2026-12-03 02:00 KST</span><br><span class="source-modified">수정: 2026-12-03 03:29 KST</span></p>

### Claude Managed Agents, Amazon Bedrock 공개 미리보기

**Anthropic이 장시간 실행하는 Claude 에이전트의 실행 환경과 진행 상태 저장을 AWS가 운영하는 서비스를 발표했습니다.**<a href="#source-3">[3]</a>

<p id="def-managed-agent">관리형 에이전트는 이 발표에서 개발팀이 에이전트를 만들고 AWS가 실행 환경과 진행 상태 저장 서비스를 운영하는 방식입니다.<a href="#source-3">[3]</a></p>

- **달라진 점:** Claude Managed Agents for Amazon Bedrock이 공개 미리보기로 제공되며, 기존 AWS 접근 관리와 활동 기록 체계를 활용할 수 있다고 안내했습니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 긴 작업을 수행하는 에이전트를 만들 때 직접 마련해야 했던 운영 구성요소 일부를 서비스로 맡길 수 있다는 의미가 있습니다.<a href="#source-3">[3]</a> 공개 미리보기는 정식 제공 완료와 구분해야 합니다.<a href="#source-3">[3]</a>
- **전날 보도와 구분:** 고객 데이터센터에서 Claude를 실행하는 AI Factories 소식은 전날 보도와 같은 사건이므로 새 출시로 반복하지 않았습니다. 이번에는 공식 원문으로 확인한 Bedrock 관리형 실행 미리보기를 중심으로 정리했습니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws">Anthropic · New ways to build with Claude on AWS</a><br><span class="source-published">게시: 2026-12-02 · 시각 미공개</span></p>

## 기타 뉴스

<ul>
<li><strong>GitHub, 모델별 AI 처리량 조회 제공</strong> — AI 사용량 조회 API에 가격·할인 조정 전 모델별 처리량이 추가됐습니다.<a href="#source-4">[4]</a> 일반적으로 12월 1일 사용분부터 집계하며, 수집 시작 전 기간의 0은 실제 사용량이 없다는 뜻이 아닙니다.<a href="#source-4">[4]</a>
<p id="def-token">토큰은 이 사용량 보고에서 모델에 입력되거나 모델이 출력한 처리량을 세는 단위이며, 청구 금액 자체와는 다릅니다.<a href="#source-4">[4]</a></p>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api">GitHub · Per-model token breakdown in the AI usage REST API</a><br><span class="source-published">게시: 2026-12-03 03:22 KST</span></p>
</li>
<li><strong>‘모두의 AI’ 15일 출시·이용자 비용 부담 없는 방침 재확인</strong> — 뉴스1은 배경훈 부총리가 12월 2일 기존 방침과 출시 일정을 유지한다고 밝혔다고 보도했습니다.<a href="#source-5">[5]</a> 이미 출시된 서비스가 아니며 정식·베타 형태는 확정된 것으로 단정하지 않습니다.<a href="#source-5">[5]</a>
<p class="news-source"><a href="https://www.news1.kr/it-science/internet-platform/6373448">뉴스1 · 배경훈 부총리 &quot;모두의 AI 무료 정책 변함없어…15일 출시&quot;</a><br><span class="source-published">게시: 2026-12-02 14:33 KST</span><br><span class="source-modified">수정: 2026-12-02 17:34 KST</span></p>
</li>
<li><strong>EU 금융 감독당국, AI 업체 직접 감독 가능성 언급</strong> — Reuters 전재 보도는 감독당국자들이 향후 AI 업체의 중요 기술 공급자 지정 가능성을 언급했으나 시한은 제시하지 않았다고 전했습니다.<a href="#source-6">[6]</a> OpenAI·Anthropic이 이미 지정됐다는 발표는 아닙니다.<a href="#source-6">[6]</a>
<p id="def-dora">DORA는 EU 금융 감독당국이 금융 부문에 중요한 기술 공급자를 지정하고 직접 감독할 수 있도록 하는 디지털 운영 복원력 규정입니다.<a href="#source-6">[6]</a></p>
<p class="news-source"><a href="https://www.globalbankingandfinance.com/ai-companies-likely-come-eu-financial-supervision-regulators">Global Banking &amp; Finance Review · AI companies will likely come under EU financial supervision, regulators say</a><br><span class="source-published">게시: 2026-12-03 02:10 KST</span><br><span class="source-modified">수정: 2026-12-03 02:13 KST</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **관찰 신호 — 먼저 움직이되 승인 경계 유지:** dots의 구매 승인과 Gemini의 중요 동작 클릭 승인은 능동적인 보조 기능과 사용자 통제를 함께 설계하는 사례입니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 시장 전체 안전성이 입증됐다는 의미는 아닙니다.
- **관찰 신호 — 실행과 사용량의 운영 가시성:** Claude의 관리형 실행과 GitHub의 모델별 처리량 조회는 모델 선택 외에 실행 인프라·사용량 관리도 제품 기능이 되는 사례입니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a> 처리량을 비용 절감률로 바꾸어 해석하지 않습니다.
- **전날 대비:** 전날 보고서의 모델 자체 실행·연구용 근거 추적 도구에서, 이번에는 개인 비서의 이용 범위 확대와 실시간 음성 상호작용으로 중심이 옮겨졌습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a> 이는 오늘 선별한 발표의 변화이며 시장 전체 관심도 상승·하락을 측정한 결과는 아닙니다.

## 조사 한계

- 수집 마감은 2026-12-03 06:05:46 KST입니다. 최근 24시간을 우선하고 최대 72시간 안의 미보도 중요 발표를 검토했습니다.
- 네 공식 목록을 직접 읽었으나 첫 화면·월 단위 날짜·목록 내 상충 표기로 전체 기간의 누락 여부는 확정하지 못했습니다. Anthropic 목록 머리의 날짜를 기존 모델의 새 출시일로 간주하지 않았습니다.
- 기업 자료는 공식 기능·제공 안내를 확인한 것이며 성능·안전성을 독립 시험하지 않았습니다. 국내 정책은 뉴스1 취재, EU 감독 논의는 Global Banking & Finance Review의 Reuters 전재 기준이며 정부·감독당국 원문을 추가 확보하지 못했습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://openai.com/index/bringing-dots-to-more-people-in-chatgpt">OpenAI · Bringing dots to more people in ChatGPT</a></p>

<p id="source-2" markdown="0">[2] <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate">Google · Introducing Gemini 4 Live and Gemini 4 Live Translate</a></p>

<p id="source-3" markdown="0">[3] <a href="https://claude.com/resources/articles/new-ways-to-build-with-claude-on-aws">Anthropic · New ways to build with Claude on AWS</a></p>

<p id="source-4" markdown="0">[4] <a href="https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api">GitHub · Per-model token breakdown in the AI usage REST API</a></p>

<p id="source-5" markdown="0">[5] <a href="https://www.news1.kr/it-science/internet-platform/6373448">뉴스1 · 배경훈 부총리 &quot;모두의 AI 무료 정책 변함없어…15일 출시&quot;</a></p>

<p id="source-6" markdown="0">[6] <a href="https://www.globalbankingandfinance.com/ai-companies-likely-come-eu-financial-supervision-regulators">Global Banking &amp; Finance Review · AI companies will likely come under EU financial supervision, regulators say</a></p>
