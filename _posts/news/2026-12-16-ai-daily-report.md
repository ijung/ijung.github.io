---
title: "AI 데일리 리포트 — 2026-12-16"
date: "2026-12-16 06:00:18 +0900"
categories: ["뉴스", "AI"]
tags: ["AI", "데일리-리포트"]
toc: true
comments: false
permalink: /posts/ai-daily-report-2026-12-16/
---

검수 기준: 2026-12-16 06:05 KST

## 30초 브리핑

- Google은 한국을 포함한 4개국에서 무료 Gemini agent의 순차 배포를 시작했으며, 결제·전화 기능은 국가별로 제한됩니다.<a href="#source-1">[1]</a>
- GitHub Copilot은 클라우드에서 앱을 직접 조작하고, 사용자가 같은 실행 환경의 파일·터미널·앱을 확인하는 기능을 확대했습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a>
- Copilot 코드 리뷰의 Adaptive·Max가 정식 제공되며, 할인 대상과 별개로 기존 설정에 따라 AI 크레딧 소비가 늘 수 있습니다.<a href="#source-4">[4]</a>

## 오늘의 주요 AI 뉴스

### Gemini agent, 한국 포함 무료 배포와 백그라운드 작업 확대

**Google은 하나의 대화를 이어가며 일정·메일·웹 작업을 처리하는 Gemini agent를 한국·미국·캐나다·호주에 순차 배포한다고 발표했습니다.**<a href="#source-1">[1]</a>

<span id="def-proactive">선제형 에이전트는 요청에 답하는 데 그치지 않고, 연결된 일정·메일에서 중요한 변화나 미완료 일을 찾아 먼저 알려주는 AI입니다.</span><a href="#source-1">[1]</a>

- **달라진 점:** 새 Agent 탭에서 대화와 백그라운드 작업을 이어가며, Gemini Live도 통화를 마친 뒤 작업을 계속하는 기능을 제공합니다.<a href="#source-1">[1]</a>
- **왜 중요한지:** 대화창의 답변을 넘어 실제 업무를 이어서 맡기는 방식으로 확장됐다는 의미가 있습니다.<a href="#source-1">[1]</a> 메시지 전송·구매 등 중요한 동작은 사용자 확인을 받는다고 설명했습니다.<a href="#source-1">[1]</a>

한국도 무료 배포 대상이지만 계정별 활성화는 직접 확인하지 않았습니다. Google Pay 기능은 미국만, 전화 기능은 미국·캐나다·호주·뉴질랜드만 대상입니다.<a href="#source-1">[1]</a> Gemini Live의 세계 배포에는 영국·유럽경제지역 제외 조건이 있습니다.<a href="#source-1">[1]</a> 원문 발표는 12월 14일이며, 전날 근거 부족으로 보류했던 소식의 누락 보완입니다. 오늘의 새 발표로 재분류하지 않았습니다.

<p class="news-source"><a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent">Google · Gemini agent 발표</a><br><span class="source-published">게시: 2026-12-15 02:00 KST</span></p>

### Copilot 클라우드, 앱 조작과 사용자의 직접 검증을 함께 지원

**GitHub는 Copilot이 클라우드에서 앱을 실행·시험·디버깅하고 화면·영상을 공유하는 컴퓨터 사용 기능을 제공한다고 발표했습니다.**<a href="#source-2">[2]</a>

<span id="def-computer">컴퓨터 사용(computer use)은 AI가 데스크톱 앱이나 브라우저와 직접 상호작용해 작업을 수행하는 기능입니다.</span><a href="#source-2">[2]</a> <span id="def-sandbox">샌드박스는 여기서 Copilot의 작업을 실행하고 파일·터미널을 확인하는 격리된 클라우드 환경입니다.</span><a href="#source-3">[3]</a>

- **달라진 점:** 사용자가 같은 환경에서 파일을 보고 명령을 실행하며, 실행 중인 웹 앱을 자기 기기에서 열어 시험할 수 있습니다.<a href="#source-3">[3]</a>
- **왜 중요한지:** 코드 결과물뿐 아니라 실제 동작을 확인하고 개입할 수 있는 접점이 늘었다는 의미가 있습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a>

컴퓨터 사용은 클라우드 세션을 지원하는 Copilot 앱·VS Code·github.com·GitHub Mobile이 대상입니다.<a href="#source-2">[2]</a> 웹 앱 접속 기능인 포트 포워딩은 12월에 단계적으로 배포하며, 생성된 URL은 본인 GitHub 로그인 후에만 열 수 있습니다.<a href="#source-3">[3]</a> 사설망 연결도 제공하지만 접근 범위는 별도 설정으로 제한해야 합니다.<a href="#source-3">[3]</a>

<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option">GitHub · 클라우드 컴퓨터 사용</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>
<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud">GitHub · 클라우드 빌드·시험 기능</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>

### Copilot 코드 리뷰, 정식 제공보다 중요한 비용·기본값 조건

**GitHub는 Adaptive·Max와 비밀정보·의존성 취약점·라이선스 검사 기능을 정식 제공한다고 발표했습니다.**<a href="#source-4">[4]</a>

<span id="def-adaptive">Adaptive는 코드 변경 요청의 복잡도와 위험에 따라 Lite·Balanced·Max 중 검토 강도를 자동 선택하는 방식입니다.</span><a href="#source-4">[4]</a> <span id="def-max">Max는 서로 다른 공급자 모델의 독립 검토 결과를 종합하는 검토 방식입니다.</span><a href="#source-4">[4]</a>

- **달라진 점:** 미리보기에서 저장한 설정이 미리보기 기능을 꺼 둔 조직에도 적용돼 크레딧 소비가 늘 수 있다고 공지했습니다.<a href="#source-4">[4]</a>
- **왜 중요한지:** 정식 제공과 저비용은 같은 뜻이 아닙니다. Max는 Lite·Balanced보다 시간과 크레딧을 더 쓰며, 추가 검토에도 다시 과금됩니다.<a href="#source-4">[4]</a>

30% 할인은 12월 15~31일(미 태평양시간)에 실행 요청된 **Adaptive 자동 리뷰**만 대상이며, 수동 리뷰와 다른 강도의 자동 리뷰는 제외됩니다.<a href="#source-4">[4]</a> 내장 기본값의 Adaptive 전환은 2027년 1월 14일 예정이며, 다른 설정이 검토 강도를 지정하지 않을 때만 적용됩니다.<a href="#source-4">[4]</a> 세 검사 기능은 기본적으로 꺼져 있고 추가 크레딧 조건이 있으며, 라이선스 검사는 기업 자체 정책이 아니라 내장 목록과 비교합니다.<a href="#source-4">[4]</a>

<p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount">GitHub · 코드 리뷰 정식 제공·할인</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>

### Claude 플랫폼, 제한 환경 API 호출과 Terraform 호환성 경고

**Anthropic은 제한 네트워크 환경의 API 호출 거부 확대와 Terraform 연동의 호환성을 깨는 변경을 12월 15일 변경 기록에 공지했습니다.**<a href="#source-5">[5]</a>

<span id="def-terraform">Terraform provider는 Claude의 조직·에이전트 자원을 코드로 관리하도록 Terraform과 연결하는 도구입니다.</span><a href="#source-5">[5]</a>

- **달라진 점:** Claude Managed Agents의 `limited` 네트워크 샌드박스에서 다른 조직의 API 키·토큰 등을 사용한 호출을 더 많이 거부하기 시작했으며, 오류 반영은 단계적입니다.<a href="#source-5">[5]</a>
- **왜 중요한지:** Terraform 연동의 일부 인자·속성이 문자열에서 객체로 바뀌었습니다.<a href="#source-5">[5]</a> 문자열 비교가 오류 없이 통과하면서 자원 변경·삭제·생성을 유발할 수 있다고 경고해, 단순 실행 오류와 구분해야 합니다.<a href="#source-5">[5]</a>

공식 변경 기록의 경고를 전달한 것이며, 개별 구성의 영향이나 이전 절차를 직접 시험한 결과는 아닙니다. 전체 변경 항목과 이전 단계는 연결된 상세 변경 기록의 추가 확인이 필요합니다.

<p class="news-source"><a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · 플랫폼 변경 기록</a><br><span class="source-published">게시: 확인 필요 · 변경 기록: 2026-12-15 · 시각 미공개</span></p>

### Anthropic, 기만적 러시아군 모집에 쓰인 AI와 대응 공개

**Anthropic은 Claude가 해외 구직자를 러시아군으로 유인하는 조직의 소프트웨어·행정 업무에 악용됐으며, 관련 계정을 차단했다고 공개했습니다.**<a href="#source-6">[6]</a>

- **달라진 점:** 모집 관리 소프트웨어, 대본, 급여·실적 자료 등 겉으로 평범한 업무를 연결해 악용 목적을 확인했다고 설명했습니다.<a href="#source-6">[6]</a>
- **왜 중요한지:** 개별 요청만이 아니라 여러 계정과 서비스에 걸친 전체 활동을 살펴야 한다는 안전 신호입니다.<a href="#source-6">[6]</a> 회사는 기만적 모집에 대한 전용 정책·탐지·검토 절차를 도입했다고 밝혔습니다.<a href="#source-6">[6]</a>

탐지·차단은 올해 진행됐고 이번 소식은 조사 결과의 공개입니다.<a href="#source-6">[6]</a> Anthropic 보고서에는 Meta의 기여 내용이 포함돼 있으며, 이를 독립 취재 두 건으로 세지 않았습니다.<a href="#source-6">[6]</a> 조직의 활동과 피해에 관한 설명은 회사 조사 결과이며 독립적으로 재현한 사실이 아닙니다.

<p class="news-source"><a href="https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia">Anthropic · 기만적 모집 조사 보고서</a><br><span class="source-published">게시: 2026-12-15 · 시각 미공개</span><br><span class="source-modified">수정: 2026-12-16 04:10 KST</span></p>

## 기타 뉴스

- **OpenAI, 실행 중 전략을 바꾸는 AI 보안 실험 공개:** <span id="def-dynamic">이번 발표의 Dynamic weird machine programming은 AI가 실행 중인 대상의 상태를 살펴 공격 방식을 그때그때 조정하는 기법입니다.</span><a href="#source-7">[7]</a> 회사는 특정 NGINX 시험 환경에서 기존 방식이 멈춘 상황을 극복했다고 밝혔으며, 모든 취약점에 통하는 결과나 독립 재현으로 일반화할 수 없습니다.<a href="#source-7">[7]</a>

  <p class="news-source"><a href="https://openai.com/index/dynamic-weird-machine-programming">OpenAI · Dynamic Weird Machine Programming</a><br><span class="source-published">게시: 2026-12-15 · 시각 미공개</span></p>

- **GitHub Noodles, 사람·에이전트 공동 작업 공간 초청 공개:** 결정 근거·계획·시제품·작업 목록을 저장소 곁에서 공유하는 기술 미리보기이며, 대기 등록은 접근을 보장하지 않고 Copilot 기능에는 크레딧 조건이 있습니다.<a href="#source-8">[8]</a>

  <p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview">GitHub · Noodles 기술 미리보기</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>

- **Copilot Automations, 복사·공유와 작업 결과 첨부 확대:** 유료 Copilot의 비공개·내부 저장소에서 자동화를 재사용하고 이슈·코드 변경 요청에 시험 결과 등을 붙일 수 있으며, 공유 링크는 생성 당시의 스냅샷입니다.<a href="#source-9">[9]</a>

  <p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools">GitHub · Automations 업데이트</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>

- **Agent Merge, 리뷰 지적과 보안 경고의 자동 수정 확대:** 유료 Copilot의 클라우드 기능이 사람·Copilot 리뷰와 코드 검사 경고를 처리하며, 조직 단위 적용과 별개로 비용은 코드 변경 요청을 연 사용자에게 청구됩니다.<a href="#source-10">[10]</a>

  <p class="news-source"><a href="https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale">GitHub · Agent Merge 업데이트</a><br><span class="source-published">게시: 2026-12-16 00:42 KST</span></p>

- **OpenAI 경영진, 미국 AI 전담 규제기관 신설 제안 추진:** AP는 회사 관계자를 인용해 의회·행정부 면담 계획을 보도했으며, 기관 설립이나 법률 시행이 확정된 소식은 아닙니다.<a href="#source-11">[11]</a>

  <p class="news-source"><a href="https://www.cp24.com/news/world/2026/12/15/openais-leaders-are-pushing-for-a-new-us-federal-agency-to-regulate-ai-tech">AP / CP24 · AI 규제기관 제안 보도</a><br><span class="source-published">게시: 2026-12-16 00:45 KST · 본문 표시 기준</span><br><span>본문은 00:45 KST, 게시 메타데이터는 00:50 KST로 서로 다릅니다.</span></p>

## AI 트렌드와 변화 신호

- **전날 대비:** 전날 확인한 Mac 조작·모델 업데이트에서, 오늘은 Copilot의 클라우드 실행·직접 검증과 비용 조건으로 새 확인 범위가 넓어졌습니다.<a href="#source-2">[2]</a><a href="#source-3">[3]</a><a href="#source-4">[4]</a>
  Claude 플랫폼에서는 호환성·접근 조건의 변화가 확인됐습니다.<a href="#source-5">[5]</a>
  Gemini agent는 원자료를 확보한 누락 보완이며 전날의 미검증 상태와 구분했습니다.<a href="#source-1">[1]</a>
- **실행 능력과 통제의 동시 확대:** Gemini의 중요 동작 승인, Copilot의 비공개 시험 URL, Claude의 제한 환경 호출 차단은 모두 실행 범위와 접근 경계를 함께 정하는 변화로 읽힙니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a><a href="#source-5">[5]</a>
- **관찰할 키워드:** ‘백그라운드 작업’, ‘직접 검증’, ‘네트워크 단위 악용 탐지’가 이번 발표 묶음에서 두드러집니다.<a href="#source-1">[1]</a><a href="#source-3">[3]</a><a href="#source-6">[6]</a> 정량 관심도나 업계 전체의 증가율을 뜻하지 않습니다.

## 조사 한계

- 최근 24시간을 우선하고 최근 72시간 안의 미보도 중요 발표를 함께 검토했습니다. 원문에 날짜만 있는 경우 발표 시각·시간대를 추정하지 않았습니다.
- OpenAI·Anthropic·Google DeepMind·GitHub 공식 목록의 실제 항목을 확인했지만, 일부는 첫 화면이나 월 단위 날짜만 보여 전체 기간의 누락 부재를 보장할 수 없으며 과거 미확인 구간도 남아 있습니다.
- 국내 ‘모두의 AI’는 이번에 읽은 정부 자료도 개시 전 안내여서 실제 개시의 후속 증거로 재사용하지 않았습니다. 투자·제휴 후보는 원자료를 충분히 확인하지 못했으며, 관련 소식이 없다는 뜻은 아닙니다.
- 기업 발표·홍보성 변경 기록은 제공 사실과 자체 평가를 구분했습니다. 실제 계정 활성화·결제·리뷰 비용·인프라 이전·보안 실험은 직접 시험하지 않았습니다.

## Sources

<p id="source-1" markdown="0">[1] <a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent">Google · Meet the new Gemini agent, built to stay steps ahead</a></p>

<p id="source-2" markdown="0">[2] <a href="https://blog.github.com/changelog/2026-12-15-github-copilot-computer-use-available-on-linux-and-in-the-cloud-select-an-option">GitHub · GitHub Copilot now supports computer use in cloud sessions</a></p>

<p id="source-3" markdown="0">[3] <a href="https://blog.github.com/changelog/2026-12-15-new-ways-to-build-and-test-with-copilot-in-the-cloud">GitHub · New ways to build and test with Copilot in the cloud</a></p>

<p id="source-4" markdown="0">[4] <a href="https://blog.github.com/changelog/2026-12-15-copilot-code-review-max-adaptive-security-scans-and-holiday-discount">GitHub · Copilot code review: Max, Adaptive, security scans generally available, new 30% off discount</a></p>

<p id="source-5" markdown="0">[5] <a href="https://platform.claude.com/docs/en/release-notes/overview">Anthropic · Claude Platform release notes</a></p>

<p id="source-6" markdown="0">[6] <a href="https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia">Anthropic · Disrupting the use of Claude in a deceptive recruitment operation for Russia’s war in Ukraine</a></p>

<p id="source-7" markdown="0">[7] <a href="https://openai.com/index/dynamic-weird-machine-programming">OpenAI · Dynamic Weird Machine Programming</a></p>

<p id="source-8" markdown="0">[8] <a href="https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview">GitHub · GitHub Noodles is in technical preview</a></p>

<p id="source-9" markdown="0">[9] <a href="https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools">GitHub · Copilot Automations: easier sharing and new tools</a></p>

<p id="source-10" markdown="0">[10] <a href="https://blog.github.com/changelog/2026-12-15-agent-merge-in-the-cloud-adds-review-fixes-and-easier-rollout-at-scale">GitHub · Agent Merge in the cloud adds review fixes and easier rollout</a></p>

<p id="source-11" markdown="0">[11] <a href="https://www.cp24.com/news/world/2026/12/15/openais-leaders-are-pushing-for-a-new-us-federal-agency-to-regulate-ai-tech">AP / CP24 · OpenAI’s leaders are pushing for a new U.S. federal agency to regulate AI tech</a></p>
