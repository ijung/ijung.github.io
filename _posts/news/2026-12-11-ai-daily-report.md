---
title: "AI 데일리 리포트 — 2026-12-11"
date: "2026-12-11 06:00:40 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-11/
---

검수 기준: 2026-12-11 06:12 KST

## 30초 브리핑

- Google은 실시간 통화용·녹음파일용 Gemini 전사 모델을 출시했으며, 녹음파일은 최대 8시간을 처리합니다.<a href="#source-1">[1]</a>
- GitHub Copilot은 여러 도구 호출을 짧은 프로그램으로 묶는 기능을 공개 미리보기로 제공하며, 기본값은 꺼짐입니다.<a href="#source-2">[2]</a>
- Anthropic은 느린 도구의 결과를 기다리는 동안 다른 일을 이어가는 async tools를 Messages API에 정식 제공했습니다.<a href="#source-3">[3]</a>

## 오늘의 주요 AI 뉴스

### Gemini 전사 모델, 실시간 통화와 긴 녹음파일을 각각 겨냥

**Google은 음성을 텍스트로 바꾸는 Gemini Transcribe Live 1과 Gemini Transcribe 1을 출시했습니다.**<a href="#source-1">[1]</a>

- **달라진 점:** Live 1은 실시간 통화용이며, Transcribe 1은 최대 8시간의 녹음파일과 단어별 시각 표시를 지원합니다.<a href="#source-1">[1]</a> 최대 8명의 발언자를 구분하는 기능은 15분 미만 녹음에 적용되므로, 8시간 전체에서 같은 조건을 보장한다는 뜻은 아닙니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 통화 중 응답을 만드는 작업과 회의·영상 기록을 정리하는 작업에 서로 다른 모델을 선택할 수 있습니다.<a href="#source-1">[1]</a> <span id="def-vocabulary">맞춤 어휘는 약품명처럼 잘못 인식하기 쉬운 단어를 미리 알려 인식을 돕는 기능입니다.</span> 두 모델 모두 요청당 최대 1,000개 용어를 받을 수 있습니다.<a href="#source-1">[1]</a>

**제공 범위:** Google은 Gemini API·AI Studio에서 당일 이용 가능하며 기업용 Gemini에서도 정식 제공한다고 밝혔습니다.<a href="#source-1">[1]</a> Gemini 앱·YouTube 제공과 Chrome·Antigravity 순차 적용도 안내했지만, 한국 계정의 실제 활성화 상태는 직접 시험하지 않았습니다.<a href="#source-1">[1]</a>

<p class="news-source"><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1">Google · Accurate, robust transcription for real-world audio</a><br><span class="source-published">게시: 2026-12-11 02:00 KST</span><br><span class="source-modified">수정: 2026-12-11 02:08 KST</span></p>

### Copilot, 도구마다 모델을 부르는 대신 짧은 프로그램으로 연결

**GitHub는 Copilot CLI·앱·SDK에 programmatic tool calling의 공개 미리보기를 도입했습니다.**<a href="#source-2">[2]</a>

<p><span id="def-programmatic">programmatic tool calling은 모델이 작성한 짧은 프로그램으로 여러 도구 호출·반복·결과 필터링을 묶어 실행하는 방식입니다.</span><a href="#source-2">[2]</a></p>

- **달라진 점:** Copilot이 제한된 JavaScript 실행 환경에서 프로그램을 실행해 필요한 최종 결과만 모델에 돌려줄 수 있습니다.<a href="#source-2">[2]</a> 기존 도구 바깥의 파일시스템·네트워크·셸에 직접 접근하지 못하며, 프로그램과 개별 호출에는 기존 권한 확인·실행 제약이 계속 적용됩니다.<a href="#source-2">[2]</a>
- **왜 중요한지:** 여러 단계 작업에서 모델과 도구 사이의 왕복을 줄이려는 실행 방식의 변화입니다.<a href="#source-2">[2]</a> 속도·비용 개선의 실제 크기는 이번 조사에서 측정하지 않았습니다.

**제공 범위:** 모든 Copilot 요금제 대상이지만 기본값은 꺼짐이며 직접 활성화해야 합니다.<a href="#source-2">[2]</a> Business·Enterprise는 조직의 기존 정책을 따릅니다.<a href="#source-2">[2]</a>

<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot">GitHub · Programmatic tool calling in GitHub Copilot</a><br><span class="source-published">게시: 2026-12-11 04:34 KST</span></p>

### Claude, 오래 걸리는 도구를 기다리는 동안 다른 작업 진행

**Anthropic은 async tools를 Messages API에 정식 제공하고 Claude Managed Agents에는 베타로 도입했습니다.**<a href="#source-3">[3]</a><a href="#source-4">[4]</a>

<p><span id="def-async">async tools는 애플리케이션이 도구 결과를 나중에 보내겠다고 알리면 Claude가 그동안 다른 작업을 계속하는 비동기 도구 사용 방식입니다.</span><a href="#source-3">[3]</a></p>

- **달라진 점:** 예를 들어 테스트를 실행한 뒤 별개의 릴리스 문서를 작성하고, 테스트가 끝나면 결과를 받아 실패 원인을 분석할 수 있습니다.<a href="#source-3">[3]</a> 애플리케이션이 실행 중 상태와 완료 결과를 전달하도록 연동해야 하며, 기존 작업이 자동으로 모두 비동기화되는 것은 아닙니다.<a href="#source-4">[4]</a>
- **왜 중요한지:** Copilot의 호출 묶기가 모델 왕복을 줄이는 방식이라면, async tools는 기다리는 시간에 다른 일을 이어가는 방식입니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a> 서로 다른 대기 원인을 다룬다는 의미가 있습니다.

**제공 범위:** Claude Opus 4.8 이상 모델을 대상으로 안내했습니다.<a href="#source-3">[3]</a> Anthropic 관리 플랫폼에서는 두 제품에 제공하지만, Amazon Bedrock·Google 관리 Claude Models·Microsoft Foundry에서는 Messages API만 지원한다는 조건이 있습니다.<a href="#source-3">[3]</a>

12월 9일 발표를 이번 회차에 뒤늦게 확인한 소식입니다. 변경 기록에는 사용자 정의 도구의 호출별 권한 정책도 함께 추가됐습니다.<a href="#source-4">[4]</a>

<p class="news-source"><a href="https://claude.com/resources/articles/async-tools">Anthropic · Keep agents working while they wait for tools</a><br><span class="source-published">게시: 2026-12-09 · 시각 미공개</span></p>

<p class="news-source"><a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · Claude Platform release notes</a><br><span class="source-published">게시: 확인 필요 · 변경 기록: 2026-12-09</span></p>

### OpenAI, 분자 구조 분석의 새 평가 과제 공개

**OpenAI는 Ligo Biosciences와 만든 CryoAnalysisBench를 소개하며 GPT‑6.2 Astra의 분자 구조 분석 결과를 공개했습니다.**<a href="#source-5">[5]</a>

<p><span id="def-cryo">cryo-EM은 얇은 얼음층 속 분자를 전자현미경으로 촬영해 구조를 알아내는 방법입니다.</span><a href="#source-5">[5]</a> <span id="def-cryobench">CryoAnalysisBench는 현미경 데이터에서 분자의 3차원 형태와 원자 배치를 복원하는 능력 등을 평가하는 100개 과제의 모음입니다.</span><a href="#source-5">[5]</a></p>

- **달라진 점:** Astra가 분석 코드를 직접 작성하고 중간 결과를 검토하면서 작업을 진행했으며, 일부 데이터에서는 전문가와 비슷한 수준의 결과를 얻었다고 발표했습니다.<a href="#source-5">[5]</a>
- **왜 중요한지:** 과학 질문에 답하는 능력뿐 아니라 실험 데이터 분석의 여러 단계를 수행하는 능력을 평가했다는 의미가 있습니다.<a href="#source-5">[5]</a> 다만 초기 판단 오류가 후속 분석을 망친 사례도 있으며, 전문가 수준의 성과는 주로 쉬운 복합체에서 나타났다고 밝혔습니다.<a href="#source-5">[5]</a>

회사 자체 연구 결과이며 독립 재현이나 실제 신약 개발 성공을 확인한 것은 아닙니다. 이 글을 새로운 모델의 일반 제공 발표로 해석하지 않습니다.

<p class="news-source"><a href="https://openai.com/index/reconstructing-molecular-structures-with-ai">OpenAI · Reconstructing molecular structures with AI</a><br><span class="source-published">게시: 2026-12-10 · 시각 미공개</span></p>

## 기타 뉴스

<ul>
<li><strong>GitHub Desktop, 변경사항을 나누어 커밋하는 기능 도입</strong><br>Desktop 4.0은 선택한 변경사항을 Copilot이 여러 커밋으로 계획·분리·생성하도록 지원하며, 계정별 작성자 정보도 분리합니다.<a href="#source-6">[6]</a> Copilot 기능에는 Copilot 이용 권한이 필요합니다.<a href="#source-6">[6]</a>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga">GitHub · GitHub Desktop 4.0: Copilot-assisted and per-account commits</a><br><span class="source-published">게시: 2026-12-11 02:56 KST</span></p>
</li>
<li><strong>Copilot 이미지 생성, 정식 제공 전환</strong><br>Pro·Pro+·Business·Enterprise에서 GPT Image 2.5 Flare로 이미지를 생성·편집하고 프로젝트에 저장할 수 있으며, 이미지 생성은 대화 모델과 별도로 과금해 AI 크레딧에 반영됩니다.<a href="#source-7">[7]</a>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-10-image-generation-in-copilot-ga">GitHub · Image generation in GitHub Copilot is generally available</a><br><span class="source-published">게시: 2026-12-11 02:42 KST</span></p>
</li>
<li><strong>Copilot 앱, Office 문서 작업을 공개 미리보기로 제공</strong><br>Word·Excel·PowerPoint 파일을 대화 옆에서 열어 작업할 수 있습니다.<a href="#source-8">[8]</a> 개인용은 기본 활성화, Business·Enterprise는 기본 비활성화이며, 파일 직접 생성·변경 요청에는 Microsoft 365 Copilot 라이선스가 필요합니다.<a href="#source-8">[8]</a> 파일 접근은 Microsoft 365 권한을 따릅니다.<a href="#source-8">[8]</a>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app">GitHub · Work with Word, Excel and PowerPoint files in the GitHub Copilot app</a><br><span class="source-published">게시: 2026-12-10 15:51 KST</span></p>
</li>
</ul>

## AI 트렌드와 변화 신호

- **전날 대비:** 전날 보고서의 업무 앱 연결·안전 개입과 구분되는 새 변화로, 오늘은 음성 전사 모델과 도구 실행 방식의 업데이트를 확인했습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-3">[3]</a> 전날 원고와 발표 주체·제품·사건일을 대조해 같은 사건의 반복 보도는 제외했습니다.
- **관찰 키워드 — 호출 묶기·비동기 실행:** Copilot과 Claude의 변화는 새로운 모델 이름보다 작업 흐름의 대기·왕복을 줄이는 데 초점이 있습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a> 두 기능이 같은 기능이거나 모든 작업의 성능 향상을 보장한다는 뜻은 아닙니다.
- **제공 상태의 분화:** 이번 소식에는 정식 제공과 공개 미리보기·베타가 섞여 있습니다.<a href="#source-1">[1]</a><a href="#source-2">[2]</a><a href="#source-3">[3]</a> 실행 가능 여부를 판단할 때 모델명뿐 아니라 이용 경로·활성화 기본값·조직 정책을 함께 봐야 합니다. 시장 전체 관심도의 상승·하락을 측정한 결과는 아닙니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간의 미보도 중요 발표를 함께 검토했습니다. 네 공식 목록을 직접 열었지만 첫 목록·월 단위 날짜·상충 표기 때문에 기간 전체를 빠짐없이 확인했다고 보장하지 않습니다.
- Anthropic의 뉴스 목록만으로는 개발자 기능 업데이트가 모두 드러나지 않아 별도 제품 발표·변경 기록을 함께 확인했습니다. async tools의 발표 시각은 공개되지 않았습니다.<a href="#source-3">[3]</a><a href="#source-4">[4]</a>
- 기업 발표는 공식 기능·제공 방침의 근거입니다. 실제 계정 활성화·속도·정확도를 직접 시험하지 않았으며, OpenAI의 연구 성과도 독립 재현하지 않았습니다.<a href="#source-5">[5]</a> 국내 정책 후보는 공식 근거를 충분히 확보하지 못해 채택하지 않았습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1">Google · Accurate, robust transcription for real-world audio</a></p>

<p id="source-2" markdown="0">[2] <a href="https://blog.github.com/changelog/2026-12-10-programmatic-tool-calling-in-github-copilot">GitHub · Programmatic tool calling in GitHub Copilot</a></p>

<p id="source-3" markdown="0">[3] <a href="https://claude.com/resources/articles/async-tools">Anthropic · Keep agents working while they wait for tools</a></p>

<p id="source-4" markdown="0">[4] <a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · Claude Platform release notes</a></p>

<p id="source-5" markdown="0">[5] <a href="https://openai.com/index/reconstructing-molecular-structures-with-ai">OpenAI · Reconstructing molecular structures with AI</a></p>

<p id="source-6" markdown="0">[6] <a href="https://blog.github.com/changelog/2026-12-10-github-desktop-4-0-account-aware-authorship-and-copilot-assisted-commits-ga-ga">GitHub · GitHub Desktop 4.0: Copilot-assisted and per-account commits</a></p>

<p id="source-7" markdown="0">[7] <a href="https://blog.github.com/changelog/2026-12-10-image-generation-in-copilot-ga">GitHub · Image generation in GitHub Copilot is generally available</a></p>

<p id="source-8" markdown="0">[8] <a href="https://blog.github.com/changelog/2026-12-09-create-and-edit-word-excel-and-powerpoint-files-in-the-github-copilot-app">GitHub · Work with Word, Excel and PowerPoint files in the GitHub Copilot app</a></p>
