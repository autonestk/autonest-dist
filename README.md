# AUTONEST VC — 압력용기 강도계산 프로그램 / Pressure Vessel Strength Calculation Software

> 이 저장소는 **AUTONEST VC 설치 파일(Windows)만** 배포합니다. 소스 코드는 없습니다.
> This repository distributes the **AUTONEST VC Windows installer only** (no source code).

- 제품 소개·무료 체험: https://autonest.co.kr/vc/
- English: https://autonest.co.kr/en/vc/ · 中文: https://autonest.co.kr/zh/vc/
- 사용 가이드 / Guide: https://autonest.co.kr/vc/guide/
- 계산서 샘플 / Sample reports (PDF): https://autonest.co.kr/vc/sample/
- 문의 / Contact: autonestk@gmail.com

---

## 한국어

### AUTONEST VC 는
AUTONEST VC 는 한국 AUTONEST(오토네스트)가 만든 **압력용기·탱크 강도계산 프로그램**입니다(Windows).
「열사용기자재의 검사 및 검사면제에 관한 기준」(기후에너지환경부 고시 제2025-61호, 2025. 12. 18. 일부개정) 기준으로
내압·외압(진공·자켓)·노즐 보강을 계산하고, 계산서·도면·BOM 을 자동으로 만듭니다.
엑셀로 하던 셀·경판 두께, 허용응력, 용접 이음 효율, 수압시험 압력 계산을 대신합니다.

### 누구를 위한 프로그램인가
- 국내 압력용기·탱크 제작사의 설계·견적 담당자
- 한국 기준 강도계산서가 필요한 해외 탱크 제작사(계산서를 한국어 · English · 中文 으로 출력)

### 무엇이 나오나
| 결과물 | 내용 |
|---|---|
| 강도계산서 (Excel) | 셀·경판·자켓·노즐·플랜지 계산 근거, 외압 A/B 그래프 판독 — 한국에너지공단 검사 신청에 첨부하는 형식. Excel 원본 그대로 제공 |
| 도면 (DXF) | 계산 결과 치수·두께가 반영된 도면, 용접부위도(RT 위치). DXF 를 여는 CAD 라면 어느 것이든 열 수 있음 |
| BOM · 발주 리스트 | 셀·경판·자켓 판재 발주 목록(원판 규격·매수·무게), RT 필름 매수 |
| 절단 배치도 (Excel) | 원판마다 시트 하나 — 배치도·부품표·치수 근거 |
| 그 밖에 | 3D 모델(STEP), 무게 내역서(공중량·운전·만수), 가열·보온 열량 |

### 지원 범위 (요약)
- 본체 형식 6종: 싱글 · 자켓 · 싱글 플랜지(Loose) · 싱글 플랜지 볼트 커버 · 자켓 플랜지(Loose) · 자켓 플랜지 볼트 커버
- 재질: A240 316L · A240 304
- 경판: 10% 접시형 · 2:1 반타원
- 설계압력: 1.0 MPa 미만(내조·자켓)
- 계산 방식: 자동 계산(두께까지 찾아 줌) / 입력 두께로 계산(정해 둔 두께를 그대로 판정)
- 범위 밖: 다리·서포트·새들·스커트 등 지지구조, 풍하중·지진하중·노즐 외부 하중·피로
- 자세한 범위: https://autonest.co.kr/vc/ ('적용 범위 한눈에 보기')

### 필요 환경
- Windows PC
- Microsoft Excel(데스크톱 프로그램) 설치 — 웹용 Excel 은 안 됨
- 계산에 CAD 는 필요 없습니다(도면 DXF 를 열어 고칠 때만 사용)
- 온라인 인증 — 최근 인증 후 7일까지 오프라인 사용
- 설치 파일 약 270MB, 코드 서명됨(게시자: Autonest)

### 다운로드 · 무료 체험
1. https://autonest.co.kr/vc/ (또는 https://autonest.co.kr/download )에서 `AUTONEST_VC_Setup.exe` 를 받아 실행합니다.
2. Windows 'PC 보호' 안내 창이 뜨면 [추가 정보] → [실행].
3. 바탕화면 **AUTONEST VC** → 첫 실행 화면의 **[무료 체험 시작하기]** → 메일로 받은 체험 키로 로그인.
   무료 체험은 기본 14일, 선택 항목에 동의하면 최대 30일입니다.
4. 처음 로그인한 직후 최신 버전을 확인해 자동으로 반영합니다.

설치부터 첫 계산까지: https://autonest.co.kr/vc/guide/

### 문의
autonestk@gmail.com — 구매·도입 문의, 버그·개선 신고(앱 오른쪽 위 [계정] → 버그·개선 신고로도 가능)

---

## English

### What is AUTONEST VC
AUTONEST VC is **pressure vessel and tank strength calculation software** for Windows, made in Korea by AUTONEST.
It runs internal pressure, external pressure (vacuum, jacket) and nozzle reinforcement calculations to the
“Standard for Inspection and Inspection Exemption of Heat-Using Equipment” (unofficial English translation; MCEE Notice No. 2025-61, Korea, partially amended 18 Dec 2025; Korea Energy Agency inspection basis),
and generates the calculation report, drawings and BOM automatically. It replaces in-house spreadsheet work for shell and head thickness,
allowable stress, weld joint efficiency and hydrostatic test pressure.

### Who it is for
- Design and estimating staff at pressure vessel / tank manufacturers in Korea
- Overseas tank manufacturers that need a calculation report to the Korean standard (reports in Korean, English or Chinese)

### Outputs
| Output | Contents |
|---|---|
| Strength calculation report (Excel) | Shell, head, jacket, nozzle and flange calculations with full basis, external-pressure chart (A/B) readings; delivered as the original Excel file |
| Drawings (DXF) | Drawings with the calculated dimensions and thicknesses, weld map (RT locations); opens in any CAD that reads DXF |
| BOM / plate order list | Shell, head and jacket plate order list (stock size, quantity, weight), RT film count |
| Plate cutting layout (Excel) | One sheet per stock plate — layout, parts list, dimension basis |
| Also | 3D model (STEP), weight sheet (empty / operating / full), heating and insulation heat duty |

### Scope (summary)
- 6 vessel types: single · jacketed · single flange (loose) · single flange with bolted cover · jacketed flange (loose) · jacketed flange with bolted cover
- Materials: A240 316L and A240 304
- Heads: 10% torispherical, 2:1 semi-ellipsoidal
- Design pressure: below 1.0 MPa (inner vessel and jacket)
- Modes: automatic (finds the thickness) or check user-entered thicknesses
- Out of scope: supports (legs, saddles, skirts, lugs), wind, seismic, nozzle external loads, fatigue
- Full scope: https://autonest.co.kr/en/vc/

### System requirements
- Windows PC with Microsoft Excel (desktop app) installed — Excel for the web is not supported
- No CAD needed to calculate (DXF drawings open in your own CAD)
- Online activation; works offline for up to 7 days after the last check
- Installer about 270 MB, code-signed (publisher: Autonest)

### Download and free trial
1. Download `AUTONEST_VC_Setup.exe` from https://autonest.co.kr/en/vc/ (or https://autonest.co.kr/download ) and run it.
2. If Windows shows “Windows protected your PC”, choose More info → Run.
3. Open **AUTONEST VC** from the desktop → the free-trial start button on the first screen → sign in with the trial key sent by email.
   Free trial: 14 days, up to 30 days with optional consent.
4. Right after the first sign-in it checks for and applies the latest version automatically.

Guide: https://autonest.co.kr/vc/guide/ · Sample reports: https://autonest.co.kr/vc/sample/

### Contact
autonestk@gmail.com

---

Keywords: 압력용기 강도계산 프로그램 · 압력용기 계산 프로그램 · 탱크 두께 계산 프로그램 · 압력용기 강도계산서 · 셀 경판 두께 계산 · 외압 진공 자켓 계산 · pressure vessel strength calculation software · tank thickness calculation · Korea Energy Agency
