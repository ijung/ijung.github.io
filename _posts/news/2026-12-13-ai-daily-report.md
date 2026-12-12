---
title: "AI 데일리 리포트 — 2026-12-13"
date: "2026-12-13 06:00:29 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-13/
---

검수 기준: 2026-12-13 06:09 KST

## 30초 브리핑

- GitHub Copilot이 분류·선택·채점용 결정 모델을 모든 요금제에 공개 미리보기로 도입했습니다.<a href="#source-1">[1]</a>
- 카카오는 텍스트·이미지·음성을 함께 이해하고 글로 답하는 Kanana-2-o-1.3b 모델 가중치를 공개했습니다.<a href="#source-2">[2]</a>
- Cloudflare Clef 2는 한 요청의 이미지 한도를 4장에서 32장으로 늘렸지만, 이미지별 개별 답변은 최대 12장 기준입니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### Copilot, 긴 대화 대신 짧은 판단을 호출하는 기능 도입

**GitHub는 Copilot의 분류·선택·채점 기능을 프로그램에서 직접 호출할 수 있도록 공개 미리보기를 시작했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** <span id="def-decision">결정 모델은 주어진 정보를 바탕으로 예·아니요, 선택지, 점수와 각 답의 확률을 반환하는 모델입니다.</span><a href="#source-1">[1]</a> Copilot SDK의 `decisions.ask`는 같은 문맥에 관한 구조화된 질문을 한 요청에 최대 32개까지 처리합니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 문의를 어느 처리 경로로 보낼지, 어떤 도구를 고를지 같은 짧은 판단을 별도 호출로 구성할 수 있다는 의미가 있습니다.<a href="#source-1">[1]</a> 대화형 모델 선택 목록에는 나타나지 않으며, 모든 Copilot 요금제에서 프로그램·비대화형 실행으로 제공됩니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk">GitHub · Decision models in GitHub Copilot</a><br><span class="source-published">게시: 2026-12-13 05:14 KST</span></p>

### 카카오, 사진과 음성을 함께 읽는 소형 Kanana 모델 공개

**카카오는 한국어·영어를 지원하는 Kanana-2-o-1.3b의 모델 가중치를 12월 11일 공개했습니다.**<a href="#source-2">[2]</a> 이번 회차에 뒤늦게 검증한 발표입니다.

- **달라진 점:** <span id="def-omni">이번 모델의 옴니모달은 텍스트·이미지·음성을 한 요청에서 함께 이해하고 텍스트로 답하는 방식입니다.</span><a href="#source-2">[2]</a> 사진을 두고 말로 질문하거나, 음성을 받아쓰고 한국어·영어 사이에서 번역하는 기능을 지원합니다.<a href="#source-2">[2]</a> 공개 모델에는 음성 생성 모듈이 포함되지 않습니다.<a href="#source-4">[4]</a>
- **왜 중요한지:** <span id="def-ondevice">온디바이스는 추론을 외부 서버가 아니라 사용자 기기 안에서 실행하는 방식입니다.</span><a href="#source-4">[4]</a> 카카오는 이를 목표로 자체 언어모델과 시각·음성 처리 모델을 통합했습니다.<a href="#source-4">[4]</a> 다만 이번 공개를 카카오톡 탑재 완료나 모든 스마트폰에서의 동작 보장으로 해석해서는 안 됩니다.

모델명은 1.3b이지만 시각·음성 처리 부분을 포함한 전체 규모는 약 15.3억 매개변수입니다.<a href="#source-2">[2]</a> 실제 모바일 기기의 속도·메모리 사용량은 직접 시험하지 않았습니다.

<p class="news-source"><a href="https://huggingface.co/kakaocorp/kanana-2-o-1.3b">Kakao · Kanana-2-o-1.3b 모델 카드</a><br><span class="source-published">게시: 확인 필요 · 본문 공개일: 2026-12-11</span></p>

<p class="news-source"><a href="https://tech.kakao.com/posts/853">카카오테크 · Kanana-2-o-1.3b 개발기</a><br><span class="source-published">게시: 2026-12-11 08:00 KST</span></p>

### Clef 2, 여러 이미지를 한 번에 판단하는 범위 확대

**Cloudflare는 결정 모델 Clef 2를 Workers AI에 출시하고 한 요청에 넣을 수 있는 이미지를 4장에서 32장으로 늘렸습니다.**<a href="#source-3">[3]</a> 12월 11일 발표를 이번 회차에 뒤늦게 검증했습니다.<a href="#source-3">[3]</a>

- **달라진 점:** 문서 여러 쪽이나 상품 사진 묶음을 한 번에 판단할 수 있지만, 이미지마다 별도 답변을 받을 때는 최대 12장을 보내도록 안내합니다.<a href="#source-3">[3]</a> 기존 API와 가격은 유지하며 공개 가중치는 Apache 2.0 라이선스로 제공합니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** Copilot의 새 기능과 마찬가지로 길게 글을 생성하는 작업과 짧은 판단을 구분하는 제품 변화입니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a> Clef 2는 텍스트·이미지를 읽지만 음성·영상은 받지 않으므로, Kanana와 같은 입력 범위로 비교할 수는 없습니다.<a href="#source-3">[3]</a>

속도·정확도 개선은 Cloudflare의 자체 평가입니다.<a href="#source-3">[3]</a> 특히 응답 시간은 입력 길이·질문 수·부하에 따라 달라진다고 명시했습니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai">Cloudflare · Introducing Clef 2: our most accurate decision model, now on Workers AI</a><br><span class="source-published">게시: 2026-12-11 · 시각 미공개</span></p>

## 기타 뉴스

<ul>
<li><strong>GPT-6.3 Astra, Copilot으로 제공 경로 확대</strong><br>GitHub는 Copilot Pro+·Max·Business·Enterprise에 GPT-6.3 Astra의 일반 제공과 점진적 배포를 발표했습니다.<a href="#source-5">[5]</a> 전날 다룬 OpenAI의 모델 출시와 구분되는 Copilot 제공 범위의 후속 변화이며, 조직 관리자의 모델 정책이 적용됩니다.<a href="#source-5">[5]</a>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot">GitHub · GPT-6.3 Astra in GitHub Copilot</a><br><span class="source-published">게시: 2026-12-12 09:36 KST</span></p>
</li>
<li><strong>Copilot 이용 통계 수정, 사용량 감소와 구분 필요</strong><br>GitHub는 코드 리뷰가 클라우드 에이전트 활동으로 중복 집계되던 오류를 수정하고, 리뷰 한 건을 세션 한 건으로 집계하도록 바꿨습니다.<a href="#source-6">[6]</a> 수정 수치는 12월 10일분부터 적용되며 과거 날짜는 재계산하지 않고, 청구와 실제 요청량에는 영향을 주지 않습니다.<a href="#source-6">[6]</a>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga">GitHub · Improvements to GitHub Copilot usage reporting</a><br><span class="source-published">게시: 2026-12-12 09:11 KST</span></p>
</li>
<li><strong>EU, AI 기반 보안 취약점 수정 경진대회 출범</strong><br>유럽연합 집행위원회는 AI를 활용한 보안 취약점 수정 기술의 실용화를 위한 Grand Challenge를 발표했습니다.<a href="#source-7">[7]</a> 수정된 사업계획에는 지원 예산 1,500만 유로가 예정돼 있으며, 개별 기업에 지급이 완료됐다는 발표는 아닙니다.<a href="#source-7">[7]</a>
<p class="news-source"><a href="https://digital-strategy.ec.europa.eu/en/news/commission-launches-challenge-ai-powered-cybersecurity">European Commission · Commission launches challenge on AI-powered cybersecurity</a><br><span class="source-published">게시: 2026-12-11 · 시각 미공개</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **판단을 별도 기능으로:** Copilot의 결정 모델 도입과 Clef 2 출시는 분류·도구 선택을 독립된 호출로 다루는 공통 흐름을 보여줍니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a> 두 발표만으로 시장 전체의 채택 증가를 정량 판정하지는 않습니다.
- **전날 대비:** 전날의 Astra 출시 자체를 반복하지 않고 Copilot 제공 확대를 후속 변화로 구분했습니다.<a href="#source-5">[5]</a> 카카오의 소형 모델 공개는 기기 안에서 여러 입력을 처리하려는 접근입니다.<a href="#source-4">[4]</a>
- **측정 기준이 바뀌는 구간:** Copilot의 에이전트·리뷰 집계 감소는 실제 이용 감소가 아니라 집계 수정일 수 있습니다.<a href="#source-6">[6]</a> 이전 방식과 수정 방식이 섞인 기간의 수치를 같은 기준으로 해석하지 않는 것이 중요합니다.<a href="#source-6">[6]</a>

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간의 미보도 중요 발표를 함께 검토했습니다. 네 공식 목록을 직접 확인했지만, 일부 목록과 월 단위 날짜만으로 기간 전체의 누락이 없다고 보장하지는 않습니다.
- 기능·제공 방침은 공식 발표 기준이며 실제 계정 활성화·모바일 실행·성능을 직접 시험하지 않았습니다. 카카오 모델 카드의 최초 게시 일시는 확인하지 못해 본문 공개일을 함께 표시했습니다.<a href="#source-2">[2]</a>
- 국내 ‘모두의 AI’ 출시 예정 보도와 OpenAI 하드웨어 공개 지연 보도는 공식 확정 근거를 추가 확보하지 못해 주요·기타 뉴스에서 제외했습니다. 이번 조사로 중대한 신규 규제 확정이나 주요 투자 거래를 충분히 검증하지 못했으며, 관련 소식이 없다는 뜻은 아닙니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://blog.github.com/changelog/2026-12-12-decision-models-in-github-copilot-cli-and-sdk">GitHub · Decision models in GitHub Copilot</a></p>

<p id="source-2" markdown="0">[2] <a href="https://huggingface.co/kakaocorp/kanana-2-o-1.3b">Kakao · kanana-2-o-1.3b Model card</a></p>

<p id="source-3" markdown="0">[3] <a href="https://developers.cloudflare.com/changelog/post/2026-12-11-clef-2-workers-ai">Cloudflare · Introducing Clef 2: our most accurate decision model, now on Workers AI</a></p>

<p id="source-4" markdown="0">[4] <a href="https://tech.kakao.com/posts/853">카카오테크 · 자체 멀티모달 기술을 하나로, 온디바이스 옴니모달 AI 모델 Kanana-2-o-1.3b 개발기</a></p>

<p id="source-5" markdown="0">[5] <a href="https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot">GitHub · GPT-6.3 Astra in GitHub Copilot</a></p>

<p id="source-6" markdown="0">[6] <a href="https://blog.github.com/changelog/2026-12-11-two-fixes-to-copilot-usage-reporting-ga">GitHub · Improvements to GitHub Copilot usage reporting</a></p>

<p id="source-7" markdown="0">[7] <a href="https://digital-strategy.ec.europa.eu/en/news/commission-launches-challenge-ai-powered-cybersecurity">European Commission · Commission launches challenge on AI-powered cybersecurity</a></p>
