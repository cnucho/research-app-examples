# 가상데이터·테스트데이터 자료실

**AI에게 작업을 맡길 때:** [AI 작업 안내와 요청 예문](AI_START_HERE.md)

예제 데이터, 가상 데이터, 테스트 데이터(synthetic data, sample data)를 용도별로 찾고 내려받는 한국어 목록이다. 모든 자료는 교육·개발용 합성자료다.

**처음 시작:** [이동 설문 CSV](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/mobility_survey.csv)와 [코드북](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/codebook.json)을 내려받는다.  
**정책 분석 연습:** [정책자료 ZIP](https://github.com/cnucho/research-app-examples/releases/download/policy-benchmark-v1/policy-benchmark-v1-inputs.zip)을 내려받고 아래 여섯 사례 중 하나를 고른다.

페이지에서 **Ctrl+F**로 `설문`, `교통`, `소득`, `교육`, `단열`, `폭염` 등을 검색할 수 있다.

## 1. 단일 파일로 시작하기

| 자료 | 규모 | 용도 | 다운로드 | 설명서 |
| --- | --- | --- | --- | --- |
| 이동 태도·이동수단 가상 설문 | 1,800행 × 21변수 | 파일 읽기, 범주 라벨 확인, 빈도표·교차표 연습 | [CSV](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/mobility_survey.csv) · [SPSS SAV](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/mobility_survey.sav) | [코드북 JSON](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/codebook.json) · [한국어 설문지](lca-mca-platform/tutorial-v1/questionnaire-ko.md) |
| 같은 설문의 문서 포함 묶음 | 같은 1,800행 자료 | 자료와 설명을 함께 보관 | [ZIP](https://github.com/cnucho/research-app-examples/releases/download/lca-mca-tutorial-v1/lca-mca-tutorial-v1.zip) | [배포 페이지](https://github.com/cnucho/research-app-examples/releases/tag/lca-mca-tutorial-v1) · [LCA–MCA 앱 따라하기](lca-mca-platform/tutorial-v1/manual-ko.md) |

CSV와 SAV는 같은 자료의 대체 형식이므로 하나를 고른다. 기본 표 작성 연습에서는 가중치를 적용하지 않는다. 소득 구간의 `99` 등 특수 코드는 코드북으로 확인한다. LCA·MCA 실행은 해당 방법을 지원하는 앱에서 진행한다.

### Guided Analysis 첫 요청 예문

CSV 또는 SAV와 코드북을 대화에 첨부한 뒤 사용한다.

> 이 가상자료와 코드북을 읽어 자료의 행수·변수·결측 정의를 확인해라. 성별·연령대·출퇴근 수단의 빈도표와 연령대별 출퇴근 수단 교차표를 만들어라. 가중치는 적용하지 말고, 교차표에는 연령대별 행백분율과 유효 사례수를 표시해라. 코드북의 범주 이름을 사용하고 결과를 간단히 해석해라.

## 2. 정책효과 분석 연습자료

**[정책 분석 입력자료 ZIP 다운로드](https://github.com/cnucho/research-app-examples/releases/download/policy-benchmark-v1/policy-benchmark-v1-inputs.zip)**

6가지 정책문제에 각각 `v01`, `v02`가 있어 **12개 자료 세트, 관측자료 표 38개**다. 각 표는 CSV와 SAV를 제공한다. 코드북·설문지·파일 관계 설명도 들어 있다. 아래 규모는 변형 하나의 주자료 또는 연결 대상 규모이며, 여러 파일의 행수를 더한 값이 아니다.

| 사례 | 찾을 주제 | 규모·자료 구조 | 입력자료 ZIP 안의 폴더 |
| --- | --- | --- | --- |
| 01 | 무더위쉼터 운영과 온열질환 신고 | 48개 지역 × 8년 = 384 지역·연도; 시설대장·정책이력 별도 | `c01_heat_shelters/v01/` 또는 `v02/` |
| 02 | 청년 교통·구직지원과 근로소득 | 3,200행; 40개 지역, 4개 반기마다 독립 표본 | `c02_youth_transport/v01/` 또는 `v02/` |
| 03 | 디지털 재취업교육과 6개월 뒤 소득 | 성인 900명; 기초조사·사업명부·추적자료 | `c03_training/v01/` 또는 `v02/` |
| 04 | 주거 단열지원과 전력소비 | 신청가구 1,200가구; 신청·지원·사용량·사업규칙 | `c04_home_insulation/v01/` 또는 `v02/` |
| 05 | 디지털 민원교육·자기효능감·수행평가 | 신청자 800명; 사전조사·배정·매개변수·후속평가 | `c05_digital_service/v01/` 또는 `v02/` |
| 06 | 폭염 안전교육·옥외작업·열부담 | 작업자 900명; 기초조사·교육·30일 후속관측 | `c06_heat_safety/v01/` 또는 `v02/` |

한 사례·한 변형을 선택한 뒤 해당 폴더의 `README.md`, `codebook.csv`, `datapackage.json`을 먼저 읽는다. `data/` 안에서 필요한 CSV 또는 SAV를 고르고 파일 간 결합키·관측 단위·시점을 확인한다. 분석방법은 연구질문과 자료 구조를 검토해 정한다.

`v01`과 `v02`는 별도의 합성자료이며 난이도 순서가 아니다. 학생용 배포본을 이용할 때는 위 경로 앞에 `user/`가 붙는다.

| 필요한 안내 | 링크 |
| --- | --- |
| 정책문제·규모·파일 구조와 전체 38개 표의 경로 | [한국어 학생 안내](mcp-special-analysis-tools/policy-benchmark-v1/teaching/README_KO.md) |
| 여섯 가지 정책효과 분석 문제 | [실습문제집](mcp-special-analysis-tools/policy-benchmark-v1/teaching/PRACTICE_PROBLEMS_KO.md) |
| 데이터 구조·코드북 읽기 | [자료 설명](mcp-special-analysis-tools/policy-benchmark-v1/teaching/DATA_README_KO.md) |
| 보고서 작성 틀 | [제출 양식](mcp-special-analysis-tools/policy-benchmark-v1/teaching/SUBMISSION_TEMPLATE_KO.md) |
| 배포 파일과 버전 | [정책자료 배포 페이지](https://github.com/cnucho/research-app-examples/releases/tag/policy-benchmark-v1) |

## 3. 자료를 추가할 때

새 공개 자료는 기존 버전 폴더와 배포 파일을 원본으로 유지하고, 이 목록과 [자료 등록부](registry.json)에 함께 등록한다. 항목마다 다음 정보를 적는다.

- 한국어 자료명과 검색어, 연습할 연구질문 또는 용도
- 관측 단위, 행수·변수수, 파일 형식
- 데이터 다운로드, 코드북·설문지·사용 안내 링크
- 합성 여부, 버전, 확인일, 이용허락

자료는 [CC BY 4.0 이용허락](LICENSE-DATA.md)을 따른다. 출처와 사용한 버전을 함께 기록한다.

---

확인일: **2026-12-03**. 자료 규모와 구성은 [등록부](registry.json), 배포 목록, 기존 설명서를 대조했다. 이 자료실은 원본 다운로드와 사용 안내를 모은 목록이며, 개별 앱의 분석 실행 결과를 보증하는 표시는 아니다.
