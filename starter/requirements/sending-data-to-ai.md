# AI 도구 선택과 앱의 AI 처리 기준

> 출처·최신판: https://github.com/YW-Rainbow/welfare-vibecoding-starter
> 이 문서는 기관이 AI 사용 목록을 정할 때 쓰는 원본입니다. 어느 업체의 어느 제품에 어떤 등급의 정보를 맡길 수 있는지, 앱이 AI API로 기록을 처리하려면 무엇을 갖춰야 하는지를 정리합니다. 기관 가이드라인 [`ai-guideline.md`](../../agency/ai-guideline.md)의 3부 1장에는 이 문서의 요약표만 있습니다. 도구를 최종 결정할 때는 이 문서와 기관이 실제로 맺은 계약을 함께 확인합니다.
> 업체 계약과 처리 위치를 확인한 날짜는 표의 줄마다 적었고, 원문 주소는 맨 끝 "확인한 근거"에 있습니다. 약관은 자주 바뀌므로 도입 전에 같은 주소에서 다시 확인합니다.
> 법률 자문이 아닙니다. 도입 전에 개인정보 전문가의 검토를 받기를 권합니다.

## 이 문서의 구성

1. **도구 고르기:** AI 활용 담당자가 AI 사용 목록을 정할 때, 직원이 도구를 확인할 때 읽습니다.
2. **앱에서 AI API로 처리하기:** 상담·사례관리 앱을 만드는 사람과 AI가 개발 전에 읽습니다.
3. **AI가 처리되는 위치:** 한국 안에서만 처리되는 경로가 있는지 확인합니다.
4. **선택: 마스킹:** 처리하는 정보를 더 줄이려는 기관이 읽습니다.
5. **확인한 근거:** 판정마다 원문 주소와 확인일을 적었습니다.

## 1. 도구 고르기

### 당사자에게서 받을 것과 업체 계약을 따로 확인합니다

당사자에게서 받을 것은 어느 업체의 AI를 쓰든 같습니다. 일반 개인정보는 처리방침에 AI 업체를 적고 수집·이용 목적에 'AI를 이용한 정리·요약'을 넣습니다. 민감정보는 별도 동의를 받고, 지자체 위탁 사무는 법령 근거를 확인합니다. 기준과 양식은 [`consent.md`](../../agency/consent.md)에 있습니다. 공식 약관, 원문을 내려받는 링크와 계약 적용 확인 경로는 [상품별 DPA 확인과 보관](../../agency/consent.md#상품별-dpa-확인과-보관)에 모았습니다.

업체 계약은 그 업체가 우리 정보를 맡아 처리하겠다고 약속한 범위이고, 업체와 요금제마다 다릅니다. 당사자의 동의를 받았다고 계약 범위가 넓어지지 않고, 계약 범위가 넓다고 동의가 필요 없어지지도 않습니다.

### 칸을 가르는 기준은 계약의 민감정보 문구입니다

기관은 업체 계약(DPA)이 민감정보를 처리 대상으로 적고 있는지로 칸을 나눕니다. 학습에 쓰지 않는다는 약속, 보관 기간, 처리 위치는 그다음에 봅니다. 계약이 민감정보를 적지 않았거나 받지 않는다고 적었으면, 당사자의 동의를 받았더라도 그 도구로 민감정보를 처리하지 않습니다.

도구가 '일반 개인정보까지' 칸에 있는 것은 그 도구로 민감정보를 처리하면 위법이라는 뜻이 아닙니다. 사고나 점검 때 민감정보를 맡길 계약이었다고 서류로 보여 줄 수 없으므로, 기관 기준으로 민감정보에 쓰지 않는다는 뜻입니다. 개인정보보호위원회 안내서는 입력을 학습에 쓰지 않는 기업용 계약과 위탁 문서의 법정 항목을 요구하지만, DPA가 민감정보를 적었는지까지 요구하지는 않습니다. 법이 요구하는 것과 이 기관 기준의 차이는 [`ai-guideline.md`의 "법이 요구하는 것과 이 가이드라인이 더하는 것"](../../agency/ai-guideline.md#법이-요구하는-것과-이-가이드라인이-더하는-것)에 있습니다.

### 업체마다 결론이 다른 이유

1. 유럽 개인정보 보호법(GDPR)은 개인정보 처리를 업체에 맡길 때 데이터 처리 계약(DPA)을 맺게 합니다. 「개인정보 보호법」 제26조의 위탁 계약과 같은 장치입니다.
2. 글로벌 AI 업체는 기관마다 따로 계약하지 않고 DPA 한 장을 모든 고객에게 적용합니다. 작은 기관에게는 기관 계정으로 가입할 때 동의하는 약관과 DPA가 곧 위탁 계약서입니다. 개인정보보호위원회도 「개인정보 처리 통합 안내서」 171쪽에서 약관으로 맺은 위탁 계약을 인정하되, 법이 정한 항목이 모두 들어 있어야 한다고 봅니다.
3. DPA 양식에는 '처리하는 민감정보' 칸이 있습니다. 업체가 이 칸에 건강 같은 민감정보를 적으면 엄격한 목적 제한, 접근 제한, 접근 기록 같은 추가 보호를 약속해야 합니다.
4. 업체마다 이 칸을 다르게 채웠습니다. Google과 Microsoft는 민감정보를 처리 대상에 포함한다고 적었습니다. Anthropic은 '없음(None)'으로 적었습니다. OpenAI는 민감정보 처리를 예정하지 않으며, 이용자가 자유롭게 쓴 글에 뜻하지 않게 넣은 경우만 예외라고 적었습니다. AWS는 아무 언급이 없습니다.
5. 계약은 모델 이름이 아니라 그 서비스를 파는 업체가 정합니다. Azure에서 쓰는 GPT는 Microsoft 상품이라 Microsoft 계약을 따르고, Microsoft Foundry나 Google Cloud로 쓰는 Claude는 대부분 Anthropic 계약을 따릅니다.

### 정보 등급별로 쓸 수 있는 도구

아래 표는 공개된 약관과 DPA를 읽고 나눈 출발점이지 허용 목록이 아닙니다. 칸에 들어 있다고 그 도구로 처리해도 된다는 결론이 나오지 않습니다. 기관은 실제로 맺은 계약과 요금제, 관리자 설정, 당사자에게서 받은 근거를 확인한 뒤 AI 사용 목록에 확정합니다. 저장소에 무엇을 저장할 수 있는지는 [`ai-guideline.md`](../../agency/ai-guideline.md) 3부 1장의 저장 표에 있습니다.

| 칸 | 도구와 쓰는 경로 | 계약의 민감정보 문구 | 지킬 것 | 확인일 |
|---|---|---|---|---|
| **민감정보까지** | 기관 Google Workspace 계정의 Gemini(Docs·Sheets 안의 Gemini, 채팅형 Gemini 앱, Gemini Notebook(옛 NotebookLM)) | **들어 있음.** Workspace 계약에 붙는 Cloud DPA(2026-06-08 개정판)가 고객 개인정보를 "특별범주 개인정보나 적용 법률이 정한 민감정보를 포함"한다고 정의. Privacy Hub(2026-10-06 갱신)는 Gemini 앱과 Gemini Notebook에도 이 DPA가 적용된다고 적음 | 기관 계정으로 로그인. 사람이 검토하거나 학습에 쓰지 않음. 👍👎 피드백을 보내지 않음(최대 18개월 보관). 보관 기간은 기능마다 다름: Gemini 앱 대화는 기본 18개월·최대 36개월이라 관리자가 줄이고, Docs·Sheets 안의 Gemini는 관리자가 90일부터 무기한까지 정하고, Gemini Notebook은 세션이 끝나면 프롬프트를 보관하지 않음. 처리 위치가 미국·유럽이라 국외이전으로 봄. 비영리 무료판에는 Gemini 앱과 Gemini Notebook이 있고, Docs·Sheets 안의 Gemini는 Business Standard 이상. 관리 콘솔에서 일부 사용자만 골라 Business Standard로 올릴 수 있음(비영리 75% 할인, 월별 탄력 요금제 1인 월 4.20달러) | 2026-11-20 |
| | Gemini Enterprise Agent Platform(옛 Vertex AI)의 Gemini. 기관 Google Cloud 프로젝트에 결제 계정을 연결하고, 앱 서버가 서비스 계정이나 서비스 계정에 묶은 API 키로 부를 때 | **들어 있음.** Google Cloud 서비스 목록(2026-10-21 개정)에 Google Cloud Platform 서비스로 올라 있어 같은 Cloud DPA가 적용 | 앱에서 Gemini로 민감정보를 처리하는 경로. 사전 허락 없이 학습·미세조정에 쓰지 않음. 암묵적 캐시(메모리와 디스크, 최대 24시간, 프로젝트 단위로 끌 수 있음)와 남용 감시용 프롬프트 기록(예외 신청 가능)이 있고, 고급 모델 일부는 추가 기록이 있어 무보관이 안 될 수 있음. 키는 2절 "키 발급과 호출 방식"대로 만듦 | 2026-10-28 |
| | Azure OpenAI(Microsoft Foundry의 Azure 판매 모델). 앱 서버가 배포의 엔드포인트와 키로 부를 때. 비영리 Azure 크레딧 포함 | **들어 있음.** Microsoft DPA(2026-11-01판) 부록 B가 건강 데이터 등 특별범주를 고객이 넣을 수 있는 개인정보로 적음 | 정식 모델만 씀. 미리 보기(Preview)에는 DPA의 일부 조항(국외 처리, 삭제 등)이 적용되지 않음. 웹 검색(Grounding with Bing)과 Web IQ에는 DPA가 적용되지 않으므로 끔. 입력은 OpenAI가 보지 않고 학습에 쓰지 않음. 오남용 감시에 걸린 대화는 리소스 지역에 저장되고 승인된 Microsoft 직원이 볼 수 있음(보관 기간 미확인). 저장·사람 검토를 끄는 신청은 Microsoft 담당자가 관리하는 고객만 할 수 있음. 작은 기관은 Global 배포라 국외이전으로 봄(3절) | 2026-11-20 |
| | Microsoft 365 Copilot과 Copilot Chat(기관 업무용 계정으로 로그인할 때) | **들어 있음.** 위와 같은 Microsoft DPA와 Product Terms가 적용 | 웹 검색(Bing) 쿼리는 DPA 밖이므로 민감정보가 든 질문에는 웹 검색을 끔. 한국에서 가입한 테넌트는 대화를 한국에 저장하지만 처리 위치는 약정하지 않음(국외이전으로 봄). 비영리 가격은 1인 월 25.50달러(연 결제)이고 Microsoft 365 라이선스가 따로 필요 | 2026-11-20 |
| **일반 개인정보까지** | Gemini API 유료(Google AI Studio에서 만든 키에 결제 계정을 연결한 경우) | **적혀 있지 않음.** 약관(2026-03-23 효력)은 유료 서비스에 Cloud DPA가 아니라 「Data Processing Addendum for Products Where Google is a Data Processor」를 적용. 이 DPA의 처리 항목은 "프롬프트와 응답에 든 개인정보"뿐 | 학습에 쓰지 않음. 오남용 감시로 55일 보관하고, 의심 활동이 이어지면 Google 직원이 볼 수 있음. 민감정보는 Gemini Enterprise Agent Platform으로 처리 | 2026-10-28 |
| | AWS Bedrock | **적혀 있지 않음.** AWS DPA는 고객 데이터를 "업로드한 개인정보"로 정의할 뿐, 민감정보를 넣는다는 문구도 빼는 문구도 없음 | AWS와 모델 제공 업체는 입력·출력을 학습에 쓰지 않음. 오남용 감시를 위한 보관 조건은 모델마다 다름. Claude Opus 5.6과 Fable 5·5.1·5.2를 쓰려면 기관이 AWS 직원의 검토를 허용해야 함. 무보관 승인을 받은 계정을 제외하고 AWS가 모든 입력·출력을 최대 30일 보관하며, 오남용이 의심되면 AWS 직원이 검토할 수 있음. OpenAI 모델은 오픈 가중치 모델을 제외하고 오남용이 의심되는 대화를 기본적으로 최대 30일 보관. 민감정보는 AWS와 별도 계약 조건을 확인하기 전에는 처리하지 않음. 서울 리전의 Claude Opus 5·Sonnet 5는 한국 안에서만 처리(3절). 직원이 바로 쓰는 채팅 화면은 없어 앱을 만들어야 함 | 2026-11-20, 보관 정책은 2026-12-23 |
| | ChatGPT Business·Enterprise, OpenAI API | **받지 않는 것을 전제로 함.** OpenAI DPA(v.010126) 처리 설명 5번 "No sensitive data is intended to be transferred unless the user includes it unexpectedly in unstructured data" | 학습에 쓰지 않음. API 오남용 감시 기록은 기본 30일. 기관에 적용되는 Services Agreement 5.3조가 DPA를 계약에 포함함. 별도 서명본은 [DPA 한국어 페이지](https://openai.com/ko-KR/policies/data-processing-addendum/) 하단의 전자서명 양식으로 요청. 민감정보가 필요하면 업체에 개별 계약을 문의. 미국 HIPAA용 BAA는 API에 있고 ChatGPT Business에는 없으며, 미국 의료기관용이라 한국 기관에 적용되는지 공식 언급이 없음 | 2026-11-20 |
| | Claude Team·Enterprise, Claude API | **없음으로 정함.** Anthropic DPA(2025-02-24 효력) B.3 특별범주 개인정보 "None". B.1·B.2는 고객이 정하는 항목이지만 B.3은 업체가 정한 문구 | 학습에 쓰지 않음. Anthropic은 일반적으로 API 입력·출력을 30일 안에 삭제하며, 기관은 무보관(ZDR)을 별도로 협의할 수 있음. 다만 Claude Opus 5.6과 Fable 5·5.1·5.2는 기본적으로 입력·출력을 최소 30일 보관함. 기존 무보관 계약이 있어도 해당 모델에 무보관을 적용하려면 Anthropic의 자격 확인을 받고 추가 조건을 충족해야 함. Microsoft Foundry, Google Cloud의 Anthropic 관리형, Claude Platform on AWS로 써도 Anthropic 계약이 적용됨(Foundry는 한국의 Enterprise 계정을 받지 않음). Bedrock으로 쓰면 AWS 계약(위 줄). 민감정보가 필요하면 업체에 개별 계약을 문의. 미국 HIPAA용 BAA는 Enterprise와 API에 있지만 미국 의료기관용이라 한국 기관에 적용되는지 공식 언급이 없음 | 2026-11-20, 보관 정책은 2026-12-23 |
| **개인정보 없음만** | Gemini Enterprise Agent Platform 익스프레스 모드(express mode) 키 | **개인정보 처리 금지.** 익스프레스 모드 약관 3.2 "Customer will not use the Express Mode Offerings to process personal data". 미리 보기(Pre-GA) 서비스이고 @gmail.com 계정의 무료 90일 체험용 | 연습과 시연에만 씀. 이름이 같은 Agent Platform이라도 이 키로는 개인정보를 처리하지 않음. Workspace 계정은 익스프레스 모드를 쓸 수 없고 일반 Google Cloud 프로젝트에서 키를 만듦 | 2026-10-28 |
| | 네이버클라우드 CLOVA Studio | **개인정보를 넣지 않게 함.** 약관(민간 2025-07-17, 공공 2025-10-23) 제10조가 '고객 데이터'에 포함되지 않아야 할 사항으로 개인정보를 적고, 업체가 서비스 관련 정보를 품질·기능 개선에 쓸 수 있다고 적음 | 국내 업체·국내 처리라도 이 약관으로는 개인정보를 처리하지 않음. 개인정보 없는 문서 작업에 씀 | 2026-11-20 |
| | 무료 서비스, 결제를 연결하지 않은 API 키, 직원 개인 계정 | 해당 없음. Gemini API 무료 약관은 "Do not submit sensitive, confidential, or personal information"이라고 적음 | 입력을 학습이나 제품 개선에 쓰고 사람이 읽을 수 있음. 개인 계정은 어떤 등급이든 기관 업무에 쓰지 않음 | 2026-10-28 |

업스테이지(Solar)는 약관상 유료 입력을 학습에 쓰지 않고 국내 처리 주소(`kr.api.upstage.ai`)가 있습니다. 다만 국내 처리는 비공개 시험(Closed Beta) 단계이고 DPA의 민감정보 문구를 확인하지 못해 칸을 정하지 않았습니다(2026-11-20).

### 표를 볼 때 함께 알아 둘 것

- 주요 업체는 모두 법이나 법원·행정기관의 명령이 있으면 데이터를 내줄 수 있다고 계약에 적습니다. 정부가 열람할 위험은 업체를 가르는 기준이 아닙니다.
- 오남용 감시 기록이 남고 업체 직원이 일부를 볼 수 있는 서비스로 민감정보를 처리하면, 동의서와 처리방침에 그 사실을 적습니다. 상담 기록은 자해·학대 내용 때문에 안전 필터에 걸리기 쉽습니다.
- 처리 위치는 칸을 가르는 기준이 아닙니다. 대부분 해외에서 처리될 수 있으므로 국외이전으로 보고 처리방침에 적습니다(3절).
- 학습에 쓰지 않는지는 개인 설정이 아니라 기관 계정에 적용되는 약관과 DPA로 확인합니다. 개인 계정에서 학습을 꺼 둔 것은 인정하지 않습니다.
- 미국 HIPAA용 BAA는 HIPAA에 따른 계약입니다. BAA가 있어도 한국 법의 민감정보 동의와 국외이전 요건은 그대로 갖춥니다.

### 직원이 채팅창에서 쓸 때

직원이 채팅창에 기록을 붙여 넣으면 거부한 당사자를 빼는 서버 확인과 전송 기록을 갖출 수 없습니다. 그래서 담당자가 명부의 'AI 처리 거부'와 '민감정보 동의' 표시를 직접 확인하고, 위 표에서 그 정보 등급의 칸에 있는 기관 계정의 채팅만 씁니다. 민감정보는 기관 Workspace의 Gemini나 Microsoft 365 Copilot에서 웹 검색을 끄고 다룹니다. ChatGPT Business·Enterprise와 Claude Team·Enterprise의 채팅창에서는 민감정보를 다루지 않습니다. 학대를 신고한 사람의 정보, 피해자가 지내는 곳·연락처, 주민등록번호는 채팅창에서도 AI로 처리하지 않습니다. 확인할 것과 쓰는 동안 지킬 것은 [`ai-guideline.md`](../../agency/ai-guideline.md) 2부 2장에 있습니다.

## 2. 앱에서 AI API로 처리하기

상담·사례관리 앱이 기록을 AI API로 처리하려면 개발 전에 아래 다섯 가지를 차례로 확인합니다. 마스킹은 이 조건을 대신하지 않습니다. 조건을 모두 갖추면 마스킹하지 않고 처리할 수 있습니다.

### 개발 전에 확인할 것

**① 지자체 위수탁 협약.** 협약에 개인정보 반출이나 클라우드 이용을 제한하는 조항이 있으면 다른 조건을 갖춰도 데이터를 전송할 수 없습니다. 기관은 이용자의 개인정보를 보호할 의무와 별도로 지자체와 맺은 계약도 지켜야 합니다. 정부 업무 시스템(희망이음 등)에서 받은 자료는 그 시스템의 이용 기준과 위탁 협약이 허용하는 범위에서만 이 기능으로 처리하고, 허용 범위를 확인하지 못했으면 대상에서 뺍니다. 에이전트 브라우저로 이 시스템의 화면을 읽을 때는 [`agent-browser.md`](../assess/agent-browser.md)에 따라 확인합니다.

**② 업체 계약.** 1절 표에서 그 정보 등급을 맡는 도구를 고릅니다. 기관은 계약에 금지 조항이 없다는 것만으로 그 도구를 '민감정보까지' 칸에 넣지 않습니다. 앱은 채팅 제품이 아니라 API를 쓰고, API에는 그 업체의 DPA가 적용됩니다. 같은 업체라도 키를 만든 곳에 따라 계약이 달라지므로 아래 "키 발급과 호출 방식"을 따릅니다.

**③ 민감정보 별도 동의.** 건강, 장애, 정신건강은 「개인정보 보호법」 제23조의 민감정보이므로 별도 동의를 받습니다. 학대 이력은 법이 정한 목록에 없지만, 상담 기록에서는 대개 상해, 진단, 정신건강 같은 건강정보와 함께 적히므로 이 동의의 대상이 됩니다. 건강정보가 없는 학대 이력도 민감정보에 준해 보호합니다([`workflow.md`](../workflow.md) 1단계). 동의는 [`consent.md`](../../agency/consent.md) 양식 A ④나 양식 C ③으로 받고, 지자체 위탁 사무의 법령 근거는 같은 문서 1부 1절에서 확인합니다. 만 14세 미만 아동의 정보는 법정대리인의 동의를 따로 받습니다. 마스킹을 해도 이 동의는 필요합니다.

**④ 국외이전 근거와 안내.** 입력을 학습에 쓰지 않는 기업용 계약의 해외 AI API로 개인정보를 처리하면 국외 처리위탁으로 볼 수 있고, 근거를 고르는 기준은 클라우드 보관과 같습니다. 계약이 있는 당사자 본인의 기록을 그 서비스를 위해 정리하면 「개인정보 보호법」 제28조의8 제1항 제3호에 따라 처리방침에 공개하는 것으로 근거를 갖출 수 있습니다. 공개할 항목은 이전 항목, 국가, 시기와 방법, 이전받는 자, 목적과 보유 기간, 거부 방법과 효과입니다. 계약이 없는 사람의 정보이거나 홍보·연구처럼 서비스와 관계없는 일에 쓸 때만 제1호의 별도 동의를 받습니다([`consent.md`](../../agency/consent.md) 1부 1절 "동의가 필요한 경우"). 판단 기준은 [`consent.md`](../../agency/consent.md) 1부 1절, 처리방침 조항 예시는 3부에 있습니다.

AI로 처리한다는 사실과 거부하는 방법은 양식 A ⑤나 양식 C ①로 알립니다. 「개인정보 보호법」 제22조 제5항에 따라 선택 동의를 거부했다는 이유로 서비스를 거부하지 않고, AI 처리를 거부한 당사자의 기록은 담당자가 직접 정리하는 절차를 마련합니다. 이 절차는 [`consent.md`](../../agency/consent.md) 2부 참고 1과 [`ethics.md`](../assess/ethics.md)에 있습니다.

**⑤ 앱의 실제 동작.** 마스킹 코드보다 보내도 되는 기록인지 서버에서 검증하는 코드를 먼저 만듭니다.

- 서버는 명부의 `AI처리_가능` 값이 참인 당사자의 기록만 처리합니다. 민감정보가 든 기록은 `동의_민감정보`도 참이어야 합니다. 두 값의 정의는 [`single-source.md`](../data/single-source.md)에 있습니다. 화면에서 버튼만 숨기지 않고 서버에서 두 값을 다시 확인합니다.
- 두 값 가운데 하나라도 거짓인 당사자의 화면에는 AI 기능을 표시하지 않고, 담당자가 직접 작성하는 기능만 제공합니다.
- 앱은 AI 결과만 저장하고, AI로 보내려고 만든 사본은 따로 저장하지 않습니다. 기록은 이미 사례관리 기록에 있습니다.
- API 키는 서버(GAS 스크립트 속성, Workers secret)에만 두고 화면 코드에 넣지 않습니다.
- 앱은 누가 언제 어느 기록을 처리했는지 호출 기록을 남기고 2년 보관합니다([`requirements.md`](requirements.md) 요건 8). 로그와 오류 보고에는 기록 내용을 남기지 않습니다.
- 동의서의 '학습에 사용하지 않음', '즉시 파기' 문구는 실제 API 정책과 맞아야 합니다. 기관이 만든 사본을 바로 지워도 업체가 요청을 30일 보관하면 두 기간을 나눠 알립니다([`consent.md`](../../agency/consent.md) 1부 3·4절). 마스킹하지 않는 앱의 동의서에는 '직접 식별정보를 마스킹합니다'라는 문구를 남기지 않습니다.
- AI에는 요약, 초안, 검토 후보까지만 맡깁니다. 급여나 서비스 자격을 자동으로 결정하게 하지 않고, 위험도 예측·분류·점수 기능은 기관의 사전 검토 없이 만들지 않습니다. 인공지능기본법의 고영향 AI와 자동화된 결정에 해당하는지 검토한 결과와 허용 범위를 `DECISION.md`에 적습니다.
- 통계 기능은 AI에 집계 함수만 연결하고, 행을 조회하는 함수나 시트 전체 읽기 권한은 주지 않습니다. 기준은 [`ai-features.md`](ai-features.md)에 있습니다.

### 조건을 모두 갖춰도 처리하지 않는 정보

학대를 신고한 사람이 누구인지 알 수 있는 정보, 학대·폭력 피해자가 지금 머무는 곳과 연락처, 주민등록번호는 동의와 계약을 모두 갖춰도 AI로 처리하지 않습니다.

- 아동학대처벌법 제10조 제3항과 노인복지법 제39조의6 제3항은 신고한 사람이 누구인지 다른 사람에게 알리지 못하게 합니다. 장애인학대 신고인에게는 장애인복지법 제59조의6에 따라 「특정범죄신고자 등 보호법」의 보호조치를 준용합니다. 신고한 사람이 알려지면 보복을 당할 수 있고, 다음 사람이 신고를 망설이게 됩니다.
- 피해자가 머무는 곳이 가해자에게 알려지면 피해자가 다시 위험해집니다. 아동학대처벌법 제35조 제3항과 가정폭력처벌법 제18조 제3항은 피해 아동이 다니는 학교와 어린이집의 교직원에게도 입학·전학 사실을 가해자인 친권자를 포함해 누구에게도 알리지 못하게 합니다.
- 법이 AI 사용을 따로 금지한 것은 아닙니다. 이 정보는 법이 가장 강하게 보호하고, 한 번 새어 나가면 되돌릴 수 없으며, 기록을 요약하는 데 필요하지 않습니다. AI가 만든 요약과 초안이 이 정보를 보고서나 회의 자료로 옮길 수도 있습니다. 그래서 기관 기준으로 처리하지 않습니다.

기록 서식에서 이 정보를 상담 내용과 다른 칸에 적게 하면, 앱은 그 칸만 빼고 처리할 수 있습니다. 상담 내용 안에 섞여 적혔다면 처리하기 전에 담당자가 지웁니다. 다섯 가지 조건을 모두 갖추면 이 정보를 뺀 나머지는 마스킹하지 않고 처리할 수 있습니다.

### 키 발급과 호출 방식

같은 업체의 같은 모델이라도 키를 어디서 어떻게 만들었는지에 따라 적용되는 계약이 다릅니다. 앱을 만드는 AI는 아래 기준대로 키와 호출 주소를 고르고, 고른 결과를 `DECISION.md`의 AI 기능 항목에 적습니다. Google 절차는 2026-10-28에, Azure 배포 유형과 한국 리전 처리는 2026-11-20에 공식 문서로 확인했습니다.

**Google: 민감정보는 Gemini Enterprise Agent Platform을 기관 Google Cloud 프로젝트에서 부릅니다**

| 구분 | 민감정보까지(S) | 일반 개인정보까지(P) | 개인정보 금지 |
|---|---|---|---|
| 제품 | Gemini Enterprise Agent Platform(옛 Vertex AI) | Gemini API(Google AI Studio) | Agent Platform 익스프레스 모드(express mode) |
| 키를 만드는 곳 | 기관 Workspace 계정으로 만든 Google Cloud 프로젝트. 결제 계정 연결 필수 | Google AI Studio의 API 키. 결제 계정을 연결해야 유료 서비스 | 익스프레스 모드 화면(@gmail.com 계정, 무료 90일) |
| 인증 | 운영: 서비스 계정 기반의 애플리케이션 기본 사용자 인증 정보(ADC). 시험: 서비스 계정에 묶은 Google Cloud API 키 | AI Studio API 키(`x-goog-api-key` 헤더) | 익스프레스 모드 키 |
| 호출 주소 | `aiplatform.googleapis.com` | `generativelanguage.googleapis.com` | `aiplatform.googleapis.com`(주소가 같으니 키가 어디서 왔는지로 구분) |
| 적용 계약 | Cloud DPA(민감정보 포함) | 「Data Processing Addendum for Products Where Google is a Data Processor」(민감정보 문구 없음) | 익스프레스 모드 약관 3.2 "개인정보 처리 금지" |

Agent Platform의 키는 공식 문서 "Get a Google Cloud API key"의 "existing Google Cloud user with a billing account" 절에 따라 만듭니다.

1. 기관 Workspace 계정으로 Google Cloud 콘솔에 들어가 이 앱 전용 프로젝트를 만들고, 결제 계정을 연결하고, Agent Platform API를 켭니다. 익스프레스 모드로 시작하지 않습니다.
2. 운영에서는 API 키 대신 서비스 계정과 ADC를 씁니다. Google도 운영에는 ADC를 권합니다. 앱 서버가 Cloud Run 같은 Google Cloud에서 돌면 서버에 서비스 계정을 붙이고 키 파일을 만들지 않습니다.
3. 시험 단계에서 API 키가 필요하면 서비스 계정에 묶은 키를 만듭니다.
   - 조직 정책 `iam.managed.disableServiceAccountApiKeyCreation`이 켜져 있으면 조직 정책 관리자가 이 프로젝트에서만 끕니다. 권한이 없으면 키 대신 ADC를 씁니다.
   - IAM 및 관리자 > 서비스 계정에서 서비스 계정을 만들고, 문서가 안내하는 역할(Gemini Enterprise Agent Platform Express User (Beta))만 줍니다. 역할 이름에 Express가 들어가지만, 공식 문서가 결제를 연결한 일반 프로젝트의 절차에서 안내하는 역할이며 익스프레스 모드 가입과는 별개입니다.
   - API 및 서비스 > 사용자 인증 정보 > 사용자 인증 정보 만들기 > API 키에서 "서비스 계정을 통해 API 호출 인증"을 선택하고 위 서비스 계정을 고릅니다.
4. Google Gen AI SDK를 쓰면 환경 변수 `GOOGLE_CLOUD_PROJECT`(프로젝트 ID), `GOOGLE_CLOUD_LOCATION`, `GOOGLE_GENAI_USE_ENTERPRISE=True`를 서버에만 둡니다. 이 값이 없으면 SDK가 AI Studio의 Gemini API로 갈 수 있으므로 호출 주소가 `aiplatform.googleapis.com`인지 첫 호출에서 확인합니다.
5. `GOOGLE_CLOUD_LOCATION=global`은 어느 나라에서든 처리합니다. 서울(`asia-northeast3`)을 지정해도 지금 쓸 수 있는 모델은 서울 처리를 보장하지 않으므로(3절), 어느 쪽이든 국외이전으로 처리방침에 적습니다.

**Azure: 민감정보는 Microsoft Foundry에 배포한 정식 모델을 앱 서버에서 부릅니다**

- **쓰는 방식:** Foundry 포털(ai.azure.com) > 모델 > 배포 > 세부 정보 탭의 대상 URI(엔드포인트)와 키를 앱 서버의 환경 변수에 넣고, 서버가 API를 호출합니다. 이 방식이 '민감정보까지' 칸에 해당합니다.
- **플레이그라운드:** 같은 배포를 포털에서 시험하는 화면입니다. 플레이그라운드로는 거부한 당사자를 빼는 서버 확인과 호출 기록을 남길 수 없으므로 가상 데이터로만 시험합니다.
- **정식 모델만:** 모델 카탈로그나 배포 세부 정보에 미리 보기(Preview) 표시가 있는 모델과 기능에는 Microsoft DPA의 일부 조항이 적용되지 않습니다. 플레이그라운드의 "메모리"처럼 미리 보기로 표시된 기능도 켜지 않습니다.
- **웹 검색:** Grounding with Bing을 켜면 고객 데이터가 Azure 규정 준수 경계 밖으로 나가고 DPA가 적용되지 않습니다. 앱 코드에도 웹 검색 도구를 붙이지 않습니다.
- **배포 유형과 처리 위치:** 글로벌 표준(GlobalStandard)은 어느 Azure 리전에서든 처리하고, 데이터 영역(Data Zone)은 아시아·태평양(APAC) 안에서 처리합니다. 둘 다 계약 칸은 '민감정보까지'이지만 한국 밖이므로 국외이전으로 적습니다. 한국 안 처리는 Korea Central의 Regional Provisioned 배포만 되는데, 처리량을 미리 사는 큰 기관용 방식이고 리전에 남는 용량이 없으면 만들 수 없습니다.
- **키 관리:** 키는 서버의 비밀값으로만 두고 화면 코드, 저장소, 캡처 이미지에 남기지 않습니다. 키가 노출되면 포털에서 바로 다시 만듭니다.

### 비용

Anthropic, Google, OpenAI의 비영리 혜택은 채팅 화면을 쓰는 사용자당 요금제에만 적용되고 API 요금에는 적용되지 않습니다. Google은 Workspace와 Gemini 앱을 비영리단체에 무료로 제공합니다. Microsoft는 비영리단체에 연 2,000달러의 Azure 크레딧을 주고, 이 크레딧으로 Azure OpenAI를 쓸 수 있습니다. API는 실제 입력·출력 토큰 사용량만큼 과금됩니다.

| 예: 상담 기록 하루 500건, 건당 약 1,000자 입력·요약 출력 | 하루 | 한 달(30일) |
|---|---|---|
| Claude Haiku 4.5 ($1 / $5 per MTok) | 약 $2 | 약 $60 |
| Claude Sonnet 5 ($2 / $10 per MTok) | 약 $3.5 | 약 $105 |
| 같은 일을 Batch API로(50% 할인, 야간 일괄 처리) | 절반 | 절반 |

이 가격이면 건당 약 $0.004(Haiku)~$0.007(Sonnet)이고, 연 1,500건(하루 4건 안팎)이면 연 $6~11 정도입니다. 기관의 기록 건수를 곱해 계산합니다.

### 앱을 만드는 AI에게 줄 요구사항

에이전트에게 AI API 호출 기능을 맡길 때는 마스킹 사양만 주지 말고 아래 요구사항을 함께 전달합니다.

```
AI API 호출 (사례기록 → API)
- 개발 전 확인: 지자체 협약, 업체 DPA의 민감정보 처리 조건과 학습 미사용, 민감정보 동의, 개인정보 처리방침의 AI 업체 기재(국외이전 근거)
- 명부의 AI처리_가능이 참인 기록만 보낸다. 민감정보가 든 기록은 동의_민감정보도 참이어야 한다. 판정은 서버 쪽에서
- 정해진 업무(요약·정리 초안)에만 호출한다. 예측·분류·점수 기능은 기관이 수집 목적에 새로 적고 사전 검토를 거쳐 정한 경우가 아니면 만들지 않는다
- 신고자 정보 칸, 피해자의 거처·연락처 칸, 주민등록번호는 보내지 않는다
- 결과만 저장하고 AI에 보낸 사본은 따로 저장하지 않는다. API 키는 서버에서만 관리하고 호출 기록은 2년 보관한다
- 로그와 오류 보고에 기록 내용을 남기지 않는다
- 무료 등급 API 금지. 요약·초안까지만, 판정·자격 결정에는 쓰지 않는다
- 마스킹은 기관이 선택한 범위에만 적용. 마스킹하지 않으면 동의서의 "식별정보 제거" 문구를 삭제

마스킹 (기관이 선택한 경우, 4절)
- 질병명·심리상태·장애유형은 유지. 이름·주소·기관명·연락처·날짜·나이는 마스킹 또는 일반화
- 이름은 의미 없는 임의 토큰보다 역할 태그로 치환: [당사자] [모] [부] [자녀1] [담당] [협력기관1]
- 같은 사람은 매번 같은 태그로 (비밀키 기반 결정적 치환). 매핑표와 키는 국내, 따로 보관
- 이름 뒤 조사(이/가/은/는/을/를/에게/씨/님)까지 함께 탐지하고, 바꾼 뒤 받침에 맞게 조사를 다시 붙인다
- 별칭·줄임말 사전(철수, 김씨, 큰애, 둘째, 할머니)을 당사자 명부에서 자동 생성
- 주민번호·전화·계좌·차량번호는 형식(패턴)으로 탐지한다
- 학교·병원·기관은 공공데이터 목록(학교알리미·심평원·복지부·행정동코드)과 대조해 종별로 바꾼다
- 나이는 5세 단위, 지역은 시군구 단위, 날짜는 월 단위로 일반화. 관할이 작으면 옛 장애등급은 장애 정도로, 질병명은 상위 범주로 일반화
- 마스킹과 복원은 국내 환경에서만 수행. AI API에는 마스킹된 데이터만 전송
- 어느 단계에서 무엇을 탐지했는지 로그로 남긴다
```

## 3. AI가 처리되는 위치

API 주소나 클라우드 리전이 한국이어도 모델 추론까지 한국 안에서 이루어진다고 볼 수 없습니다. 다음 표는 주요 서비스에서 추론을 한국 안으로 고정할 수 있는지 2026년 10월 28일과 11월 20일에 공식 문서로 확인한 결과입니다.

| 서비스 | 한국 안에서만 추론되나 | 확인 결과 | 확인일 |
|---|---|---|---|
| Anthropic API | ❌ | `inference_geo`는 `global`(기본)·`us` 둘뿐. 저장 위치(workspace geo)도 `us`만 있음 | 2026-10-28 |
| OpenAI API | ❌ | 한국 데이터 레지던시(`kr.api.openai.com`)는 **저장만** 한국이고 처리는 아님. 처리까지 고정되는 곳은 미국·유럽·UAE뿐 | 2026-10-28 |
| AWS Bedrock 서울(ap-northeast-2) | 일부 모델 | 2026-09-29부터 Claude Opus 5와 Sonnet 5는 **리전 내 추론(in-region)**으로 서울 안에서만 처리. 구조화 출력도 지원. 그 밖의 현행 Claude(Haiku 4.5, Sonnet 5.5, Opus 5.5, Fable 등)는 서울 리전 내 추론이 없고 Global만 있음. 한국 전용 지역 프로필은 없음 | 2026-11-20 |
| Azure Korea Central | 예약 배포만 | GPT 모델은 종량제 Standard(리전 고정) 배포가 없고 Global(전 세계)과 APAC Data Zone(아시아·태평양 여러 나라)만 있음. 처리량(PTU)을 미리 사는 Regional Provisioned Managed 배포(GPT-5.2, GPT-5.4 등)에서만 한국 안에서 처리하고, 리전에 남는 용량이 없으면 만들 수 없음. 작은 기관이 실제로 쓰게 되는 것은 Global이므로 국외이전으로 봄 | 2026-11-20 |
| Gemini Enterprise Agent Platform(옛 Vertex AI) 서울(asia-northeast3) | ❌ (사실상) | 데이터 레지던시 표에서 서울의 ML 처리를 보장하는 모델은 Gemini 2.5 Flash 128k뿐인데, 이 모델은 모델 버전 표에서 2026-10-20 종료로 되어 있어 새로 쓸 수 없음. 그 뒤의 Gemini 모델(3.x, 4)과 Claude 등 파트너 모델은 서울 처리 보장이 없음. Global 엔드포인트는 어디서든 처리함 | 2026-11-20 |

업체의 자체 API로는 추론을 한국 안으로 고정할 수 없습니다. 2026년 11월 20일 기준으로 한국 안에서 추론하는 경로는 Bedrock 서울의 Claude Opus 5·Sonnet 5와 Azure의 Regional Provisioned 배포 두 가지입니다. Azure 쪽은 처리 용량을 미리 사는 큰 기관용이어서, 작은 기관에게는 Bedrock 서울이 사실상 유일한 경로입니다. 처리 위치와 계약은 따로 봅니다. Bedrock의 계약은 1절 표에서 '적혀 있지 않음'입니다.

가능한 모델과 배포 방식은 자주 바뀝니다. 한국 안 추론 경로를 쓰려면 계약 전에 그 모델의 리전 표를 다시 확인하고, 해외 인력이 접근할 수 있는지도 [`consent.md`](../../agency/consent.md) 1부 2절에 따라 확인한 뒤 그 결과를 `DECISION.md`에 적습니다. 그 밖의 해외 AI API를 쓰는 앱은 국내 리전 이름만 보고 국외이전 검토를 생략하지 않고, 국외이전 근거를 갖춰 처리방침에 적습니다.

다음 경우에는 한국 리전 안에서만 추론하는 클라우드 모델, 국내 클라우드의 소형 오픈 모델, 기관 내부 모델을 따로 검토할 수 있습니다.

| 경우 | 검토할 것 |
|---|---|
| 지자체 협약에 반출 제한이 있음 | 협약이 국내 클라우드 사용도 제한하는지 확인한 뒤 국내 처리 서비스를 검토합니다. 클라우드 사용 자체가 제한되면 AI 기능을 뺍니다. |
| 해외 처리를 거부한 당사자가 많음 | 그 당사자의 기록만 국내 모델에서 처리하거나, 기관 전체의 AI 처리 환경을 국내로 구성합니다. |
| 관할 지역이 작아 재식별 위험이 높음 | 처리 위치와 별개로 역할 태그와 일반화를 적용합니다. 국내에서 처리해도 재식별 위험은 남습니다. |

모든 처리를 국내에서 하면 국외이전 요건은 빠지지만 민감정보 동의, 처리위탁 공개, 업체 계약, 지자체 협약, 접속기록 2년 보관 요건은 그대로 적용됩니다.

## 4. 선택: 마스킹으로 처리하는 정보 줄이기

### 마스킹은 선택이고, 필요한 만큼만 처리하는 것은 의무입니다

마스킹은 의무가 아닙니다. 지자체 협약, 업체 계약, 동의서, 처리방침, 앱 동작이 2절의 조건을 갖추면 기관은 민감정보를 마스킹하지 않고 처리할 수 있습니다. 반대로 마스킹을 했다고 동의나 국외이전 근거가 면제되지 않습니다. 다만 필요 없는 정보를 처리하지 않는 것은 「개인정보 보호법」 제3조의 의무입니다. 그래서 사후 마스킹보다 기록할 때 실명 대신 역할 태그를 쓰는 방법을 먼저 검토합니다. 마스킹해도 지자체 협약의 반출 제한은 풀리지 않으므로, 협약이 가명정보의 반출도 제한하는지 협약서를 직접 확인합니다.

마스킹은 다음 경우에 재식별 위험을 낮추거나 기관의 보호 조치를 보여 주는 데 도움이 됩니다.

- **관할 지역이 작을 때:** 읍·면 단위에서는 이름을 지워도 나이, 가족 형태, 장애 유형을 합쳐 개인을 알아볼 수 있습니다. 직접 식별정보를 지우고 일반화도 함께 적용합니다.
- **동의를 받지 못한 기록을 통계나 경향으로만 분석할 때:** 기관이 원래 기록과 맞춰 볼 수 있는 매핑 테이블을 보관하면 그 기록은 여전히 개인정보이므로, 마스킹만으로 동의가 면제되지는 않습니다.
- **지자체 담당자에게 보호 조치를 설명해야 할 때:** 마스킹 정책, 탐지 로그, 표본 검수 결과를 안전조치의 근거로 보여 줄 수 있습니다.
- **사례기록 서식을 새로 설계할 때:** 실명 대신 역할 태그를 쓰면 사후 마스킹 비용이 줄고, AI가 가족 관계를 제대로 파악합니다.

### 사례기록은 이름을 지워도 누구인지 알아보기 쉽습니다

사례기록에는 당사자뿐 아니라 가구원, 이웃, 유관기관 담당자의 이름과 관계가 함께 적힙니다. 행정복지센터, 정신건강복지센터, 병원, 학교 같은 기관명은 지역 정보와 합쳐지면 개인을 추정하는 단서가 됩니다. 읍·면 단위에서는 `40대 한부모, 지체장애, 자녀 둘` 같은 조합만으로도 특정 당사자를 추정할 수 있습니다.

> "작년에 아버지 돌아가시고 어머니가 요양원 가신 뒤로"

이 문장에는 이름이나 연락처가 없지만, 가족이 사망한 시점과 시설에 입소한 시점을 합치면 특정인을 알아볼 수 있습니다. 정규식이나 개체명 인식(NER)은 이런 간접 식별정보를 찾기 어렵습니다. 그래서 자동 마스킹 결과를 익명정보로 보지 않고, 마스킹된 데이터가 노출되어도 문제가 없다고 가정하지 않습니다.

### 마스킹 설계 원칙

**식별정보와 분석에 필요한 민감정보를 나눕니다.**

> "40대 여성, 주요우울장애 진단, 3개월째 약물 중단, 야간 각성 호소"

이 문장에는 건강과 심리 상태가 담겨 있지만 이름, 주소처럼 개인을 직접 식별하는 정보는 없습니다. AI 분석에 필요하면 질병명, 심리 상태, 장애 유형은 남기고 이름, 주소, 기관명은 마스킹합니다. 민감한 단어를 모두 지우면 분석 목적을 이룰 수 없고, 별칭이나 지역 정보를 남기면 재식별 위험이 줄지 않습니다. 관할 지역이 작거나 다른 정보와 합칠 수 있으면 이런 문장도 재식별될 수 있으므로, 실제 데이터 범위를 기준으로 판단합니다.

**가명정보를 익명정보로 다루지 않습니다.** 이름을 `[당사자]`로 바꿔도 기관이 `[당사자]`와 실제 당사자를 연결하는 매핑 테이블을 보관하면 그 기록은 여전히 개인정보입니다. 국외이전 근거와 민감정보 동의가 그대로 필요합니다. 통계·연구용 가명정보 특례인 「개인정보 보호법」 제28조의2는 개별 당사자에게 서비스를 제공하는 처리에 적용하지 않습니다. 마스킹은 동의나 국외이전 근거를 대신하지 않고 그와 함께 적용하는 추가 보호 조치입니다.

**기록 단계에서 실명을 줄입니다.** 서술형 기록에서 개인을 식별할 수 있는 모든 표현을 자동으로 찾는 도구는 없습니다. 탐지 모델의 정확도를 높이는 것보다 기록 서식에서 실명 입력을 줄이는 편이 만들기도 운영하기도 쉽습니다. 상담자가 기록할 때 실명 대신 아래 역할 태그를 쓰도록 서식을 설계합니다.

```
[당사자], [모], [부], [조모], [자녀1], [자녀2], [담당], [협력기관1]
```

`PSEUDO_A7F3`처럼 의미 없는 토큰보다 `[모]`, `[자녀1]`처럼 관계를 나타내는 태그를 써야 AI가 가족 관계를 더 잘 파악합니다. 서식 변경은 [`forms.md`](../assess/forms.md)의 양식 점검 단계에서 정하고, 기록 테이블의 열은 [`single-source.md`](../data/single-source.md)에 따라 설계합니다. AI API로 처리할 가능성이 있는 기록이라면 처음부터 역할 태그를 적용해야 나중에 기존 기록을 다시 바꾸는 일이 줄어듭니다.

### 마스킹할 항목과 남길 항목

| 마스킹 또는 일반화 | 분석 목적상 유지 |
|---|---|
| 이름, 별칭, 줄임말(철수, 김씨, 큰애, 둘째, 할머니) | 질병명, 진단 |
| 주민번호, 전화, 계좌, 차량번호 | 심리 상태, 정서 |
| 주소, 동·리, 아파트 이름 | 장애 유형 |
| 학교·병원·기관 실명 → 종별로 ("초등학교", "정신건강복지센터") | 가구 형태 ("한부모, 자녀 2") |
| 정확한 날짜 → 월 단위 | 개입 내용, 경과 |
| 정확한 나이 → 5세 구간 | |
| 관할이 작으면 추가 적용: 옛 장애등급(1~6급) → 장애 정도(심한·심하지 않은), 질병명 → 상위 범주(KCD 3자리) | |

마지막 행을 적용할 때도 장애 유형과 질병명은 지우지 않습니다. 2019년 7월에 폐지된 옛 등급으로 적힌 `지체장애 3급`은 `지체장애, 장애의 정도가 심한 장애인`으로 바꿉니다. 1~3급은 심한 장애인, 4~6급은 심하지 않은 장애인입니다. `F32.1`은 `F32(우울 에피소드)`로 범주화합니다.

### 한국어 기록에서 더 처리할 것

- **조사:** `김철수가`, `철수는`, `철수에게`처럼 이름에 조사가 붙은 형태도 탐지합니다. 역할 태그로 바꾼 뒤에는 받침에 맞게 이/가, 은/는을 고칩니다.
- **별칭과 관계 호칭:** 사례기록에는 `철수`, `김씨`, `큰애`, `둘째`, `할머니`처럼 명부의 이름과 다른 표현이 나옵니다. 이용자 명부에서 별칭 사전을 함께 관리합니다.
- **작은 관할 지역:** 나이는 5세 구간, 지역은 시·군·구, 날짜는 월 단위로 일반화하고, 실제 재식별 위험과 분석 품질을 표본으로 확인해 수준을 정합니다.

### 마스킹을 운영할 때

- 마스킹과 매핑 테이블을 이용한 복원은 국내 환경에서만 합니다. 매핑 테이블과 암호화 키는 서로 다른 저장소에 보관합니다.
- 마스킹된 기록 가운데 일부를 주 1회 사람이 확인해 남은 식별정보를 찾고, 찾은 건수와 수정 결과를 기록합니다. 도구 하나의 결과만 믿고 표본 검수를 빼지 않습니다.
- 마스킹 항목, 일반화 수준, 사용한 도구, 허용한 오탐·미탐 기준을 `DECISION.md`에 적습니다.

### 개발자·에이전트용 부록

이 부록은 마스킹 파이프라인을 만드는 개발자와 에이전트를 위한 설계 예시입니다. 비개발자는 건너뛰어도 됩니다. 기록 서식 단계부터 직접 식별정보를 줄이고, 규칙 기반 탐지와 NER, 일반화를 차례로 적용합니다. 역할 태그를 쓰는 0단계를 빼면 뒤 단계에서 처리해야 할 표현이 크게 늘어납니다. GAS로 만드는 앱은 0~3단계와 5단계를 스크립트로 할 수 있고, 4단계 NER과 Presidio는 파이썬 서버가 있을 때 씁니다.

```
[기록 작성]        0단계  역할 태그 적용: 실명 대신 역할 태그 사용
      ↓
[전처리: 전량 국내]
                   1단계  사전 기반 결정적 치환: 명부에서 사전 자동 생성
                   2단계  형식·체크섬 탐지: 주민번호·전화·계좌·차량번호
                   3단계  공공 사전 매칭: 학교·병원·복지시설·행정동
                   4단계  개체명 인식(NER) 잔여 탐지: 두 모델의 탐지 결과 합집합
                   5단계  일반화: 나이·지역·날짜·등급·질병명을 상위 범주로 변환
      ↓
[마스킹된 데이터] → AI API 호출 → [응답] → 복원(국내) → 담당자 검토
```

| 단계 | 도구 | 용도 및 주의사항 |
|---|---|---|
| 파이프라인 | Presidio | 1~4단계 탐지기를 Recognizer로 등록하고 Anonymizer에서 치환과 복원을 처리합니다. 기본 규칙은 미국 데이터 형식에 맞춰져 있으므로 국내 패턴을 별도로 구현합니다. 프로젝트 저장소 위치가 변경될 수 있어 설치 전에 공식 문서를 확인합니다. |
| 1단계 | pyahocorasick | 수천 개 항목의 다중 패턴 매칭에 사용합니다. |
| 2단계 | ko-pii | 규칙, 사전, 체크섬을 사용하므로 ML 모델이 필요하지 않습니다. 공개된 F1 점수는 대화체 0.66, 서식형 0.79이므로 주민번호·전화번호처럼 형식이 있는 식별자 탐지에만 사용합니다. |
| 4단계 | GLiNER 다국어 + KLUE-NER | 두 모델을 모두 실행하고 탐지 결과의 합집합을 사용합니다. 개인정보 탐지에서는 일부 일반 명사를 잘못 탐지하는 오탐보다 식별정보를 놓치는 미탐의 위험이 더 큽니다. 두 모델 모두 소형 모델이라 CPU에서 실행할 수 있습니다. |
| 5단계 | pseudonymizer | 개인정보위 가이드라인의 일반화·범주화 기법 구현 |
| 검증 | ARX | 실제 명부로 k-익명성을 계산합니다. k가 2~3처럼 낮게 나오면 해당 속성 조합의 일반화 수준을 높입니다. 계산 결과는 마스킹 기준을 정한 근거로 보관합니다. |
| API gateway | llm-guard | Presidio를 연결해 요청과 응답을 모두 검사하고 vault를 이용한 복원까지 처리합니다. AI API 호출 지점이 여러 곳일 때 검토합니다. |

**역할 태그 설계.** 의미 없는 토큰보다 가족이나 담당자 역할을 나타내는 태그를 써야 관계 분석에 필요한 정보가 더 많이 남습니다.

| 방식 | 예 | 판단 |
|---|---|---|
| 임의 토큰 | `PSEUDO_A7F3` | 관계 정보가 없어 관계 분석에 부적합 |
| 역할 태그 | `[당사자]`, `[모]`, `[자녀1]` | 권장 |
| 역할+해시 | `[모#3F]` | 같은 역할이 여럿일 때(외조모·친조모 등) |

여러 상담 기록에서 같은 사람에게 같은 태그를 주려면 비밀 키를 쓰는 HMAC으로 결정적 치환을 만듭니다. 비밀 키는 매핑 테이블과 다른 저장소에 보관합니다.

```python
import hmac, hashlib
def token(name: str, case_id: str, role: str, secret: bytes) -> str:
    h = hmac.new(secret, f"{case_id}:{name}".encode(), hashlib.sha256)
    return f"[{role}#{h.hexdigest()[:4].upper()}]"
```

**한국어 조사 처리.** 이름과 뒤에 붙은 조사를 함께 탐지하고, 역할 태그로 바꾼 뒤 태그의 받침에 따라 이/가·은/는·을/를을 다시 고릅니다.

```
(?P<name>김철수)(?P<josa>이|가|은|는|을|를|에게|께|와|과|도|만|의|씨|님)?
```

**공공 사전.** 학교알리미의 학교 목록, 건강보험심사평가원의 요양기관 현황, 보건복지부의 사회복지시설 목록, 행정안전부의 법정동·행정동 코드를 기관명과 지역명 탐지에 쓸 수 있습니다. 데이터 출처와 갱신 주기를 기록하고 정기적으로 업데이트합니다.

**배포 전 체크리스트.** 2절의 계약, 동의, 처리방침, 서버 검증 조건을 갖춘 뒤에 씁니다.

- [ ] 개인정보 영향평가 대상인지 판단했다(공공기관이거나 대량 민감정보면 대상일 수 있다)
- [ ] 서식에 역할 태그를 적용했다(0단계)
- [ ] 명부에서 인물·기관 사전을 자동으로 만들고 별칭 칸을 두었다
- [ ] 조사 처리와 받침 재조정을 넣었다
- [ ] HMAC 키를 매핑 테이블과 다른 곳에 두었다
- [ ] 공공 사전 4종을 받고 갱신 주기를 정했다
- [ ] NER 모델 두 개를 모두 실행해 결과를 합친다
- [ ] 일반화 규칙을 적용했다
- [ ] 매핑 테이블을 이용한 복원 처리가 국내 환경에서만 이루어진다
- [ ] ARX로 k값을 계산하고 결과에 따라 일반화 수준을 조정했다
- [ ] 어떤 기준으로 이렇게 정했는지 DECISION.md에 적었다
- [ ] 주 1회 표본 검수와 단계별 탐지 로그를 운영 절차에 포함했다

## 5. 확인한 근거

이 문서는 2026년 9월 8일에 각 서비스의 공식 문서를 처음 확인했습니다. 가격·비영리 혜택·추론 위치는 9월 30일, 업체 계약 비교는 10월 2일과 27일, 계약의 민감정보 문구와 추론 위치는 10월 28일에 다시 확인했고, 업체 계약·처리 위치·국내 AI는 11월 20일에 원문을 다시 읽었습니다. 계약, 리전 정책, 가격은 바뀔 수 있으므로 도입 전에 같은 주소에서 최신 내용을 다시 확인합니다.

| 사실 | 출처 | 문서 날짜 |
|---|---|---|
| Anthropic DPA에 금지 조항은 없지만 처리 설명 B.3이 특별범주를 "None"으로 정함 | anthropic.com/legal/data-processing-addendum | 2025-02-24 효력, 2026-10-28 확인 |
| Anthropic 이용약관에 건강정보 제한 없음, 학습 미사용 | anthropic.com/legal/commercial-terms | 2025-06-17 효력 |
| Anthropic API 저장 위치(workspace geo)는 us만, `inference_geo`는 us·global | platform.claude.com/docs/en/manage-claude/data-residency | 2026-10-28 확인 |
| Anthropic API 가격(Haiku 4.5 $1/$5, Sonnet 5 $2/$10, Batch 50%) | platform.claude.com/docs/en/about-claude/pricing | 현행 |
| Anthropic BAA 신청 경로, Team 불가 | support.claude.com 8114513, 13296973, 15455031 | 2026-07-01 ~ 07-23 |
| Anthropic ZDR은 API·Claude Code Enterprise만, 영업팀 경유 | privacy.claude.com 8956058 | 현행 |
| Claude API에서 Claude Opus 5.6과 Fable 5·5.1·5.2의 기본 보관 기간과 무보관 자격 | [Anthropic, Covered Models](https://support.claude.com/en/articles/15425695-covered-models) | 2026-12-23 확인 |
| Anthropic API 보존 기본 30일 | privacy.claude.com 7996866 | 2026-10-28 확인 |
| Anthropic 비영리 할인은 Team $8·Enterprise만(API 없음) | claude.com/solutions/nonprofits | 현행 |
| Google 비영리 혜택은 Workspace(Gemini 앱 포함)에만 있고 Gemini API·Vertex AI 할인은 없음 | support.google.com/nonprofits 17049066, 16245748 | 현행 |
| Supabase DPA가 "Sensitive Data"(건강 등)를 정의하고 고객이 필요한 명시적 동의를 받도록 함 | supabase.com/legal/dpa | 2026-10-28 확인 |
| Firebase 데이터 처리 약관이 고객 개인정보에 특별범주를 포함 | firebase.google.com/terms/data-processing-terms | 2024-08-21 개정, 2026-10-28 확인 |
| Google Cloud DPA "including any special categories of personal data or sensitive data" | cloud.google.com/terms/data-processing-addendum | 2026-06-08 개정, 2026-10-28 확인 |
| Agent Platform 익스프레스 모드 약관 3.2: 개인정보 처리 금지, 3.3: Pre-GA. Workspace 계정은 일반 Google Cloud API 키를 만듦 | cloud.google.com/terms/google-cloud-express, docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys | 2026-10-28 확인 |
| Agent Platform 일반 키 발급: 결제·API 사용 설정, 조직 정책 `iam.managed.disableServiceAccountApiKeyCreation`, 서비스 계정 묶은 API 키, 운영은 ADC 권장. SDK 환경 변수 `GOOGLE_GENAI_USE_ENTERPRISE=True`, 호출 주소 `aiplatform.googleapis.com` | docs.cloud.google.com/gemini-enterprise-agent-platform/models/start/api-keys?usertype=standard, …/models/start/gcp-auth, …/models/start | 2026-10-28 확인 |
| Gemini API는 `generativelanguage.googleapis.com`과 `x-goog-api-key` 헤더, 2026-05-28부터 새 AI Studio 키는 auth key | ai.google.dev/gemini-api/docs/api-key | 2026-10-28 확인 |
| Azure 배포 유형별 처리 위치: Global은 어느 리전이든, Data Zone은 US·EU·APAC 안, Standard·Regional Provisioned는 지정한 지역 안 | learn.microsoft.com … foundry-models/concepts/deployment-types | 2026-08-12 갱신, 2026-10-28 확인 |
| Gemini Enterprise Agent Platform(옛 Vertex AI)은 Google Cloud Platform 서비스 | cloud.google.com/terms/services | 2026-10-21 개정, 2026-10-28 확인 |
| Gemini API 유료에는 「Data Processing Addendum for Products Where Google is a Data Processor」 적용. 처리 항목은 "프롬프트와 응답에 든 개인정보"이고 민감정보 문구 없음 | ai.google.dev/gemini-api/terms, business.safety.google/processorterms, business.safety.google/services | 2026-03-23 효력, 2026-10-28 확인 |
| Gemini API 유료는 학습 미사용, 무료는 학습·사람 검토 | ai.google.dev/gemini-api/terms | 2026-03-23 효력, 2026-10-28 확인 |
| OpenAI DPA 처리 설명 5번: 민감정보 전송을 전제로 하지 않음 | cdn.openai.com/pdf/openai-data-processing-addendum.pdf | v.010126, 2026-10-28 확인 |
| OpenAI API 오남용 감시 기록 기본 30일 보관, 학습 미사용 | platform.openai.com/docs/guides/your-data | 2026-10-28 확인 |
| AWS DPA는 고객 데이터를 "업로드한 개인정보"로 정의하고 민감정보를 넣는다는 문구도 빼는 문구도 없음 | d1.awsstatic.com/legal/aws-dpa/aws-dpa.pdf | 2026-10-28 확인 |
| Bedrock 모델 제공 업체는 Bedrock 로그와 고객 입력·출력에 접근하지 않음 | docs.aws.amazon.com/bedrock … data-protection | 2026-10-28 확인 |
| Bedrock 입력·출력은 AWS와 모델 제공 업체가 학습에 쓰지 않음 | aws.amazon.com/bedrock/faqs | 현행 |
| Bedrock에서 Claude Opus 5.6과 Fable 5·5.1·5.2의 보관 기간과 AWS 직원 검토 조건, OpenAI 모델의 보관 예외 | [AWS, Data retention](https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html), [Amazon Bedrock abuse detection](https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html) | 2026-12-23 확인 |
| Agent Platform(옛 Vertex AI) 암묵적 캐시 메모리·디스크 최대 24시간(끌 수 있음), 남용 감시 프롬프트 기록과 예외 신청, 고급 모델 추가 기록 | docs.cloud.google.com/gemini-enterprise-agent-platform/resources/zero-data-retention | 2026-10-26 갱신, 2026-10-28 확인 |
| OpenAI 비영리 할인은 Business·Enterprise만(API 없음) | help.openai.com 9359041 | 2026-09-29 갱신 |
| OpenAI 한국 데이터 레지던시는 저장만, 처리까지 고정은 미국·유럽·UAE만 | platform.openai.com/docs/guides/your-data | 2026-10-28 확인 |
| Bedrock 서울에서 Claude Opus 5·Sonnet 5는 리전 내 추론(구조화 출력 지원), 그 밖의 현행 Claude는 서울 리전 내 추론 없음 | aws.amazon.com/blogs/machine-learning … in-region-inference-in-seoul-and-singapore, docs.aws.amazon.com/bedrock … model-card-anthropic-* | 2026-09-29 발표, 2026-11-20 확인 |
| Azure Korea Central GPT는 Standard(리전 고정) 배포 없음, Regional Provisioned Managed만 한국 안 처리. 종량제는 Global과 APAC Data Zone | learn.microsoft.com … models-sold-directly-by-azure-region-availability, deployment-types | 2026-11-20 확인 |
| Gemini Enterprise Agent Platform 서울에서 ML 처리를 보장하는 모델은 Gemini 2.5 Flash 128k뿐이고 이 모델은 2026-10-20 종료. 파트너 모델(Claude 등)은 서울 처리 보장 없음 | docs.cloud.google.com/gemini-enterprise-agent-platform/resources/data-residency, …/models/model-versions | 2026-11-20 확인 |
| 개인정보 보호법 제23조, 제28조의8 제1항 1호·3호, 제2항 | casenote.kr 조문 | 현행 |
| Workspace 비영리판(Nonprofits)은 Gemini 앱을 핵심 서비스로 받아 Workspace 약관 적용, 사람 검토·학습 없음. Docs·Sheets 옆 창 Gemini는 Business Standard 이상 | knowledge.workspace.google.com … turn-the-gemini-app-on-or-off, support.google.com/nonprofits 15503706 | 2026-10-27 확인 |
| Workspace Gemini, Gemini 앱, Gemini Notebook(옛 NotebookLM)에 Cloud DPA 적용, 사람 검토·학습 없음. 피드백 최대 18개월. Gemini 앱 대화 기본 18개월·최대 36개월, Docs·Sheets 안의 Gemini는 관리자가 90일~무기한으로 정함, Gemini Notebook은 세션이 끝나면 프롬프트 미보관 | Generative AI in Google Workspace Privacy Hub | 2026-11-20 확인 |
| Workspace 데이터 리전은 미국·유럽만이고 한국은 없음 | knowledge.workspace.google.com … data-regions | 2026-11-20 확인 |
| 비영리 무료판에서 일부 사용자만 골라 Business Standard로 올릴 수 있음(최대 300명 선택, 75% 할인, 월별 탄력 요금제 1인 월 4.20달러). 도움말 문서 "if-you-have-multiple-google-workspace-editions"에는 아직 무료판과 유료판을 섞을 수 없다는 문구가 남아 있음 | 관리 콘솔 결제 → 구독 → 업그레이드 화면(기관 관리자 계정으로 직접 확인) | 2026-11-20 확인 |
| Microsoft 365 Copilot 비영리 가격 1인 월 25.50달러(연 결제), Microsoft 365 라이선스 별도 | microsoft.com/nonprofits | 2026-11-20 확인 |
| 업스테이지 약관: 유료 입력 학습 미사용, 국내 처리 주소 `kr.api.upstage.ai`는 Closed Beta | upstage.ai 이용약관, console.upstage.ai 문서 | 2026-11-20 확인 |
| Gemini API는 결제 계정을 연결한 Cloud 프로젝트로 부를 때만 유료 서비스. 무료는 "Do not submit sensitive, confidential, or personal information" | ai.google.dev/gemini-api/terms, ai.google.dev/gemini-api/docs/billing | 2026-03-23 효력 |
| Gemini API 오남용 감시 데이터 55일 보관, 의심 활동이 이어지는 프로젝트는 승인된 Google 직원이 검토 가능 | ai.google.dev/gemini-api/docs/usage-policies | 2026-10-28 확인 |
| Microsoft DPA 부록 B: 특별범주(건강 데이터 등)를 고객이 넣을 수 있는 개인정보로 명시. 미리보기에는 일부 조항(국외 처리, 삭제 등) 미적용 | microsoft.com/licensing/docs … Data-Protection-Addendum-DPA | 2026-11-01판, 2026-11-20 확인 |
| Product Terms: Bing 검색 연결(Foundry)과 Web IQ에는 DPA 미적용 | microsoft.com/licensing/terms/product/PrivacyandSecurityTerms | 2026-10-27 확인 |
| Azure OpenAI 입력은 OpenAI가 보지 않고 학습 미사용. 오남용 감시로 골라진 대화는 자동 검토 뒤 필요하면 사람이 검토, 수정 신청은 Microsoft 담당자가 관리하는 고객만 | learn.microsoft.com … responsible-ai/openai/data-privacy, limited-access, abuse-monitoring | 2026-05-19 갱신, 2026-10-28 확인 |
| Microsoft 비영리 Azure 크레딧 연 2,000달러 | microsoft.com/en-us/nonprofits/azure | 2026-10-28 확인 |
| 세 업체 모두 법·법원·행정 명령이 있으면 고객 데이터를 공개할 수 있다고 정함 | anthropic.com/legal/commercial-terms, openai.com/policies/services-agreement, ai.google.dev/gemini-api/terms | 2026-10-27 확인 |
| 개인정보위 안내서: 상용 LLM은 학습·재이용을 배제한 기업용 라이선스와 DPA, 국외이전 근거를 확인 | 「생성형 AI 개발·활용을 위한 개인정보 처리 안내서」 23~24쪽 | 2025.8, 2026-11-20 확인 |
| 개인정보위 사전적정성 검토 제2024-017-237호: 의료기관 진료 대화를 OpenAI 기업용 API로 처리. 일반 조건은 업체 목적에 쓰여 처리위탁 요건을 갖추지 못하므로 기업용을 쓰게 함 | 개인정보보호위원회 공개본 | 2024.10 의결, 2026-11-20 확인 |
| Microsoft 365 Copilot·Copilot Chat(업무용)은 DPA·Product Terms 적용, Bing 웹 쿼리는 DPA 밖, 한국 가입 테넌트는 저장만 한국 | learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection, Product Terms | 2026-11-20 확인 |
| Claude를 Microsoft Foundry·Google Cloud(Anthropic 관리형)·Claude Platform on AWS로 쓰면 Anthropic 약관 적용. Foundry는 한국 Enterprise 계정 구독 불가 | learn.microsoft.com … foundry, docs.cloud.google.com … partner-models/claude, docs.aws.amazon.com … | 2026-11-20 확인 |
| 기관에 적용되는 Services Agreement 5.3조가 OpenAI DPA를 계약에 포함함. 별도 서명본은 DPA 한국어 페이지 하단의 전자서명 양식으로 요청 | openai.com/policies/data-processing-addendum, openai.com/policies/services-agreement | 2026-11-20 확인 |
| CLOVA Studio 약관 제10조: 고객 데이터에 개인정보를 포함하지 않아야 함 | ncloud.com 이용약관(CLOVA Studio) | 2026-11-20 확인 |

**참고 자료:** 「개인정보 보호법」 제3조, 제22조, 제23조, 제26조, 제28조의2, 제28조의8. 개인정보보호위원회 「가명정보 처리 가이드라인」(2024.2 개정, 텍스트 등 비정형데이터 기준 신설), 「생성형 AI 개발·활용을 위한 개인정보 처리 안내서」(2025.8), 「생성형 AI 서비스 이용자를 위한 개인정보 보호 가이드」(2026.5). 「인공지능 발전과 신뢰 기반 조성 등에 관한 기본법」의 고영향 인공지능과 생성형 AI 고지. 보건복지부 「보건의료 데이터 활용 가이드라인」.
