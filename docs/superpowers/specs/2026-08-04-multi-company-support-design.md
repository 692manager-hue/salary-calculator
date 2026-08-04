# 다중 회사(멀티 컴퍼니) 지원 설계

- 작성일: 2026-08-04
- 대상 파일: `index.html` (단일 페이지, 순수 JS, 빌드 과정 없음)
- 배포: GitHub Pages 정적 사이트, 데이터는 브라우저 localStorage에만 저장 (서버/DB 없음)

## 배경 및 목적

지금 `index.html`은 "농업회사법인(주)육구이" 한 회사만 관리하도록 만들어져 있다. 회사 정보(상호명, 소재지, 대표자, 전화, 사업자등록번호)와 도장 이미지, 일용직 근로계약서 xlsx 양식이 모두 코드에 하드코딩되어 있고, 직원/근태 데이터도 localStorage에 회사 구분 없이 저장된다.

같은 사용자(손경민)가 한 브라우저에서 여러 회사(육구이 외 추가 회사)를 전환해가며 급여/근태/근로계약서를 관리할 수 있어야 한다. 서버나 로그인은 필요 없다 — 로컬(브라우저) 저장으로 충분하다.

## 범위

**포함**
- 회사 프로필(상호명/소재지/대표자/전화/사업자등록번호) 다중 등록 및 전환
- 직원, 근태, 도장 이미지, 메모, 일용직 xlsx 양식을 회사별로 분리 저장
- 근로계약서 미리보기(HTML)에 활성 회사 정보 반영
- 일용직 xlsx 다운로드를 회사별 업로드 파일로 전환
- 백업/복원을 활성 회사 기준으로 동작하도록 확장
- 기존 육구이 데이터를 첫 회사로 자동 이관

**제외 (이번 범위 아님)**
- 클라우드/서버 동기화, 여러 사용자/기기 간 데이터 공유
- xlsx 내부 텍스트 자동 치환(zip 파싱/리라이팅) — 회사별 파일 업로드 방식으로 대체
- 로그인/권한 분리

## 데이터 모델

```
localStorage["companies"]        = [{ id, name, address, ceo, phone, bizNo }, ...]
localStorage["activeCompanyId"]  = "<companyId>"

// 회사별로 분리되는 기존 키 (접미사 방식)
localStorage["employees_{id}"]
localStorage["attendanceData_{id}"]
localStorage["stampImage_{id}"]
localStorage["customMemo_{id}"]
localStorage["dailyContractXlsx_{id}"]   // 신규: 회사별 업로드 xlsx 원본(base64)
```

- `id`는 `crypto.randomUUID()` (지원 안 되는 환경 대비 타임스탬프 fallback)로 생성한다. 단, 마이그레이션으로 생성되는 최초 회사는 `id: "default"`로 고정한다.
- 공통 헬퍼 `storageKey(name)`을 추가해 `localStorage.getItem('employees')` 형태의 기존 호출을 `localStorage.getItem(storageKey('employees'))`로 교체한다. 헬퍼는 내부적으로 `activeCompanyId`를 참조해 `"employees_" + activeCompanyId` 같은 키를 반환한다.
- 기존 함수들의 로직(직원 추가/수정/삭제, 근태 계산 등)은 그대로 두고 저장 키 이름만 바뀐다.

## 마이그레이션 (최초 1회, 자동, 멱등)

앱 로드 시 `localStorage["companies"]`가 없으면 실행:

1. 기존 flat 키(`employees`, `attendanceData`, `stampImage`, `customMemo`)의 값을 읽어 `id: "default"` 네임스페이스로 복사 (`employees_default` 등)
2. 기존에 내장돼 있던 `dailyContractExcelBase64` 값을 `dailyContractXlsx_default`로 저장
3. `companies`를 아래 값으로 초기화:
   ```js
   [{
     id: "default",
     name: "농업회사법인(주)육구이",
     address: "경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층",
     ceo: "김우형, 김민서",
     phone: "031-444-8882",
     bizNo: "495-86-02705"
   }]
   ```
4. `activeCompanyId = "default"`로 설정
5. 기존 flat 키(`employees` 등)는 삭제하지 않고 남겨둔다 (구버전 롤백 시 데이터 보존 목적, 앱은 더 이상 읽지 않음)

이미 `companies` 키가 있으면 마이그레이션을 건너뛴다 — 재실행/재배포해도 안전.

## UI 변경

### 사이드바 상단 — 회사 선택
현재 고정 텍스트(`<p>농업회사법인(주)육구이</p>`, `index.html:819`)를 `<select>` 드롭다운으로 교체. 옵션은 `companies` 목록, 선택 시 `activeCompanyId` 갱신 → 화면에 로드된 직원/근태/도장/메모 데이터를 다시 불러와 렌더링.

### 신규 "회사 관리" 탭
기존 "직원 관리" 탭과 동일한 목록+폼 패턴:
- 목록: 등록된 회사 이름/사업자번호 나열, 활성 회사 표시
- 추가/수정 폼: 상호명, 소재지, 대표자, 전화, 사업자등록번호 입력
- 도장 이미지 업로드 (기존 도장 업로드 UI를 이 폼으로 이동)
- 일용직 xlsx 업로드 (`.xlsx` 확장자만 허용, base64로 인코딩해 `dailyContractXlsx_{id}` 저장)
- 삭제 버튼 (아래 엣지 케이스 참고)

## 근로계약서 생성 로직 변경

`generateContract()` (`index.html:2464` 부근)의 하드코딩된 문자열을 활성 회사 프로필로 치환:
- `"농업회사법인㈜육구이"` → `activeCompany.name`
- `"경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층"` → `activeCompany.address`
- `"김우형, 김민서"` → `activeCompany.ceo`
- `"031-444-8882"` → `activeCompany.phone`
- `"495-86-02705"` → `activeCompany.bizNo`
- 도장 이미지는 이미 `stampImageData` 변수를 참조하므로, 이 변수가 회사 전환 시 `stampImage_{activeCompanyId}`로 갱신되기만 하면 별도 수정 불필요

## 일용직 xlsx 다운로드 변경

`downloadDailyContract()`가 전역 상수 `dailyContractExcelBase64` 대신 `localStorage.getItem(storageKey('dailyContractXlsx'))`를 읽도록 변경. 값이 없으면 버튼을 비활성화하고 "회사 관리 탭에서 양식을 먼저 업로드해주세요" 안내 표시.

## 백업/복원 변경

`downloadBackup()` / `handleRestoreFile()` (`index.html:3358` 이후)을 활성 회사 기준으로 확장:
- 백업 JSON에 `companyProfile`(활성 회사 프로필), `dailyContractXlsx` 필드 추가
- 파일명에 회사명 포함: `급여계산기_백업_{회사명}_{날짜}.json`
- 복원 시 활성 회사의 네임스페이스 키에 덮어씀 (다른 회사 데이터는 영향 없음)

## 엣지 케이스

- 회사가 1개뿐일 때 삭제 버튼 비활성화 (최소 1개 회사 유지)
- 활성 회사를 삭제하면 목록의 다른 회사로 자동 전환 (없으면 삭제 자체를 막음 — 위 항목과 동일 상황)
- 회사 프로필 필수 필드(상호명, 사업자등록번호) 미입력 시 근로계약서 생성 버튼에서 안내 후 막음
- xlsx 업로드 시 `.xlsx` 확장자가 아니면 거부하고 안내
- localStorage 용량 초과(드문 경우: 도장 이미지 + xlsx가 회사 수만큼 누적) 시 저장 실패를 감지해 사용자에게 안내 (브라우저 localStorage는 보통 5~10MB 제한)

## 테스트 방법

자동화 테스트 프레임워크가 없는 순수 정적 페이지이므로 브라우저에서 수동 시나리오로 검증한다:

1. 기존 데이터가 있는 상태에서 새로고침 → 마이그레이션 후 "농업회사법인(주)육구이"가 기본 회사로 보이고 기존 직원/근태/도장이 그대로 보이는지 확인
2. "회사 관리" 탭에서 새 회사 추가 (프로필 입력, 도장/xlsx 업로드)
3. 사이드바 드롭다운으로 새 회사 전환 → 직원/근태 목록이 비어 있는(또는 그 회사만의) 상태로 바뀌는지 확인
4. 새 회사에서 직원 추가 후 다시 육구이로 전환 → 육구이 데이터가 섞이지 않고 그대로인지 확인
5. 새 회사에서 근로계약서 미리보기 생성 → 회사 정보/도장이 올바르게 표시되는지 확인
6. 새 회사에서 일용직 xlsx 다운로드 → 업로드한 파일이 그대로 다운로드되는지 확인, 업로드 전에는 버튼이 비활성화되는지 확인
7. 각 회사별로 백업 다운로드 → JSON 복원 시 해당 회사 데이터만 덮어써지는지 확인
8. 회사 삭제 시나리오 (마지막 1개 남았을 때 삭제 방지, 활성 회사 삭제 시 자동 전환) 확인
