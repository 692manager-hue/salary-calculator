# 다중 회사 지원 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 브라우저 localStorage만 쓰는 단일 파일 급여계산기(`index.html`)를 여러 회사를 등록·전환하며 쓸 수 있게 확장한다.

**Architecture:** 회사 프로필 배열(`companies`)과 활성 회사 ID(`activeCompanyId`)를 localStorage에 두고, 기존 flat 키(`employees` 등)를 `이름_{회사id}` 접미사 네임스페이스로 분리한다. 모든 저장소 접근은 `storageKey(name)` 헬퍼 하나를 거치게 만들어 기존 계산/렌더 로직은 손대지 않는다. 앱 로드 시 1회 실행되는 멱등 마이그레이션이 기존 육구이 데이터를 `default` 회사로 이관한다.

**Tech Stack:** 순수 HTML/CSS/바닐라 JS 단일 파일, localStorage, 빌드 과정 없음, 테스트 러너 없음(브라우저 수동 검증), GitHub Pages 정적 배포.

---

## 네이밍 계약 (Naming Contract)

**이 목록의 이름은 모든 Task에서 철자·대소문자까지 동일하게 사용한다. 새 이름을 임의로 만들지 말 것.**

### 회사 객체 형태

```js
{
  id:      "default",                                    // string. 'default' 또는 crypto.randomUUID()
  name:    "농업회사법인(주)육구이",                        // string. 상호명 (필수)
  address: "경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층", // string. 소재지
  ceo:     "김우형, 김민서",                                // string. 대표자
  phone:   "031-444-8882",                                // string. 전화
  bizNo:   "495-86-02705"                                 // string. 사업자등록번호 (필수)
}
```

### localStorage 키

| 키 | 값 | 비고 |
|---|---|---|
| `companies` | 위 회사 객체의 JSON 배열 | 신규 |
| `activeCompanyId` | 회사 `id` 문자열 | 신규 |
| `employees_{id}` | 기존 `employees` 와 동일 형식 | 기존 flat 키에서 이관 |
| `attendanceData_{id}` | 기존 `attendanceData` 와 동일 형식 | 기존 flat 키에서 이관 |
| `stampImage_{id}` | data URL 문자열 | 기존 flat 키에서 이관 |
| `customMemo_{id}` | 문자열 | 기존 flat 키에서 이관 |
| `dailyContractXlsx_{id}` | xlsx 원본의 base64 문자열 (data URL 접두어 없음) | 신규 |

기존 flat 키(`employees`, `attendanceData`, `stampImage`, `customMemo`)는 **삭제하지 않고 남겨둔다.** 앱은 마이그레이션 이후 더 이상 읽지 않는다.

### 신규 전역 상수

| 이름 | 설명 |
|---|---|
| `DEFAULT_COMPANY` | 마이그레이션이 만드는 육구이 회사 객체 (id: `'default'`) |

### 신규 함수 (전부 전역 `function` 선언)

| 함수 | 시그니처 | 역할 | 도입 Task |
|---|---|---|---|
| `escapeHtml` | `(str) → string` | innerHTML 삽입 전 HTML 이스케이프 | 1 |
| `newCompanyId` | `() → string` | `crypto.randomUUID()` (미지원 시 타임스탬프 fallback) | 1 |
| `getCompanies` | `() → Array` | `companies` 파싱 (실패 시 `[]`) | 1 |
| `saveCompanies` | `(list) → boolean` | `companies` 저장 | 1 |
| `getActiveCompanyId` | `() → string` | 유효성 검증된 활성 회사 id | 1 |
| `getActiveCompany` | `() → Object` | 활성 회사 객체 (없으면 `DEFAULT_COMPANY` 복사본) | 1 |
| `companyKey` | `(name, companyId) → string` | `name + '_' + companyId` | 1 |
| `storageKey` | `(name) → string` | `companyKey(name, getActiveCompanyId())` | 1 |
| `safeSetItem` | `(key, value) → boolean` | 용량초과 감지하는 `localStorage.setItem` 래퍼 | 1 |
| `migrateToMultiCompany` | `() → void` | 최초 1회 멱등 마이그레이션 | 1 |
| `addCompany` | `(profile) → Object\|null` | 회사 추가, 생성된 객체 반환 | 3 |
| `updateCompany` | `(id, profile) → boolean` | 회사 프로필 수정 | 3 |
| `deleteCompany` | `(id) → boolean` | 회사 + 해당 네임스페이스 키 삭제 | 3 (엣지케이스는 9) |
| `switchCompany` | `(id) → void` | 활성 회사 변경 후 재로딩 | 3 |
| `reloadActiveCompanyData` | `() → void` | 메모리 변수 재로딩 + 전 화면 재렌더 | 3 (Task 4·5·7에서 호출 추가) |
| `getEditingCompanyId` | `() → string` | 회사 폼이 편집 중인 회사 id (`''` = 신규) | 4 |
| `renderCompanyTable` | `() → void` | 회사 목록 테이블 렌더 | 4 |
| `openCompanyForm` | `(id) → void` | 폼에 기존 회사 로드 | 4 |
| `resetCompanyForm` | `() → void` | 폼 초기화 (신규 입력 모드) | 4 |
| `saveCompanyForm` | `() → void` | 폼 → 추가 또는 수정 | 4 |
| `updateCompanyAssetsGuide` | `() → void` | 도장/양식 업로드 안내문 토글 | 4 |
| `updateCompanyStampPreview` | `() → void` | `#companyStampPreview` 갱신 | 4 |
| `handleCompanyStampUpload` | `(event) → void` | 도장 이미지 업로드 | 4 |
| `removeCompanyStamp` | `() → void` | 도장 이미지 삭제 | 4 |
| `updateCompanyXlsxStatus` | `() → void` | `#companyXlsxStatus` 갱신 | 4 |
| `handleCompanyXlsxUpload` | `(event) → void` | xlsx 업로드 (`.xlsx` 확장자 검증 포함) | 4 |
| `removeCompanyXlsx` | `() → void` | xlsx 삭제 | 4 |
| `renderCompanySelector` | `() → void` | 사이드바 드롭다운 렌더 | 5 |
| `updateDailyContractAvailability` | `() → void` | 다운로드 버튼 활성/비활성 + 안내 토글 | 7 |

### 삭제되는 기존 함수 (Task 4)

`handleStampUpload`, `removeStamp`, `updateStampPreview` — 회사 폼 전용 3함수(`handleCompanyStampUpload`, `removeCompanyStamp`, `updateCompanyStampPreview`)로 대체된다.

### 신규 DOM id

`companySelector`, `tab-company`, `companyTableBody`, `companyFormTitle`, `companyEditingId`, `companyName`, `companyBizNo`, `companyCeo`, `companyPhone`, `companyAddress`, `companyAssetsGuide`, `companyStampPreview`, `companyStampInput`, `companyXlsxStatus`, `companyXlsxInput`, `dailyContractBtn`, `dailyContractGuide`

### 신규 탭 이름

`showTab('company')` — 사이드바 라벨 "회사 관리".

---

## 앵커(수정 위치) 지정 방식

**Task 1만 원본 파일 기준 실제 줄 번호를 쓴다.** Task 2부터는 앞선 Task가 줄 수를 바꾸므로 **줄 번호를 믿지 말고, 각 스텝에 적힌 "기존 코드" 스니펫을 그대로 검색해서 그 자리를 수정한다.** 스니펫은 파일 전체에서 유일하도록 앞뒤 문맥을 충분히 포함시켜 두었다. 참고용으로 적힌 줄 번호에는 `(원본 기준)`이라고 명시한다.

`Edit` 툴 사용 시 `old_string`은 스니펫을 그대로 복사해 쓰고, 유일하지 않다는 오류가 나면 앞뒤 줄을 더 붙여서 다시 시도한다.

---

## 파일 구조

- **수정:** `C:\Users\sdc32\Desktop\.claude\692manager-hue\salary-calculator\index.html` — 이 기능의 모든 변경이 이 파일 하나에 들어간다. 이 저장소는 의도적으로 단일 파일 구조(빌드 없음, GitHub Pages 직접 서빙)이므로 파일 분리는 하지 않는다.
- **신규 파일 없음.**

## 검증(테스트) 방식

이 저장소에는 테스트 러너가 없고 추가하지도 않는다. 각 Task의 "테스트 먼저" 단계는 **정확한 수동 검증 절차**로 대체한다:

1. 저장소 루트에서 정적 서버를 띄운다 (파일을 직접 열어도 되지만 localStorage 오리진이 `file://`로 잡히므로 서버 방식을 권장한다):
   ```bash
   cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
   python -m http.server 8765
   ```
2. 브라우저에서 `http://localhost:8765/index.html` 을 연다.
3. F12 → Console 탭에서 각 Task에 적힌 스니펫을 붙여넣어 결과를 확인한다.

**중요:** 구현 전 검증 스텝을 먼저 실행해 "실패/부재"를 눈으로 확인한 뒤 구현한다. 확인하지 않고 넘어가면 마이그레이션 버그를 못 잡는다.

---

## Task 1: `storageKey()` 헬퍼 + 멱등 마이그레이션

**Files:**
- Modify: `index.html:1811-1814` (원본 기준 — `downloadDailyContract()` 종료 직후, `let currentCalculation = null;` 앞)

**배경:** `let employees = JSON.parse(localStorage.getItem('employees')) || [];`(원본 1814줄), `let stampImageData = ...`(2629줄), `let attendanceData = ...`(2664줄)는 스크립트 최상위에서 파싱 시점에 실행된다. 따라서 마이그레이션은 **1814줄보다 앞**에서, 그리고 `dailyContractExcelBase64` 상수 선언(1792줄)보다 **뒤**에서 실행되어야 한다. 1813줄 자리가 두 조건을 모두 만족한다.

- [ ] **Step 1: 마이그레이션 전 상태를 확인한다 (현재는 부재 — 실패 확인)**

브라우저에서 `http://localhost:8765/index.html` 을 연 뒤 devtools 콘솔에 붙여넣는다:

```js
console.log('companies:', localStorage.getItem('companies'));
console.log('activeCompanyId:', localStorage.getItem('activeCompanyId'));
console.log('employees_default:', localStorage.getItem('employees_default'));
console.log('dailyContractXlsx_default:', localStorage.getItem('dailyContractXlsx_default'));
console.log('typeof storageKey:', typeof storageKey);
```

현재 예상 결과 (전부 미구현 상태):
```
companies: null
activeCompanyId: null
employees_default: null
dailyContractXlsx_default: null
typeof storageKey: undefined
```

`typeof storageKey: undefined` 가 이 Task가 아직 구현되지 않았다는 증거다.

- [ ] **Step 2: 다중 회사 헬퍼 + 마이그레이션 블록을 삽입한다**

기존 코드 (원본 1810-1814줄):

```js
            URL.revokeObjectURL(url);
        }

        let currentCalculation = null;
        let employees = JSON.parse(localStorage.getItem('employees')) || [];
```

새 코드 (`let currentCalculation = null;` 앞에 블록 전체를 삽입. `employees` 줄은 아직 그대로 둔다 — Task 2에서 바꾼다):

```js
            URL.revokeObjectURL(url);
        }

        /* ========== 다중 회사 지원: 저장소 네임스페이스 & 마이그레이션 ========== */

        // 마이그레이션으로 생성되는 최초 회사. id는 'default'로 고정한다.
        const DEFAULT_COMPANY = {
            id: 'default',
            name: '농업회사법인(주)육구이',
            address: '경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층',
            ceo: '김우형, 김민서',
            phone: '031-444-8882',
            bizNo: '495-86-02705'
        };

        // innerHTML에 사용자 입력을 넣기 전 이스케이프
        function escapeHtml(str) {
            return String(str === null || str === undefined ? '' : str)
                .replace(/&/g, '&amp;')
                .replace(/</g, '&lt;')
                .replace(/>/g, '&gt;')
                .replace(/"/g, '&quot;')
                .replace(/'/g, '&#39;');
        }

        function newCompanyId() {
            if (window.crypto && typeof window.crypto.randomUUID === 'function') {
                return window.crypto.randomUUID();
            }
            return 'c' + Date.now() + '-' + Math.floor(Math.random() * 100000);
        }

        // localStorage 용량 초과(도장 이미지 + xlsx가 회사 수만큼 누적)를 감지해 안내한다.
        function safeSetItem(key, value) {
            try {
                localStorage.setItem(key, value);
                return true;
            } catch (e) {
                console.error('[저장 실패]', key, e);
                alert('브라우저 저장 공간이 부족해 저장하지 못했습니다.\n사용하지 않는 회사를 삭제하거나 도장 이미지 용량을 줄여주세요.');
                return false;
            }
        }

        function getCompanies() {
            try {
                const raw = localStorage.getItem('companies');
                const list = raw ? JSON.parse(raw) : [];
                return Array.isArray(list) ? list : [];
            } catch (e) {
                console.error('[회사] companies 파싱 실패', e);
                return [];
            }
        }

        function saveCompanies(list) {
            return safeSetItem('companies', JSON.stringify(list));
        }

        // 저장된 activeCompanyId가 목록에 없으면 첫 회사로 자동 보정한다.
        function getActiveCompanyId() {
            const list = getCompanies();
            const saved = localStorage.getItem('activeCompanyId');
            if (saved && list.some(function(c) { return c.id === saved; })) return saved;
            return list.length > 0 ? list[0].id : DEFAULT_COMPANY.id;
        }

        function getActiveCompany() {
            const id = getActiveCompanyId();
            const found = getCompanies().find(function(c) { return c.id === id; });
            return found || Object.assign({}, DEFAULT_COMPANY);
        }

        function companyKey(name, companyId) {
            return name + '_' + companyId;
        }

        function storageKey(name) {
            return companyKey(name, getActiveCompanyId());
        }

        // 최초 1회, 멱등. companies 키가 이미 있으면 아무것도 하지 않는다.
        function migrateToMultiCompany() {
            if (localStorage.getItem('companies')) return;

            const id = DEFAULT_COMPANY.id;

            // 기존 flat 키를 default 네임스페이스로 복사 (원본은 롤백 대비 남겨둔다)
            ['employees', 'attendanceData', 'stampImage', 'customMemo'].forEach(function(name) {
                const legacy = localStorage.getItem(name);
                if (legacy !== null) safeSetItem(companyKey(name, id), legacy);
            });

            // 코드에 내장돼 있던 일용직 양식을 default 회사의 양식으로 이관
            if (localStorage.getItem(companyKey('dailyContractXlsx', id)) === null) {
                safeSetItem(companyKey('dailyContractXlsx', id), dailyContractExcelBase64);
            }

            saveCompanies([Object.assign({}, DEFAULT_COMPANY)]);
            localStorage.setItem('activeCompanyId', id);
            console.log('[마이그레이션] 다중 회사 구조로 이관 완료 (기존 flat 키는 보존됨)');
        }

        migrateToMultiCompany();

        let currentCalculation = null;
        let employees = JSON.parse(localStorage.getItem('employees')) || [];
```

- [ ] **Step 3: 마이그레이션 결과를 검증한다 (통과 확인)**

브라우저를 새로고침(F5)한 뒤 콘솔에 붙여넣는다:

```js
console.log('companies:', JSON.parse(localStorage.getItem('companies')));
console.log('activeCompanyId:', localStorage.getItem('activeCompanyId'));
console.log('storageKey(employees):', storageKey('employees'));
console.log('storageKey(customMemo):', storageKey('customMemo'));
console.log('xlsx len:', (localStorage.getItem('dailyContractXlsx_default') || '').length);
console.log('employees 복사 일치:', localStorage.getItem('employees_default') === localStorage.getItem('employees'));
```

기대 결과:
```
companies: [{id: "default", name: "농업회사법인(주)육구이", address: "경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층", ceo: "김우형, 김민서", phone: "031-444-8882", bizNo: "495-86-02705"}]
activeCompanyId: default
storageKey(employees): employees_default
storageKey(customMemo): customMemo_default
xlsx len: 49008
employees 복사 일치: true
```

> `employees` 키가 원래 없던 브라우저에서는 `employees 복사 일치: true`가 `null === null`로 참이 된다. 정상이다.

- [ ] **Step 4: 멱등성을 검증한다**

같은 콘솔에서 이어서 붙여넣는다:

```js
localStorage.setItem('companies', JSON.stringify([{id:'default',name:'수정된이름',address:'a',ceo:'b',phone:'c',bizNo:'d'}]));
migrateToMultiCompany();
console.log('멱등 확인:', JSON.parse(localStorage.getItem('companies'))[0].name);
```

기대 결과: `멱등 확인: 수정된이름`
(마이그레이션이 다시 돌았다면 `농업회사법인(주)육구이`로 덮어써졌을 것이다.)

검증 후 원상복구:

```js
localStorage.removeItem('companies');
localStorage.removeItem('activeCompanyId');
location.reload();
```

새로고침 후 `JSON.parse(localStorage.getItem('companies'))[0].name` 이 다시 `"농업회사법인(주)육구이"` 인지 확인한다.

- [ ] **Step 5: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 회사별 localStorage 네임스페이스 헬퍼와 최초 1회 마이그레이션 추가

여러 회사를 한 브라우저에서 전환해 쓰려면 저장 키가 회사별로
분리되어야 한다. 기존 flat 키는 롤백 대비로 남겨둔다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 2: 기존 localStorage 호출을 전부 `storageKey()` 경유로 전환

**Files:**
- Modify: `index.html` — 아래 19개 호출 지점 (백업/복원 함수 안의 9개는 Task 8에서 처리하므로 여기서는 건드리지 않는다)

**원본 기준 대상 목록 (총 19곳):**

| # | 원본 줄 | 함수/위치 | 키 |
|---|---|---|---|
| 1 | 1814 | 최상위 `let employees = ...` | `employees` (get) |
| 2 | 2124 | `saveEmployee()` | `employees` (set) |
| 3 | 2168 | `reinstateEmployee()` | `employees` (set) |
| 4 | 2232 | `saveResignedAt()` | `employees` (set) |
| 5 | 2251 | `cancelResigned()` | `employees` (set) |
| 6 | 2275 | `saveHireDateFromHistory()` | `employees` (set) |
| 7 | 2337 | `saveHistoryEdit()` | `employees` (set) |
| 8 | 2352 | `deleteHistory()` | `employees` (set) |
| 9 | 2388 | `deleteEmployee()` | `employees` (set) |
| 10 | 2420 | `updateEmployeeSalary()` | `employees` (set) |
| 11 | 2445 | `importEmployeeData()` | `employees` (set) |
| 12 | 2629 | 최상위 `let stampImageData = ...` | `stampImage` (get) |
| 13 | 2638 | `handleStampUpload()` | `stampImage` (set) |
| 14 | 2650 | `removeStamp()` | `stampImage` (remove) |
| 15 | 2664 | 최상위 `let attendanceData = ...` | `attendanceData` (get) |
| 16 | 2836 | `saveAttendance()` | `attendanceData` (set) |
| 17 | 2877 | `deleteAttendanceById()` | `attendanceData` (set) |
| 18 | 3467 | `saveCustomMemo()` | `customMemo` (set) |
| 19 | 3472 | `loadCustomMemo()` | `customMemo` (get) |

**Task 8에서 처리할 나머지 9곳 (지금은 그대로 둔다):** `downloadBackup()` 안 4곳(원본 3362-3365), `handleRestoreFile()` 안 5곳(원본 3421, 3425, 3430, 3433, 3438).

> #13·#14(`handleStampUpload`/`removeStamp`)는 Task 4에서 회사 폼 전용 함수로 교체되어 결국 사라진다. 그래도 여기서 함께 바꾸는 이유는 Task 2 종료 시점에 앱이 완전히 동작하는 상태여야 하기 때문이다.

- [ ] **Step 1: 전환 전 상태를 확인한다 (현재는 flat 키에 쓴다 — 실패 확인)**

브라우저에서 페이지를 열고 콘솔에 붙여넣는다:

```js
localStorage.setItem('customMemo_default', 'NAMESPACED');
localStorage.setItem('customMemo', 'FLAT');
showTab('reference');
console.log('메모 textarea 값:', document.getElementById('customMemo').value);
```

현재 예상 결과: `메모 textarea 값: FLAT`
(아직 flat 키를 읽고 있다는 증거. 전환 후에는 `NAMESPACED`가 나와야 한다.)

- [ ] **Step 2: `employees` 최상위 로드를 전환한다**

기존 코드:

```js
        let employees = JSON.parse(localStorage.getItem('employees')) || [];
```

새 코드:

```js
        let employees = JSON.parse(localStorage.getItem(storageKey('employees')) || '[]');
```

- [ ] **Step 3: `employees` 저장 10곳을 전환한다 — 반드시 이 순서로**

들여쓰기 24칸짜리 1곳(`importEmployeeData()`, 원본 2445줄)을 **먼저** 바꾼다. 12칸 패턴은 24칸 줄의 부분 문자열이기도 해서, 순서를 뒤집으면 두 번째 수정이 매치되지 않는다.

**(3-1) 24칸짜리 1곳 (유일하므로 `replace_all` 불필요):**

기존 코드:

```js
                        localStorage.setItem('employees', JSON.stringify(employees));
```

새 코드:

```js
                        safeSetItem(storageKey('employees'), JSON.stringify(employees));
```

**(3-2) 남은 12칸짜리 9곳 (`Edit` 툴의 `replace_all: true` 사용):**

기존 코드:

```js
            localStorage.setItem('employees', JSON.stringify(employees));
```

새 코드:

```js
            safeSetItem(storageKey('employees'), JSON.stringify(employees));
```

두 수정을 마친 뒤 남은 개수를 확인한다 (Grep 툴 또는 셸에서):

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
grep -n "localStorage.setItem('employees'" index.html
```

기대 결과: `backupData.employees`를 쓰는 `handleRestoreFile()` 안의 1줄만 남는다.

- [ ] **Step 4: `stampImage` 3곳을 전환한다**

기존 코드:

```js
        let stampImageData = localStorage.getItem('stampImage') || '';
```

새 코드:

```js
        let stampImageData = localStorage.getItem(storageKey('stampImage')) || '';
```

기존 코드:

```js
                stampImageData = e.target.result;
                localStorage.setItem('stampImage', stampImageData);
```

새 코드:

```js
                stampImageData = e.target.result;
                safeSetItem(storageKey('stampImage'), stampImageData);
```

기존 코드:

```js
                stampImageData = '';
                localStorage.removeItem('stampImage');
```

새 코드:

```js
                stampImageData = '';
                localStorage.removeItem(storageKey('stampImage'));
```

- [ ] **Step 5: `attendanceData` 3곳을 전환한다**

기존 코드:

```js
        let attendanceData = JSON.parse(localStorage.getItem('attendanceData')) || [];
```

새 코드:

```js
        let attendanceData = JSON.parse(localStorage.getItem(storageKey('attendanceData')) || '[]');
```

아래 문자열은 파일 안에 **정확히 2번** 등장한다 (`replace_all: true` 사용):

기존 코드:

```js
            localStorage.setItem('attendanceData', JSON.stringify(attendanceData));
```

새 코드:

```js
            safeSetItem(storageKey('attendanceData'), JSON.stringify(attendanceData));
```

- [ ] **Step 6: `customMemo` 2곳을 전환한다**

기존 코드:

```js
        function saveCustomMemo() {
            const memo = document.getElementById('customMemo').value;
            localStorage.setItem('customMemo', memo);
            alert('메모가 저장되었습니다.');
        }

        function loadCustomMemo() {
            const memo = localStorage.getItem('customMemo') || '';
            document.getElementById('customMemo').value = memo;
        }
```

새 코드:

```js
        function saveCustomMemo() {
            const memo = document.getElementById('customMemo').value;
            if (!safeSetItem(storageKey('customMemo'), memo)) return;
            alert('메모가 저장되었습니다.');
        }

        function loadCustomMemo() {
            const memo = localStorage.getItem(storageKey('customMemo')) || '';
            document.getElementById('customMemo').value = memo;
        }
```

- [ ] **Step 7: 전환 결과를 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤 콘솔에 붙여넣는다:

```js
localStorage.setItem('customMemo_default', 'NAMESPACED');
localStorage.setItem('customMemo', 'FLAT');
showTab('reference');
console.log('메모 textarea 값:', document.getElementById('customMemo').value);
```

기대 결과: `메모 textarea 값: NAMESPACED`

이어서 쓰기 경로도 확인한다:

```js
document.getElementById('customMemo').value = 'WRITE-TEST';
saveCustomMemo();            // "메모가 저장되었습니다." alert → 확인 클릭
console.log('namespaced:', localStorage.getItem('customMemo_default'));  // → WRITE-TEST
console.log('flat 그대로:', localStorage.getItem('customMemo'));          // → FLAT
```

기대 결과:
```
namespaced: WRITE-TEST
flat 그대로: FLAT
```

- [ ] **Step 8: 기존 기능이 깨지지 않았는지 수동 확인한다**

브라우저에서 순서대로 클릭한다:

1. **급여 계산** 탭 → 이름 `테스트직원`, 계약월급 `3000000` 입력 → `급여 계산하기` → 결과 카드가 표시되는지 확인
2. `직원 정보 저장` → "테스트직원님이 저장되었습니다." alert 확인
3. **직원 관리** 탭 → 재직 직원 목록에 `테스트직원` 행이 보이는지 확인
4. 콘솔: `JSON.parse(localStorage.getItem('employees_default')).map(e => e.name)` → `["테스트직원"]` (기존 직원이 있었다면 그 뒤에 추가됨)
5. **근태 관리** 탭 → 달력에서 아무 날짜 클릭 → 직원 `테스트직원` 선택 → 구분 `연차` → `저장` → "저장되었습니다." 확인
6. 콘솔: `JSON.parse(localStorage.getItem('attendanceData_default')).length` → `1` 이상
7. **직원 관리** 탭 → `테스트직원` 행의 `삭제` → 확인 → 목록에서 사라지는지 확인

- [ ] **Step 9: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "refactor: 직원/근태/도장/메모 저장 경로를 storageKey() 경유로 전환

회사별 데이터 분리를 위해 flat 키 직접 접근을 없앤다. 계산/렌더
로직은 그대로 두고 저장 키 이름만 바뀐다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 3: 회사 CRUD 데이터 함수 + 활성 회사 전환

**Files:**
- Modify: `index.html` — Task 1에서 넣은 `migrateToMultiCompany();` 호출 바로 아래에 CRUD 함수 블록 추가

**주의(의도적 미완성):** 이 Task의 `deleteCompany()`는 "마지막 회사 삭제 방지"와 "활성 회사 삭제 시 자동 전환"을 아직 포함하지 않는다. 두 엣지 케이스는 **Task 9**에서 정확한 수정 스니펫으로 추가한다. Task 3 검증에서는 회사가 2개 이상인 상태에서 비활성 회사만 삭제한다.

- [ ] **Step 1: CRUD 부재를 확인한다 (실패 확인)**

콘솔에 붙여넣는다:

```js
console.log('addCompany:', typeof addCompany);
console.log('switchCompany:', typeof switchCompany);
console.log('reloadActiveCompanyData:', typeof reloadActiveCompanyData);
```

기대 결과 (전부 미구현):
```
addCompany: undefined
switchCompany: undefined
reloadActiveCompanyData: undefined
```

- [ ] **Step 2: CRUD + 전환 함수를 추가한다**

기존 코드 (Task 1이 넣은 블록의 끝부분):

```js
        migrateToMultiCompany();

        let currentCalculation = null;
```

새 코드:

```js
        migrateToMultiCompany();

        /* ========== 다중 회사 지원: 회사 CRUD & 전환 ========== */

        function addCompany(profile) {
            const list = getCompanies();
            const company = {
                id: newCompanyId(),
                name: profile.name || '',
                address: profile.address || '',
                ceo: profile.ceo || '',
                phone: profile.phone || '',
                bizNo: profile.bizNo || ''
            };
            list.push(company);
            if (!saveCompanies(list)) return null;
            return company;
        }

        function updateCompany(id, profile) {
            const list = getCompanies();
            const idx = list.findIndex(function(c) { return c.id === id; });
            if (idx < 0) return false;
            list[idx] = {
                id: id,
                name: profile.name || '',
                address: profile.address || '',
                ceo: profile.ceo || '',
                phone: profile.phone || '',
                bizNo: profile.bizNo || ''
            };
            return saveCompanies(list);
        }

        function deleteCompany(id) {
            const list = getCompanies();
            const target = list.find(function(c) { return c.id === id; });
            if (!target) return false;
            if (!confirm('\'' + target.name + '\' 회사를 삭제하시겠습니까?\n해당 회사의 직원/근태/도장/메모/일용직 양식이 모두 삭제됩니다.')) return false;

            const remaining = list.filter(function(c) { return c.id !== id; });
            if (!saveCompanies(remaining)) return false;

            ['employees', 'attendanceData', 'stampImage', 'customMemo', 'dailyContractXlsx'].forEach(function(name) {
                localStorage.removeItem(companyKey(name, id));
            });

            reloadActiveCompanyData();
            alert('\'' + target.name + '\' 회사가 삭제되었습니다.');
            return true;
        }

        function switchCompany(id) {
            const list = getCompanies();
            if (!list.some(function(c) { return c.id === id; })) return;
            if (id === getActiveCompanyId()) return;
            localStorage.setItem('activeCompanyId', id);
            reloadActiveCompanyData();
        }

        // 활성 회사가 바뀐 뒤 메모리 변수와 화면을 전부 다시 맞춘다.
        function reloadActiveCompanyData() {
            employees = JSON.parse(localStorage.getItem(storageKey('employees')) || '[]');
            attendanceData = JSON.parse(localStorage.getItem(storageKey('attendanceData')) || '[]');
            stampImageData = localStorage.getItem(storageKey('stampImage')) || '';

            // 이전 회사 직원 기준으로 계산된 결과/계약서 미리보기는 무효화한다.
            currentCalculation = null;
            const resultArea = document.getElementById('resultArea');
            if (resultArea) resultArea.style.display = 'none';
            const previewArea = document.getElementById('contractPreviewArea');
            if (previewArea) previewArea.innerHTML = '';

            renderEmployeeTable();
            updateStatsEmployeeOptions();
            renderCalendar();
            renderAttendanceStats();
            alUpdateEmployeeOptions();
            loadCustomMemo();
            updateDataStatus();
        }

        let currentCalculation = null;
```

> `employees` / `attendanceData` / `stampImageData` / `currentCalculation` 은 이 블록보다 아래에서 `let`으로 선언되지만, `reloadActiveCompanyData()`는 페이지 로드 완료 후에만 호출되므로 TDZ 문제가 없다.

- [ ] **Step 3: CRUD가 동작하는지 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤 콘솔에 붙여넣는다:

```js
// 1) 두 번째 회사 추가
const c2 = addCompany({ name: '테스트상사', address: '서울시 강남구 1', ceo: '홍길동', phone: '02-000-0000', bizNo: '111-22-33333' });
console.log('추가된 회사:', c2);
console.log('회사 수:', getCompanies().length);            // → 2

// 2) 새 회사로 전환
switchCompany(c2.id);
console.log('활성 id:', getActiveCompanyId());              // → c2.id
console.log('활성 회사명:', getActiveCompany().name);        // → 테스트상사
console.log('storageKey:', storageKey('employees'));        // → employees_<c2.id>
console.log('직원 수(신규 회사):', employees.length);        // → 0
console.log('근태 수(신규 회사):', attendanceData.length);   // → 0

// 3) 프로필 수정
updateCompany(c2.id, { name: '테스트상사2', address: '서울시 강남구 2', ceo: '김철수', phone: '02-111-1111', bizNo: '111-22-33333' });
console.log('수정된 회사명:', getActiveCompany().name);      // → 테스트상사2
```

기대 결과:
```
추가된 회사: {id: "<crypto.randomUUID()가 만든 36자 UUID>", name: "테스트상사", address: "서울시 강남구 1", ceo: "홍길동", phone: "02-000-0000", bizNo: "111-22-33333"}
회사 수: 2
활성 id: <c2.id 와 동일한 값>
활성 회사명: 테스트상사
storageKey: employees_<c2.id>
직원 수(신규 회사): 0
근태 수(신규 회사): 0
수정된 회사명: 테스트상사2
```

- [ ] **Step 4: 데이터 격리와 삭제를 검증한다**

이어서 콘솔에 붙여넣는다:

```js
// 새 회사에서 직원 1명 저장
employees.push({ id: 999, name: '격리테스트', contractSalary: 1000000, data: {}, salaryHistory: [], createdAt: '2026-08-04' });
safeSetItem(storageKey('employees'), JSON.stringify(employees));

// default 회사로 되돌리기
switchCompany('default');
console.log('default 직원에 격리테스트 있음?:', employees.some(e => e.name === '격리테스트'));  // → false

// 다시 테스트회사로
const testId = getCompanies().find(c => c.id !== 'default').id;
switchCompany(testId);
console.log('테스트회사 직원 이름:', employees.map(e => e.name));  // → ["격리테스트"]

// default로 돌아온 뒤 비활성 회사 삭제 (confirm에서 '확인' 클릭)
switchCompany('default');
deleteCompany(testId);
console.log('회사 수:', getCompanies().length);                              // → 1
console.log('삭제된 회사 키 잔존?:', localStorage.getItem('employees_' + testId));  // → null
```

기대 결과:
```
default 직원에 격리테스트 있음?: false
테스트회사 직원 이름: ["격리테스트"]
회사 수: 1
삭제된 회사 키 잔존?: null
```

- [ ] **Step 5: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 회사 추가/수정/삭제 및 활성 회사 전환 함수 추가

전환 시 메모리에 로드된 직원/근태/도장을 해당 회사 것으로 다시 읽고
열려 있던 계산 결과와 계약서 미리보기를 무효화한다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 4: "회사 관리" 탭 UI

**Files:**
- Modify: `index.html` — 사이드바 nav, `tab-company` 마크업 신규, 계산기 탭의 도장 블록 제거, 기존 도장 3함수 교체, `showTab()` 확장, `DOMContentLoaded` 확장, `reloadActiveCompanyData()` 확장, `handleRestoreFile()` 안의 `updateStampPreview()` 호출 1줄 교체

**분해 조정 사유:** 원 계획에서는 xlsx 업로드 핸들러가 Task 7에 있었으나, Task 4가 만드는 마크업이 `handleCompanyXlsxUpload()`를 `onchange`로 참조하므로 함수가 없으면 버튼 클릭 시 즉시 `ReferenceError`가 난다. 중간 상태가 깨지지 않도록 **업로드 핸들러(확장자 검증 포함)를 마크업과 같은 Task 4에 둔다.** Task 7은 다운로드 동작과 버튼 활성화만 담당한다.

- [ ] **Step 1: 회사 관리 탭 부재를 확인한다 (실패 확인)**

콘솔에 붙여넣는다:

```js
console.log('탭 엘리먼트:', document.getElementById('tab-company'));
console.log('메뉴 버튼:', document.querySelector('[onclick="showTab(\'company\')"]'));
console.log('renderCompanyTable:', typeof renderCompanyTable);
console.log('계산기탭 도장 preview:', document.getElementById('stampPreview'));
```

기대 결과 (탭 미구현, 옛 도장 UI는 아직 계산기 탭에 있음):
```
탭 엘리먼트: null
메뉴 버튼: null
renderCompanyTable: undefined
계산기탭 도장 preview: <div id="stampPreview" ...>
```

- [ ] **Step 2: 사이드바에 "회사 관리" 메뉴를 추가한다**

기존 코드:

```html
                <div class="menu-divider"></div>
                <div class="menu-label">설정</div>
                <button class="menu-item" onclick="showTab('data-management')">
                    <span class="icon">💾</span>
                    데이터 관리
                </button>
```

새 코드:

```html
                <div class="menu-divider"></div>
                <div class="menu-label">설정</div>
                <button class="menu-item" onclick="showTab('company')">
                    <span class="icon">🏢</span>
                    회사 관리
                </button>
                <button class="menu-item" onclick="showTab('data-management')">
                    <span class="icon">💾</span>
                    데이터 관리
                </button>
```

- [ ] **Step 3: 계산기 탭의 도장 업로드 블록을 제거한다**

기존 코드 (통째로 삭제):

```html
                        <div style="margin-top: 20px; padding: 15px; background: #f8f9fa; border-radius: 8px;">
                            <label style="font-weight: bold; margin-bottom: 10px; display: block;">사업체 도장 이미지</label>
                            <div style="display: flex; align-items: center; gap: 15px; flex-wrap: wrap;">
                                <div id="stampPreview" style="width: 80px; height: 80px; border: 2px dashed #ccc; border-radius: 8px; display: flex; align-items: center; justify-content: center; overflow: hidden; background: white;">
                                    <span style="color: #999; font-size: 12px; text-align: center;">도장 없음</span>
                                </div>
                                <div>
                                    <input type="file" id="stampInput" accept="image/*" style="display: none;" onchange="handleStampUpload(event)">
                                    <button class="btn btn-secondary" style="padding: 8px 15px; font-size: 13px;" onclick="document.getElementById('stampInput').click()">이미지 선택</button>
                                    <button class="btn btn-danger" style="padding: 8px 15px; font-size: 13px; margin-left: 5px;" onclick="removeStamp()">삭제</button>
                                </div>
                                <span style="font-size: 12px; color: #666;">권장: 정사각형 PNG 이미지 (투명 배경)</span>
                            </div>
                        </div>

                        <div id="contractPreviewArea" style="margin-top: 20px;"></div>
```

새 코드 (도장 블록만 빠지고 미리보기 영역은 유지):

```html
                        <div id="contractPreviewArea" style="margin-top: 20px;"></div>
```

- [ ] **Step 4: "회사 관리" 탭 마크업을 추가한다**

기존 코드 (데이터 관리 탭의 마지막 부분 — `dataStampStatus` 로 위치를 특정한다):

```html
                                <div style="background: white; padding: 15px; border-radius: 8px; text-align: center;">
                                    <div style="font-size: 28px; font-weight: bold; color: #9b59b6;" id="dataStampStatus">없음</div>
                                    <div style="font-size: 14px; color: #666;">도장 이미지</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>
```

새 코드 (데이터 관리 탭 닫힌 직후에 `tab-company` 를 통째로 붙인다):

```html
                                <div style="background: white; padding: 15px; border-radius: 8px; text-align: center;">
                                    <div style="font-size: 28px; font-weight: bold; color: #9b59b6;" id="dataStampStatus">없음</div>
                                    <div style="font-size: 14px; color: #666;">도장 이미지</div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <div id="tab-company" class="tab-content">
                    <div class="section">
                        <div class="section-title">등록된 회사</div>
                        <table class="employee-table">
                            <thead>
                                <tr>
                                    <th>상호명</th>
                                    <th>사업자등록번호</th>
                                    <th>대표자</th>
                                    <th>상태</th>
                                    <th>관리</th>
                                </tr>
                            </thead>
                            <tbody id="companyTableBody">
                                <tr>
                                    <td colspan="5" style="text-align: center; color: #999;">등록된 회사가 없습니다.</td>
                                </tr>
                            </tbody>
                        </table>
                    </div>

                    <div class="section">
                        <div class="section-title" id="companyFormTitle">회사 추가</div>
                        <input type="hidden" id="companyEditingId" value="">
                        <div class="input-grid">
                            <div class="input-group">
                                <label>상호명 <span style="color:#dc3545;">*</span></label>
                                <input type="text" id="companyName" placeholder="예: 농업회사법인(주)육구이">
                            </div>
                            <div class="input-group">
                                <label>사업자등록번호 <span style="color:#dc3545;">*</span></label>
                                <input type="text" id="companyBizNo" placeholder="예: 495-86-02705">
                            </div>
                            <div class="input-group">
                                <label>대표자</label>
                                <input type="text" id="companyCeo" placeholder="예: 김우형, 김민서">
                            </div>
                            <div class="input-group">
                                <label>전화</label>
                                <input type="text" id="companyPhone" placeholder="예: 031-444-8882">
                            </div>
                        </div>
                        <div class="input-group" style="margin-top: 15px;">
                            <label>소재지</label>
                            <input type="text" id="companyAddress" placeholder="예: 경기도 안양시 만안구 박달로 298">
                        </div>
                        <div class="btn-group">
                            <button class="btn btn-primary" onclick="saveCompanyForm()">저장</button>
                            <button class="btn btn-secondary" onclick="resetCompanyForm()">새 회사 입력</button>
                        </div>
                    </div>

                    <div class="section">
                        <div class="section-title">회사 자산 (도장 / 일용직 양식)</div>
                        <p id="companyAssetsGuide" style="font-size: 13px; color: #999; margin-bottom: 15px;">
                            회사를 먼저 저장하거나 위 목록에서 <strong>수정</strong>을 눌러 회사를 선택하면 업로드할 수 있습니다.
                        </p>
                        <div style="padding: 15px; background: #f8f9fa; border-radius: 8px; margin-bottom: 15px;">
                            <label style="font-weight: bold; margin-bottom: 10px; display: block;">사업체 도장 이미지</label>
                            <div style="display: flex; align-items: center; gap: 15px; flex-wrap: wrap;">
                                <div id="companyStampPreview" style="width: 80px; height: 80px; border: 2px dashed #ccc; border-radius: 8px; display: flex; align-items: center; justify-content: center; overflow: hidden; background: white;">
                                    <span style="color: #999; font-size: 12px; text-align: center;">도장 없음</span>
                                </div>
                                <div>
                                    <input type="file" id="companyStampInput" accept="image/*" style="display: none;" onchange="handleCompanyStampUpload(event)">
                                    <button class="btn btn-secondary" style="padding: 8px 15px; font-size: 13px;" onclick="document.getElementById('companyStampInput').click()">이미지 선택</button>
                                    <button class="btn btn-danger" style="padding: 8px 15px; font-size: 13px; margin-left: 5px;" onclick="removeCompanyStamp()">삭제</button>
                                </div>
                                <span style="font-size: 12px; color: #666;">권장: 정사각형 PNG 이미지 (투명 배경)</span>
                            </div>
                        </div>
                        <div style="padding: 15px; background: #f8f9fa; border-radius: 8px;">
                            <label style="font-weight: bold; margin-bottom: 10px; display: block;">일용직 근로계약서 양식 (.xlsx)</label>
                            <div style="display: flex; align-items: center; gap: 15px; flex-wrap: wrap;">
                                <span id="companyXlsxStatus" style="font-size: 13px; color: #666;">등록된 양식 없음</span>
                                <div>
                                    <input type="file" id="companyXlsxInput" accept=".xlsx" style="display: none;" onchange="handleCompanyXlsxUpload(event)">
                                    <button class="btn btn-secondary" style="padding: 8px 15px; font-size: 13px;" onclick="document.getElementById('companyXlsxInput').click()">파일 선택</button>
                                    <button class="btn btn-danger" style="padding: 8px 15px; font-size: 13px; margin-left: 5px;" onclick="removeCompanyXlsx()">삭제</button>
                                </div>
                                <span style="font-size: 12px; color: #666;">이 회사 전용 다운로드 양식입니다.</span>
                            </div>
                        </div>
                    </div>
                </div>
```

- [ ] **Step 5: 기존 도장 3함수를 회사 폼 전용 함수로 교체한다**

기존 코드 (`handleStampUpload` / `removeStamp` / `updateStampPreview` 전체):

```js
        function handleStampUpload(event) {
            const file = event.target.files[0];
            if (!file) return;
            if (!file.type.startsWith('image/')) { alert('이미지 파일만 업로드 가능합니다.'); return; }
            const reader = new FileReader();
            reader.onload = function(e) {
                stampImageData = e.target.result;
                safeSetItem(storageKey('stampImage'), stampImageData);
                updateStampPreview();
                alert('도장 이미지가 저장되었습니다.');
            };
            reader.readAsDataURL(file);
            event.target.value = '';
        }

        function removeStamp() {
            if (!stampImageData) { alert('등록된 도장이 없습니다.'); return; }
            if (confirm('도장 이미지를 삭제하시겠습니까?')) {
                stampImageData = '';
                localStorage.removeItem(storageKey('stampImage'));
                updateStampPreview();
                alert('도장 이미지가 삭제되었습니다.');
            }
        }

        function updateStampPreview() {
            const preview = document.getElementById('stampPreview');
            if (stampImageData) preview.innerHTML = `<img src="${stampImageData}" style="max-width: 100%; max-height: 100%; object-fit: contain;">`;
            else preview.innerHTML = '<span style="color: #999; font-size: 12px; text-align: center;">도장 없음</span>';
        }
```

새 코드 (회사 관리 탭 전체 로직):

```js
        /* ========== 회사 관리 탭 ========== */

        // 폼이 편집 중인 회사 id. 빈 문자열이면 '신규 추가' 모드.
        function getEditingCompanyId() {
            const el = document.getElementById('companyEditingId');
            return el ? el.value : '';
        }

        function renderCompanyTable() {
            const tbody = document.getElementById('companyTableBody');
            if (!tbody) return;
            const list = getCompanies();
            const activeId = getActiveCompanyId();
            if (list.length === 0) {
                tbody.innerHTML = '<tr><td colspan="5" style="text-align: center; color: #999;">등록된 회사가 없습니다.</td></tr>';
                return;
            }
            tbody.innerHTML = list.map(function(c) {
                const id = escapeHtml(c.id);
                const isActive = c.id === activeId;
                const statusHtml = isActive
                    ? '<span class="badge badge-up">활성</span>'
                    : `<button class="btn btn-info" style="padding:5px 10px; font-size:12px;" onclick="switchCompany('${id}')">전환</button>`;
                return `<tr${isActive ? ' style="background:#f0f7ff;"' : ''}>` +
                    `<td><strong>${escapeHtml(c.name || '(이름 없음)')}</strong></td>` +
                    `<td>${escapeHtml(c.bizNo || '-')}</td>` +
                    `<td>${escapeHtml(c.ceo || '-')}</td>` +
                    `<td>${statusHtml}</td>` +
                    `<td><button class="btn btn-secondary" style="padding:5px 10px; font-size:12px;" onclick="openCompanyForm('${id}')">수정</button>` +
                    `<button class="btn btn-danger" style="padding:5px 10px; font-size:12px;" onclick="deleteCompany('${id}')">삭제</button></td>` +
                    '</tr>';
            }).join('');
        }

        function openCompanyForm(id) {
            const company = getCompanies().find(function(c) { return c.id === id; });
            if (!company) return;
            document.getElementById('companyEditingId').value = company.id;
            document.getElementById('companyFormTitle').textContent = '회사 수정: ' + (company.name || '(이름 없음)');
            document.getElementById('companyName').value = company.name || '';
            document.getElementById('companyBizNo').value = company.bizNo || '';
            document.getElementById('companyCeo').value = company.ceo || '';
            document.getElementById('companyPhone').value = company.phone || '';
            document.getElementById('companyAddress').value = company.address || '';
            updateCompanyAssetsGuide();
            updateCompanyStampPreview();
            updateCompanyXlsxStatus();
        }

        function resetCompanyForm() {
            const editingEl = document.getElementById('companyEditingId');
            if (!editingEl) return;
            editingEl.value = '';
            document.getElementById('companyFormTitle').textContent = '회사 추가';
            ['companyName', 'companyBizNo', 'companyCeo', 'companyPhone', 'companyAddress'].forEach(function(id) {
                document.getElementById(id).value = '';
            });
            updateCompanyAssetsGuide();
            updateCompanyStampPreview();
            updateCompanyXlsxStatus();
        }

        function saveCompanyForm() {
            const profile = {
                name: document.getElementById('companyName').value.trim(),
                bizNo: document.getElementById('companyBizNo').value.trim(),
                ceo: document.getElementById('companyCeo').value.trim(),
                phone: document.getElementById('companyPhone').value.trim(),
                address: document.getElementById('companyAddress').value.trim()
            };
            if (!profile.name) { alert('상호명을 입력해주세요.'); return; }
            if (!profile.bizNo) { alert('사업자등록번호를 입력해주세요.'); return; }

            const editingId = getEditingCompanyId();
            if (editingId) {
                if (!updateCompany(editingId, profile)) { alert('회사 정보 저장에 실패했습니다.'); return; }
                document.getElementById('companyFormTitle').textContent = '회사 수정: ' + profile.name;
                alert('\'' + profile.name + '\' 회사 정보가 수정되었습니다.');
            } else {
                const created = addCompany(profile);
                if (!created) { alert('회사 추가에 실패했습니다.'); return; }
                document.getElementById('companyEditingId').value = created.id;
                document.getElementById('companyFormTitle').textContent = '회사 수정: ' + created.name;
                alert('\'' + profile.name + '\' 회사가 추가되었습니다.\n이제 도장 이미지와 일용직 양식을 업로드할 수 있습니다.');
            }
            renderCompanyTable();
            updateCompanyAssetsGuide();
            updateCompanyStampPreview();
            updateCompanyXlsxStatus();
        }

        function updateCompanyAssetsGuide() {
            const guide = document.getElementById('companyAssetsGuide');
            if (!guide) return;
            guide.style.display = getEditingCompanyId() ? 'none' : '';
        }

        function updateCompanyStampPreview() {
            const preview = document.getElementById('companyStampPreview');
            if (!preview) return;
            const editingId = getEditingCompanyId();
            const data = editingId ? (localStorage.getItem(companyKey('stampImage', editingId)) || '') : '';
            if (data) preview.innerHTML = `<img src="${data}" style="max-width: 100%; max-height: 100%; object-fit: contain;">`;
            else preview.innerHTML = '<span style="color: #999; font-size: 12px; text-align: center;">도장 없음</span>';
        }

        function handleCompanyStampUpload(event) {
            const editingId = getEditingCompanyId();
            if (!editingId) {
                alert('먼저 회사를 저장하거나 목록에서 수정할 회사를 선택해주세요.');
                event.target.value = '';
                return;
            }
            const file = event.target.files[0];
            if (!file) return;
            if (!file.type.startsWith('image/')) {
                alert('이미지 파일만 업로드 가능합니다.');
                event.target.value = '';
                return;
            }
            const reader = new FileReader();
            reader.onload = function(e) {
                if (!safeSetItem(companyKey('stampImage', editingId), e.target.result)) return;
                if (editingId === getActiveCompanyId()) stampImageData = e.target.result;
                updateCompanyStampPreview();
                updateDataStatus();
                alert('도장 이미지가 저장되었습니다.');
            };
            reader.readAsDataURL(file);
            event.target.value = '';
        }

        function removeCompanyStamp() {
            const editingId = getEditingCompanyId();
            if (!editingId) { alert('먼저 목록에서 회사를 선택해주세요.'); return; }
            if (!localStorage.getItem(companyKey('stampImage', editingId))) { alert('등록된 도장이 없습니다.'); return; }
            if (!confirm('도장 이미지를 삭제하시겠습니까?')) return;
            localStorage.removeItem(companyKey('stampImage', editingId));
            if (editingId === getActiveCompanyId()) stampImageData = '';
            updateCompanyStampPreview();
            updateDataStatus();
            alert('도장 이미지가 삭제되었습니다.');
        }

        function updateCompanyXlsxStatus() {
            const el = document.getElementById('companyXlsxStatus');
            if (!el) return;
            const editingId = getEditingCompanyId();
            const data = editingId ? localStorage.getItem(companyKey('dailyContractXlsx', editingId)) : null;
            if (data) {
                el.textContent = '등록됨 (약 ' + Math.round(data.length * 3 / 4 / 1024) + ' KB)';
                el.style.color = '#28a745';
            } else {
                el.textContent = '등록된 양식 없음';
                el.style.color = '#666';
            }
        }

        function handleCompanyXlsxUpload(event) {
            const editingId = getEditingCompanyId();
            if (!editingId) {
                alert('먼저 회사를 저장하거나 목록에서 수정할 회사를 선택해주세요.');
                event.target.value = '';
                return;
            }
            const file = event.target.files[0];
            if (!file) return;
            if (!/\.xlsx$/i.test(file.name)) {
                alert('.xlsx 확장자 파일만 업로드할 수 있습니다.');
                event.target.value = '';
                return;
            }
            const reader = new FileReader();
            reader.onload = function(e) {
                // readAsDataURL 결과는 "data:...;base64,XXXX" 형태라 base64 본문만 떼어 저장한다.
                const base64 = String(e.target.result).split(',')[1] || '';
                if (!base64) { alert('파일을 읽을 수 없습니다.'); return; }
                if (!safeSetItem(companyKey('dailyContractXlsx', editingId), base64)) return;
                updateCompanyXlsxStatus();
                alert('일용직 근로계약서 양식이 저장되었습니다.');
            };
            reader.readAsDataURL(file);
            event.target.value = '';
        }

        function removeCompanyXlsx() {
            const editingId = getEditingCompanyId();
            if (!editingId) { alert('먼저 목록에서 회사를 선택해주세요.'); return; }
            if (!localStorage.getItem(companyKey('dailyContractXlsx', editingId))) { alert('등록된 양식이 없습니다.'); return; }
            if (!confirm('일용직 근로계약서 양식을 삭제하시겠습니까?')) return;
            localStorage.removeItem(companyKey('dailyContractXlsx', editingId));
            updateCompanyXlsxStatus();
            alert('양식이 삭제되었습니다.');
        }
```

- [ ] **Step 6: `showTab()`에 회사 관리 탭을 등록한다**

기존 코드:

```js
                'reference': { title: '참고사항', desc: '급여 계산 및 근로 관련 참고사항입니다.' },
                'data-management': { title: '데이터 관리', desc: '데이터 백업 및 복원을 관리합니다.' }
            };
```

새 코드:

```js
                'reference': { title: '참고사항', desc: '급여 계산 및 근로 관련 참고사항입니다.' },
                'data-management': { title: '데이터 관리', desc: '데이터 백업 및 복원을 관리합니다.' },
                'company': { title: '회사 관리', desc: '회사 정보와 도장·일용직 양식을 회사별로 관리합니다.' }
            };
```

기존 코드:

```js
            if (tabName === 'reference') {
                loadCustomMemo();
            }
        }
```

새 코드:

```js
            if (tabName === 'reference') {
                loadCustomMemo();
            }
            if (tabName === 'company') {
                renderCompanyTable();
            }
        }
```

- [ ] **Step 7: `reloadActiveCompanyData()`가 회사 목록도 다시 그리게 한다**

기존 코드:

```js
            loadCustomMemo();
            updateDataStatus();
        }

        let currentCalculation = null;
```

새 코드:

```js
            loadCustomMemo();
            updateDataStatus();
            renderCompanyTable();
        }

        let currentCalculation = null;
```

- [ ] **Step 8: 사라진 `updateStampPreview()` 호출 2곳을 고친다**

기존 코드 (`handleRestoreFile()` 안):

```js
                    updateDataStatus();
                    updateStampPreview();
                    alert('데이터가 성공적으로 복원되었습니다!');
```

새 코드:

```js
                    updateDataStatus();
                    updateCompanyStampPreview();
                    alert('데이터가 성공적으로 복원되었습니다!');
```

기존 코드 (`DOMContentLoaded` 안):

```js
            updateStampPreview();
            initAttendanceTab();
        });
```

새 코드:

```js
            resetCompanyForm();
            renderCompanyTable();
            initAttendanceTab();
        });
```

- [ ] **Step 9: `updateStampPreview` 잔존 호출이 없는지 확인한다**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
grep -n "updateStampPreview\|handleStampUpload\|removeStamp()\|stampPreview\"\|getElementById('stampInput')" index.html
```

기대 결과: **아무것도 출력되지 않는다** (모두 `companyStampPreview` / `handleCompanyStampUpload` / `removeCompanyStamp` / `companyStampInput` 으로 교체됨).

- [ ] **Step 10: 회사 관리 탭을 수동 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤:

1. 사이드바 하단 **설정** 아래에 `🏢 회사 관리` 버튼이 보이는지 확인 → 클릭
2. 상단 헤더가 `회사 관리 / 회사 정보와 도장·일용직 양식을 회사별로 관리합니다.` 로 바뀌는지 확인
3. **등록된 회사** 표에 `농업회사법인(주)육구이` 한 행이 있고, 상태 칸에 초록색 `활성` 배지가 있는지 확인
4. **회사 자산** 섹션의 회색 안내문("회사를 먼저 저장하거나...")이 보이는지 확인
5. `이미지 선택` 클릭 → 파일 선택 시 `먼저 회사를 저장하거나 목록에서 수정할 회사를 선택해주세요.` alert 확인
6. 목록의 `수정` 클릭 → 폼 제목이 `회사 수정: 농업회사법인(주)육구이` 로 바뀌고 5개 입력칸이 채워지는지 확인, 안내문이 사라지는지 확인
7. 일용직 양식 상태가 `등록됨 (약 36 KB)` 로 표시되는지 확인 (Task 1 마이그레이션이 넣은 값)
8. `새 회사 입력` 클릭 → 폼이 비고 제목이 `회사 추가` 로 돌아가는지 확인
9. 상호명 `테스트상사`, 사업자등록번호 `111-22-33333` 입력 → `저장` → 추가 alert 확인 → 목록에 2번째 행이 생기고 상태 칸에 `전환` 버튼이 보이는지 확인
10. 상호명만 비우고 `저장` → `상호명을 입력해주세요.` alert 확인

콘솔 확인:

```js
console.log('회사 수:', getCompanies().length);                    // → 2
console.log('폼 편집중 id:', getEditingCompanyId());               // → 방금 추가한 회사 id
console.log('계산기탭 도장 UI 제거됨:', document.getElementById('stampPreview'));  // → null
```

- [ ] **Step 11: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 회사 관리 탭 추가 (목록/프로필 폼/도장·양식 업로드)

계산기 탭에 있던 도장 업로드는 회사별 자산이므로 회사 관리 폼으로
옮긴다. 도장과 양식은 폼에서 선택된 회사에 귀속된다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 5: 사이드바 회사 전환 드롭다운

**Files:**
- Modify: `index.html` — 사이드바 헤더의 `<p>농업회사법인(주)육구이</p>`, `renderCompanySelector()` 신규, `reloadActiveCompanyData()` / `saveCompanyForm()` / `DOMContentLoaded` 에 호출 추가

- [ ] **Step 1: 드롭다운 부재를 확인한다 (실패 확인)**

콘솔에 붙여넣는다:

```js
console.log('셀렉터:', document.getElementById('companySelector'));
console.log('renderCompanySelector:', typeof renderCompanySelector);
console.log('사이드바 헤더 p:', document.querySelector('.sidebar-header p').outerHTML);
```

기대 결과:
```
셀렉터: null
renderCompanySelector: undefined
사이드바 헤더 p: <p>농업회사법인(주)육구이</p>
```

- [ ] **Step 2: 고정 텍스트를 `<select>` 로 교체한다**

기존 코드:

```html
            <div class="sidebar-header">
                <h1>급여 관리</h1>
                <p>농업회사법인(주)육구이</p>
            </div>
```

새 코드:

```html
            <div class="sidebar-header">
                <h1>급여 관리</h1>
                <select id="companySelector" onchange="switchCompany(this.value)" style="width: 100%; margin-top: 8px; padding: 6px 8px; border: 1px solid rgba(255,255,255,0.25); border-radius: 6px; background: rgba(255,255,255,0.1); color: white; font-size: 12px; font-family: inherit; cursor: pointer;"></select>
            </div>
```

- [ ] **Step 3: `renderCompanySelector()` 를 추가한다**

기존 코드 (Task 4가 넣은 회사 관리 블록의 첫 함수 앞):

```js
        /* ========== 회사 관리 탭 ========== */

        // 폼이 편집 중인 회사 id. 빈 문자열이면 '신규 추가' 모드.
        function getEditingCompanyId() {
```

새 코드:

```js
        /* ========== 회사 관리 탭 ========== */

        // 사이드바 상단 회사 전환 드롭다운
        function renderCompanySelector() {
            const sel = document.getElementById('companySelector');
            if (!sel) return;
            const list = getCompanies();
            sel.innerHTML = list.map(function(c) {
                return `<option value="${escapeHtml(c.id)}" style="color:#2c3e50;">${escapeHtml(c.name || '(이름 없음)')}</option>`;
            }).join('');
            sel.value = getActiveCompanyId();
        }

        // 폼이 편집 중인 회사 id. 빈 문자열이면 '신규 추가' 모드.
        function getEditingCompanyId() {
```

- [ ] **Step 4: 회사 목록/활성 회사가 바뀌는 3지점에서 드롭다운을 다시 그린다**

기존 코드 (`reloadActiveCompanyData()` 끝):

```js
            loadCustomMemo();
            updateDataStatus();
            renderCompanyTable();
        }
```

새 코드:

```js
            loadCustomMemo();
            updateDataStatus();
            renderCompanyTable();
            renderCompanySelector();
        }
```

기존 코드 (`saveCompanyForm()` 끝):

```js
            renderCompanyTable();
            updateCompanyAssetsGuide();
            updateCompanyStampPreview();
            updateCompanyXlsxStatus();
        }
```

새 코드:

```js
            renderCompanyTable();
            renderCompanySelector();
            updateCompanyAssetsGuide();
            updateCompanyStampPreview();
            updateCompanyXlsxStatus();
        }
```

기존 코드 (`DOMContentLoaded` 안):

```js
            resetCompanyForm();
            renderCompanyTable();
            initAttendanceTab();
```

새 코드:

```js
            resetCompanyForm();
            renderCompanyTable();
            renderCompanySelector();
            initAttendanceTab();
```

- [ ] **Step 5: 드롭다운을 수동 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤:

1. 사이드바 상단 `급여 관리` 제목 아래에 드롭다운이 보이는지 확인
2. 드롭다운을 열면 `농업회사법인(주)육구이` 와 Task 4에서 만든 `테스트상사` 두 항목이 보이는지 확인
3. 현재 선택값이 `농업회사법인(주)육구이` 인지 확인
4. `테스트상사` 로 변경 → **직원 관리** 탭으로 이동 → 목록이 `재직 직원이 없습니다.` 로 비어 있는지 확인
5. **근태 관리** 탭 → 달력에 아무 근태 표시가 없는지 확인
6. 드롭다운을 다시 `농업회사법인(주)육구이` 로 변경 → **직원 관리** 탭에 기존 직원이 돌아오는지 확인

콘솔 확인:

```js
const sel = document.getElementById('companySelector');
console.log('옵션 개수:', sel.options.length);                                  // → 2
console.log('옵션 텍스트:', Array.from(sel.options).map(o => o.text));
console.log('선택값 == 활성 id:', sel.value === getActiveCompanyId());          // → true
```

기대 결과:
```
옵션 개수: 2
옵션 텍스트: ["농업회사법인(주)육구이", "테스트상사"]
선택값 == 활성 id: true
```

- [ ] **Step 6: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 사이드바 상단에 회사 전환 드롭다운 추가

고정 회사명 텍스트를 select로 바꿔 어느 탭에서든 회사를 전환할 수
있게 한다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 6: `generateContract()` 하드코딩 회사 정보 제거

**Files:**
- Modify: `index.html` — `generateContract()` 내부 3개 지점 ("갑" 표, 서명란)

- [ ] **Step 1: 현재 하드코딩되어 있음을 확인한다 (실패 확인)**

브라우저에서:

1. 사이드바 드롭다운을 `테스트상사` 로 전환
2. **급여 계산** 탭 → 이름 `계약서테스트`, 계약월급 `2500000` 입력 → `급여 계산하기`
3. `근로계약서 작성` → 계약 시작일 오늘 → `계약서 생성`
4. 화면 아래 계약서 미리보기 확인

콘솔에서:

```js
const html = document.getElementById('contractPreviewArea').innerHTML;
console.log('육구이 하드코딩 잔존?:', html.includes('농업회사법인㈜육구이'));
console.log('테스트상사 반영?:', html.includes('테스트상사'));
```

기대 결과 (현재 = 실패 상태):
```
육구이 하드코딩 잔존?: true
테스트상사 반영?: false
```

- [ ] **Step 2: 활성 회사 정보를 지역 변수로 뽑는다**

기존 코드:

```js
        function generateContract() {
            if (!currentCalculation) { alert('먼저 급여 계산을 해주세요.'); return; }
            const name = currentCalculation.name || '';
```

새 코드:

```js
        function generateContract() {
            if (!currentCalculation) { alert('먼저 급여 계산을 해주세요.'); return; }
            const company = getActiveCompany();
            const companyName = escapeHtml(company.name || '');
            const companyAddress = escapeHtml(company.address || '');
            const companyCeo = escapeHtml(company.ceo || '');
            const companyPhone = escapeHtml(company.phone || '');
            const companyBizNo = escapeHtml(company.bizNo || '');
            const name = currentCalculation.name || '';
```

- [ ] **Step 3: "갑"(사용자) 표의 하드코딩을 치환한다**

기존 코드:

```html
<tr><th rowspan="3">"갑"<br>(사용자)</th><th>사업장 명칭</th><td>농업회사법인㈜육구이</td><th>전화</th><td>031-444-8882</td></tr>
<tr><th>소재지</th><td colspan="3">경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층</td></tr>
<tr><th>대표</th><td>김우형, 김민서</td><th>사업자등록번호</th><td>495-86-02705</td></tr>
```

새 코드:

```html
<tr><th rowspan="3">"갑"<br>(사용자)</th><th>사업장 명칭</th><td>${companyName}</td><th>전화</th><td>${companyPhone}</td></tr>
<tr><th>소재지</th><td colspan="3">${companyAddress}</td></tr>
<tr><th>대표</th><td>${companyCeo}</td><th>사업자등록번호</th><td>${companyBizNo}</td></tr>
```

- [ ] **Step 4: 서명란의 하드코딩을 치환한다**

기존 코드:

```html
<div style="margin-top:20px;">
<p><strong>(갑) 사업체명:</strong> 농업회사법인㈜육구이</p>
<p><strong>소재지:</strong> 경기도 안양시 만안구 박달로 298, 협신식품 나동 지하1층</p>
<p><strong>대표자:</strong> 김우형, 김민서 <span style="float:right;">${stampImageData ? `<img src="${stampImageData}" style="width:80px; height:80px; object-fit:contain;">` : ''}(서명/인)</span></p>
</div>
```

새 코드:

```html
<div style="margin-top:20px;">
<p><strong>(갑) 사업체명:</strong> ${companyName}</p>
<p><strong>소재지:</strong> ${companyAddress}</p>
<p><strong>대표자:</strong> ${companyCeo} <span style="float:right;">${stampImageData ? `<img src="${stampImageData}" style="width:80px; height:80px; object-fit:contain;">` : ''}(서명/인)</span></p>
</div>
```

- [ ] **Step 5: 하드코딩 잔존 여부를 확인한다**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
grep -n "농업회사법인㈜육구이\|031-444-8882\|495-86-02705\|김우형, 김민서\|협신식품 나동 지하1층" index.html
```

기대 결과: `DEFAULT_COMPANY` 상수 정의 안의 5줄 **만** 출력된다. `generateContract()` 안에는 한 건도 남지 않는다.

- [ ] **Step 6: 계약서 반영을 수동 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤:

1. 드롭다운을 `테스트상사` 로 전환
2. **회사 관리** 탭 → `테스트상사` 행 `수정` → 소재지 `서울시 강남구 테헤란로 1`, 대표자 `홍길동`, 전화 `02-123-4567` 입력 → `저장`
3. **급여 계산** 탭 → 이름 `계약서테스트`, 계약월급 `2500000` → `급여 계산하기`
4. `근로계약서 작성` → 계약 시작일 오늘 → `계약서 생성`
5. 미리보기의 "갑" 표에 `테스트상사` / `02-123-4567` / `서울시 강남구 테헤란로 1` / `홍길동` / `111-22-33333` 이 보이는지 눈으로 확인
6. 맨 아래 서명란에도 같은 값이 들어갔는지 확인

콘솔 확인:

```js
const html = document.getElementById('contractPreviewArea').innerHTML;
console.log('회사명 반영:', html.includes('테스트상사'));           // → true
console.log('주소 반영:', html.includes('서울시 강남구 테헤란로 1')); // → true
console.log('사업자번호 반영:', html.includes('111-22-33333'));     // → true
console.log('육구이 잔존:', html.includes('농업회사법인㈜육구이'));   // → false
```

7. 드롭다운을 `농업회사법인(주)육구이` 로 되돌린 뒤 3~4단계를 반복해 육구이 정보가 정상 출력되는지 확인

- [ ] **Step 7: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 근로계약서에 활성 회사 프로필을 반영

계약서 템플릿에 육구이 정보가 하드코딩돼 있어 다른 회사로 전환해도
같은 회사명이 찍혔다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 7: 일용직 xlsx 다운로드를 회사별 업로드 파일로 전환

**Files:**
- Modify: `index.html` — `downloadDailyContract()`, 일용직 탭 마크업(버튼 id + 안내문), `updateDailyContractAvailability()` 신규, `reloadActiveCompanyData()` / `handleCompanyXlsxUpload()` / `removeCompanyXlsx()` / `DOMContentLoaded` 에 호출 추가

- [ ] **Step 1: 현재 전역 상수를 쓰고 있음을 확인한다 (실패 확인)**

브라우저에서:

1. 드롭다운을 `테스트상사` 로 전환 (이 회사에는 xlsx 양식이 없다)
2. **일용직 근로계약서** 탭으로 이동

콘솔에서:

```js
console.log('활성 회사 양식:', localStorage.getItem(storageKey('dailyContractXlsx')));  // → null
console.log('버튼 id 존재:', document.getElementById('dailyContractBtn'));               // → null
console.log('updateDailyContractAvailability:', typeof updateDailyContractAvailability); // → undefined
const btn = document.querySelector('.download-btn');
console.log('버튼 disabled:', btn.disabled);                                             // → false
```

3. `엑셀 파일 다운로드` 클릭 → **양식이 없는 회사인데도 육구이 양식이 다운로드된다** (버그 확인)

- [ ] **Step 2: `downloadDailyContract()` 를 회사별 양식 기준으로 바꾼다**

기존 코드:

```js
        function downloadDailyContract() {
            const byteCharacters = atob(dailyContractExcelBase64);
            const byteNumbers = new Array(byteCharacters.length);
```

새 코드:

```js
        function downloadDailyContract() {
            const base64 = localStorage.getItem(storageKey('dailyContractXlsx'));
            if (!base64) {
                alert('등록된 일용직 근로계약서 양식이 없습니다.\n[회사 관리] 탭에서 이 회사의 양식을 먼저 업로드해주세요.');
                return;
            }
            const byteCharacters = atob(base64);
            const byteNumbers = new Array(byteCharacters.length);
```

> `dailyContractExcelBase64` 상수는 삭제하지 않는다. 마이그레이션이 `dailyContractXlsx_default` 를 시드할 때 여전히 필요하다.

- [ ] **Step 3: 일용직 탭에 버튼 id와 안내문을 추가한다**

기존 코드:

```html
                        <button class="download-btn" onclick="downloadDailyContract()">
                            <span>📥</span>
                            엑셀 파일 다운로드
                        </button>
                        <p style="margin-top: 20px; font-size: 13px; color: #888;">
                            파일명: 근로계약.xlsx
                        </p>
```

새 코드:

```html
                        <button class="download-btn" id="dailyContractBtn" onclick="downloadDailyContract()">
                            <span>📥</span>
                            엑셀 파일 다운로드
                        </button>
                        <p id="dailyContractGuide" style="margin-top: 20px; padding: 15px; background: #fff3cd; border: 1px solid #ffc107; border-radius: 8px; font-size: 13px; color: #856404; display: none;">
                            ⚠️ 이 회사에 등록된 양식이 없습니다. <strong>회사 관리</strong> 탭에서 양식을 먼저 업로드해주세요.
                        </p>
                        <p style="margin-top: 20px; font-size: 13px; color: #888;">
                            파일명: 근로계약.xlsx
                        </p>
```

- [ ] **Step 4: `updateDailyContractAvailability()` 를 추가한다**

기존 코드 (Task 5가 넣은 `renderCompanySelector` 앞):

```js
        /* ========== 회사 관리 탭 ========== */

        // 사이드바 상단 회사 전환 드롭다운
        function renderCompanySelector() {
```

새 코드:

```js
        /* ========== 회사 관리 탭 ========== */

        // 활성 회사에 일용직 양식이 없으면 다운로드 버튼을 막고 안내문을 띄운다.
        function updateDailyContractAvailability() {
            const btn = document.getElementById('dailyContractBtn');
            const guide = document.getElementById('dailyContractGuide');
            if (!btn || !guide) return;
            const has = !!localStorage.getItem(storageKey('dailyContractXlsx'));
            btn.disabled = !has;
            btn.style.opacity = has ? '1' : '0.5';
            btn.style.cursor = has ? 'pointer' : 'not-allowed';
            guide.style.display = has ? 'none' : '';
        }

        // 사이드바 상단 회사 전환 드롭다운
        function renderCompanySelector() {
```

- [ ] **Step 5: 양식 상태가 바뀌는 4지점에서 버튼 상태를 갱신한다**

기존 코드 (`reloadActiveCompanyData()` 끝):

```js
            renderCompanyTable();
            renderCompanySelector();
        }
```

새 코드:

```js
            renderCompanyTable();
            renderCompanySelector();
            updateDailyContractAvailability();
        }
```

기존 코드 (`handleCompanyXlsxUpload()` 안):

```js
                if (!safeSetItem(companyKey('dailyContractXlsx', editingId), base64)) return;
                updateCompanyXlsxStatus();
                alert('일용직 근로계약서 양식이 저장되었습니다.');
```

새 코드:

```js
                if (!safeSetItem(companyKey('dailyContractXlsx', editingId), base64)) return;
                updateCompanyXlsxStatus();
                updateDailyContractAvailability();
                alert('일용직 근로계약서 양식이 저장되었습니다.');
```

기존 코드 (`removeCompanyXlsx()` 안):

```js
            localStorage.removeItem(companyKey('dailyContractXlsx', editingId));
            updateCompanyXlsxStatus();
            alert('양식이 삭제되었습니다.');
```

새 코드:

```js
            localStorage.removeItem(companyKey('dailyContractXlsx', editingId));
            updateCompanyXlsxStatus();
            updateDailyContractAvailability();
            alert('양식이 삭제되었습니다.');
```

기존 코드 (`DOMContentLoaded` 안):

```js
            resetCompanyForm();
            renderCompanyTable();
            renderCompanySelector();
            initAttendanceTab();
```

새 코드:

```js
            resetCompanyForm();
            renderCompanyTable();
            renderCompanySelector();
            updateDailyContractAvailability();
            initAttendanceTab();
```

- [ ] **Step 6: 다운로드 동작을 수동 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤:

1. 드롭다운을 `테스트상사` (양식 없음) 로 전환 → **일용직 근로계약서** 탭
2. 다운로드 버튼이 흐릿하고(투명도 0.5) 클릭되지 않는지 확인
3. 노란 안내문 `⚠️ 이 회사에 등록된 양식이 없습니다...` 가 보이는지 확인

콘솔 확인:

```js
const btn = document.getElementById('dailyContractBtn');
console.log('disabled:', btn.disabled);                                                  // → true
console.log('안내문 표시:', getComputedStyle(document.getElementById('dailyContractGuide')).display);  // → block
```

4. **회사 관리** 탭 → `테스트상사` 행 `수정` → 일용직 양식 `파일 선택` → 아무 `.txt` 파일 선택 → `.xlsx 확장자 파일만 업로드할 수 있습니다.` alert 확인
5. 같은 자리에서 실제 `.xlsx` 파일 선택 → `일용직 근로계약서 양식이 저장되었습니다.` alert 확인, 상태가 `등록됨 (약 N KB)` 로 바뀌는지 확인
6. **일용직 근로계약서** 탭 → 버튼이 선명해지고 안내문이 사라졌는지 확인 → 클릭 → `근로계약.xlsx` 가 다운로드되는지 확인
7. 다운로드된 파일을 열어 **5단계에서 올린 파일과 같은 내용**인지 확인 (육구이 기본 양식이 아니어야 함)
8. 드롭다운을 `농업회사법인(주)육구이` 로 전환 → 일용직 탭 → 버튼이 활성 상태이고 다운로드 시 기존 육구이 양식이 나오는지 확인

콘솔 확인:

```js
console.log('default 양식 길이:', localStorage.getItem('dailyContractXlsx_default').length);  // → 49008
```

- [ ] **Step 7: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 일용직 xlsx 다운로드를 회사별 업로드 양식 기준으로 전환

xlsx 내부 텍스트를 코드로 치환할 수 없으므로 회사마다 양식을 올려
쓰게 한다. 양식이 없는 회사에서는 버튼을 막고 안내한다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 8: 백업/복원을 활성 회사 기준으로 확장

**Files:**
- Modify: `index.html` — `downloadBackup()`, `handleRestoreFile()` (Task 2에서 미뤄 둔 9개 localStorage 호출 포함)

- [ ] **Step 1: 현재 백업이 flat 키를 읽고 있음을 확인한다 (실패 확인)**

브라우저에서 드롭다운을 `테스트상사` 로 전환한 뒤 콘솔에 붙여넣는다:

```js
localStorage.setItem('employees', JSON.stringify([{id:1,name:'FLAT직원',contractSalary:1,data:{},salaryHistory:[]}]));
// downloadBackup()이 무엇을 읽는지만 확인 (다운로드는 하지 않는다)
console.log('백업이 읽는 값:', JSON.parse(localStorage.getItem('employees') || '[]').map(e => e.name));
console.log('활성 회사가 가진 값:', employees.map(e => e.name));
```

기대 결과 (불일치 = 버그):
```
백업이 읽는 값: ["FLAT직원"]
활성 회사가 가진 값: []
```

이어서 **데이터 관리** 탭 → `데이터 다운로드` 클릭 → 파일명이 `급여계산기_백업_20260804.json` 처럼 **회사명 없이** 저장되고, JSON 안에 `companyProfile` / `dailyContractXlsx` 필드가 **없는지** 확인한다.

- [ ] **Step 2: `downloadBackup()` 을 활성 회사 기준으로 바꾼다**

기존 코드:

```js
        function downloadBackup() {
            const backupData = {
                version: '1.0',
                exportDate: new Date().toISOString(),
                employees: JSON.parse(localStorage.getItem('employees') || '[]'),
                attendanceData: JSON.parse(localStorage.getItem('attendanceData') || '[]'),
                stampImage: localStorage.getItem('stampImage') || '',
                customMemo: localStorage.getItem('customMemo') || ''
            };

            const jsonString = JSON.stringify(backupData, null, 2);
            const blob = new Blob([jsonString], { type: 'application/json' });
            const url = URL.createObjectURL(blob);

            const today = new Date();
            const dateStr = `${today.getFullYear()}${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}`;
            const filename = `급여계산기_백업_${dateStr}.json`;
```

새 코드:

```js
        function downloadBackup() {
            const company = getActiveCompany();
            const backupData = {
                version: '2.0',
                exportDate: new Date().toISOString(),
                companyProfile: {
                    id: company.id,
                    name: company.name || '',
                    address: company.address || '',
                    ceo: company.ceo || '',
                    phone: company.phone || '',
                    bizNo: company.bizNo || ''
                },
                employees: JSON.parse(localStorage.getItem(storageKey('employees')) || '[]'),
                attendanceData: JSON.parse(localStorage.getItem(storageKey('attendanceData')) || '[]'),
                stampImage: localStorage.getItem(storageKey('stampImage')) || '',
                customMemo: localStorage.getItem(storageKey('customMemo')) || '',
                dailyContractXlsx: localStorage.getItem(storageKey('dailyContractXlsx')) || ''
            };

            const jsonString = JSON.stringify(backupData, null, 2);
            const blob = new Blob([jsonString], { type: 'application/json' });
            const url = URL.createObjectURL(blob);

            const today = new Date();
            const dateStr = `${today.getFullYear()}${String(today.getMonth() + 1).padStart(2, '0')}${String(today.getDate()).padStart(2, '0')}`;
            // 파일명에 쓸 수 없는 문자를 밑줄로 치환
            const safeCompanyName = (company.name || '회사').replace(/[\\/:*?"<>|]/g, '_');
            const filename = `급여계산기_백업_${safeCompanyName}_${dateStr}.json`;
```

- [ ] **Step 3: `handleRestoreFile()` 을 활성 회사 네임스페이스로 복원하게 바꾼다**

기존 코드:

```js
                    const employeeCount = backupData.employees ? backupData.employees.length : 0;
                    const attendanceCount = backupData.attendanceData ? backupData.attendanceData.length : 0;
                    const hasStamp = backupData.stampImage ? '있음' : '없음';
                    const exportDate = backupData.exportDate ? new Date(backupData.exportDate).toLocaleString('ko-KR') : '알 수 없음';

                    const confirmMsg = `다음 데이터를 복원하시겠습니까?\n\n` +
                        `📅 백업 날짜: ${exportDate}\n` +
                        `👥 직원 수: ${employeeCount}명\n` +
                        `📋 근태 기록: ${attendanceCount}건\n` +
                        `🔖 도장 이미지: ${hasStamp}\n\n` +
                        `⚠️ 현재 데이터가 모두 덮어씌워집니다!`;

                    if (!confirm(confirmMsg)) {
                        event.target.value = '';
                        return;
                    }

                    // 데이터 복원
                    if (backupData.employees) {
                        localStorage.setItem('employees', JSON.stringify(backupData.employees));
                        employees = backupData.employees;
                    }
                    if (backupData.attendanceData) {
                        localStorage.setItem('attendanceData', JSON.stringify(backupData.attendanceData));
                        attendanceData = backupData.attendanceData;
                    }
                    if (backupData.stampImage !== undefined) {
                        if (backupData.stampImage) {
                            localStorage.setItem('stampImage', backupData.stampImage);
                            stampImageData = backupData.stampImage;
                        } else {
                            localStorage.removeItem('stampImage');
                            stampImageData = '';
                        }
                    }
                    if (backupData.customMemo !== undefined) {
                        localStorage.setItem('customMemo', backupData.customMemo);
                    }

                    updateDataStatus();
                    updateCompanyStampPreview();
                    alert('데이터가 성공적으로 복원되었습니다!');
```

새 코드:

```js
                    const employeeCount = backupData.employees ? backupData.employees.length : 0;
                    const attendanceCount = backupData.attendanceData ? backupData.attendanceData.length : 0;
                    const hasStamp = backupData.stampImage ? '있음' : '없음';
                    const hasXlsx = backupData.dailyContractXlsx ? '있음' : '없음';
                    const exportDate = backupData.exportDate ? new Date(backupData.exportDate).toLocaleString('ko-KR') : '알 수 없음';
                    const backupCompanyName = backupData.companyProfile ? (backupData.companyProfile.name || '(이름 없음)') : '(회사 정보 없음)';
                    const activeCompany = getActiveCompany();

                    const confirmMsg = `다음 데이터를 복원하시겠습니까?\n\n` +
                        `📅 백업 날짜: ${exportDate}\n` +
                        `🏢 백업된 회사: ${backupCompanyName}\n` +
                        `👥 직원 수: ${employeeCount}명\n` +
                        `📋 근태 기록: ${attendanceCount}건\n` +
                        `🔖 도장 이미지: ${hasStamp}\n` +
                        `📄 일용직 양식: ${hasXlsx}\n\n` +
                        `⚠️ 현재 활성 회사 '${activeCompany.name}'의 데이터가 모두 덮어씌워집니다!\n(다른 회사 데이터는 영향받지 않습니다)`;

                    if (!confirm(confirmMsg)) {
                        event.target.value = '';
                        return;
                    }

                    // 활성 회사 네임스페이스로만 복원한다.
                    if (backupData.employees) {
                        safeSetItem(storageKey('employees'), JSON.stringify(backupData.employees));
                    }
                    if (backupData.attendanceData) {
                        safeSetItem(storageKey('attendanceData'), JSON.stringify(backupData.attendanceData));
                    }
                    if (backupData.stampImage !== undefined) {
                        if (backupData.stampImage) safeSetItem(storageKey('stampImage'), backupData.stampImage);
                        else localStorage.removeItem(storageKey('stampImage'));
                    }
                    if (backupData.customMemo !== undefined) {
                        safeSetItem(storageKey('customMemo'), backupData.customMemo);
                    }
                    if (backupData.dailyContractXlsx !== undefined) {
                        if (backupData.dailyContractXlsx) safeSetItem(storageKey('dailyContractXlsx'), backupData.dailyContractXlsx);
                        else localStorage.removeItem(storageKey('dailyContractXlsx'));
                    }
                    // 회사 프로필은 활성 회사 id를 유지한 채 내용만 덮어쓴다.
                    if (backupData.companyProfile) {
                        updateCompany(getActiveCompanyId(), {
                            name: backupData.companyProfile.name || activeCompany.name || '',
                            address: backupData.companyProfile.address || '',
                            ceo: backupData.companyProfile.ceo || '',
                            phone: backupData.companyProfile.phone || '',
                            bizNo: backupData.companyProfile.bizNo || ''
                        });
                    }

                    reloadActiveCompanyData();
                    resetCompanyForm();
                    alert('데이터가 성공적으로 복원되었습니다!');
```

- [ ] **Step 4: 백업/복원을 수동 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤:

1. 드롭다운을 `농업회사법인(주)육구이` 로 전환
2. **급여 계산** 탭 → 이름 `육구이직원`, 계약월급 `3000000` → `급여 계산하기` → `직원 정보 저장`
3. **데이터 관리** 탭 → `데이터 다운로드` → 파일명이 `급여계산기_백업_농업회사법인(주)육구이_20260804.json` 형태인지 확인
4. 다운로드된 JSON을 텍스트 편집기로 열어 아래를 확인:
   - `"version": "2.0"`
   - `"companyProfile"` 안에 `id`/`name`/`address`/`ceo`/`phone`/`bizNo` 6개 필드
   - `"dailyContractXlsx"` 필드에 긴 base64 문자열
   - `"employees"` 안에 `육구이직원`
5. 드롭다운을 `테스트상사` 로 전환 → **데이터 관리** 탭 → `데이터 업로드 (복원)` → 4단계 파일 선택
6. confirm 창에 `🏢 백업된 회사: 농업회사법인(주)육구이` 와 `⚠️ 현재 활성 회사 '테스트상사'의 데이터가 모두 덮어씌워집니다!` 가 보이는지 확인 → `확인`
7. 복원 완료 후 사이드바 드롭다운의 두 번째 항목 이름이 `농업회사법인(주)육구이` 로 바뀌었는지 확인 (프로필이 덮어써짐 — 의도된 동작)
8. **직원 관리** 탭에 `육구이직원` 이 보이는지 확인

콘솔 확인:

```js
const list = getCompanies();
console.log('회사 수(변함없음):', list.length);                                 // → 2
console.log('활성 회사 id 유지:', getActiveCompanyId() !== 'default');          // → true
console.log('복원된 직원:', employees.map(e => e.name));                        // → ["육구이직원"]
console.log('원본 회사 데이터 무사:', JSON.parse(localStorage.getItem('employees_default')).map(e => e.name));  // → ["육구이직원"]
console.log('복원된 회사 양식 존재:', !!localStorage.getItem(storageKey('dailyContractXlsx')));  // → true
```

- [ ] **Step 5: 복원 후 정리**

테스트로 이름이 겹친 두 번째 회사를 원래대로 되돌린다:

1. **회사 관리** 탭 → 두 번째 행 `수정` → 상호명을 `테스트상사` 로 되돌리고 `저장`

- [ ] **Step 6: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "feat: 백업/복원을 활성 회사 기준으로 확장

백업 JSON에 회사 프로필과 일용직 양식을 포함시키고 파일명에 회사명을
넣는다. 복원은 활성 회사 네임스페이스에만 반영해 다른 회사 데이터를
건드리지 않는다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 9: 엣지 케이스 3종

**Files:**
- Modify: `index.html` — `deleteCompany()` (마지막 회사 삭제 방지 + 활성 회사 자동 전환), `generateContract()` (필수 프로필 검증)

> 나머지 엣지 케이스는 이미 처리되어 있다: `.xlsx` 확장자 검증은 Task 4의 `handleCompanyXlsxUpload()`, localStorage 용량 초과 안내는 Task 1의 `safeSetItem()`.

- [ ] **Step 1: 세 가지 엣지 케이스가 현재 뚫려 있음을 확인한다 (실패 확인)**

콘솔에 붙여넣는다:

```js
// (A) 마지막 회사 삭제 방지가 없다 — 회사를 0개로 만들 수 있는지 확인
console.log('현재 회사 수:', getCompanies().length);
console.log('deleteCompany 소스에 최소1개 가드 있음?:', deleteCompany.toString().includes('최소 1개'));  // → false

// (B) 활성 회사 삭제 시 자동 전환 없음
console.log('deleteCompany 소스에 activeCompanyId 재설정 있음?:', deleteCompany.toString().includes("setItem('activeCompanyId'"));  // → false

// (C) 필수 프로필 없이도 계약서가 생성된다
console.log('generateContract 소스에 필수필드 검증 있음?:', generateContract.toString().includes('사업자등록번호를'));  // → false
```

기대 결과: 세 줄 모두 `false`.

(C)를 실제로 재현하려면:

```js
const anyId = getCompanies().find(c => c.id !== 'default').id;
updateCompany(anyId, { name: '', address: '', ceo: '', phone: '', bizNo: '' });
switchCompany(anyId);
```
그 뒤 **급여 계산** 탭에서 이름/월급 입력 → `급여 계산하기` → `근로계약서 작성` → `계약서 생성` → **빈 회사명으로 계약서가 그대로 만들어진다** (버그 확인).

- [ ] **Step 2: `deleteCompany()` 에 가드와 자동 전환을 넣는다**

기존 코드:

```js
        function deleteCompany(id) {
            const list = getCompanies();
            const target = list.find(function(c) { return c.id === id; });
            if (!target) return false;
            if (!confirm('\'' + target.name + '\' 회사를 삭제하시겠습니까?\n해당 회사의 직원/근태/도장/메모/일용직 양식이 모두 삭제됩니다.')) return false;

            const remaining = list.filter(function(c) { return c.id !== id; });
            if (!saveCompanies(remaining)) return false;

            ['employees', 'attendanceData', 'stampImage', 'customMemo', 'dailyContractXlsx'].forEach(function(name) {
                localStorage.removeItem(companyKey(name, id));
            });

            reloadActiveCompanyData();
            alert('\'' + target.name + '\' 회사가 삭제되었습니다.');
            return true;
        }
```

새 코드:

```js
        function deleteCompany(id) {
            const list = getCompanies();
            // 회사가 0개가 되면 활성 회사도 데이터 네임스페이스도 없어지므로 최소 1개는 유지한다.
            if (list.length <= 1) {
                alert('회사는 최소 1개 이상 유지해야 합니다.\n마지막 남은 회사는 삭제할 수 없습니다.');
                return false;
            }
            const target = list.find(function(c) { return c.id === id; });
            if (!target) return false;
            if (!confirm('\'' + target.name + '\' 회사를 삭제하시겠습니까?\n해당 회사의 직원/근태/도장/메모/일용직 양식이 모두 삭제됩니다.')) return false;

            const remaining = list.filter(function(c) { return c.id !== id; });
            if (!saveCompanies(remaining)) return false;

            ['employees', 'attendanceData', 'stampImage', 'customMemo', 'dailyContractXlsx'].forEach(function(name) {
                localStorage.removeItem(companyKey(name, id));
            });

            // 활성 회사를 지운 경우 getActiveCompanyId()가 남은 첫 회사를 돌려주므로 그 값으로 정규화한다.
            localStorage.setItem('activeCompanyId', getActiveCompanyId());

            reloadActiveCompanyData();
            resetCompanyForm();
            alert('\'' + target.name + '\' 회사가 삭제되었습니다.');
            return true;
        }
```

- [ ] **Step 3: `generateContract()` 에 필수 프로필 검증을 넣는다**

기존 코드:

```js
        function generateContract() {
            if (!currentCalculation) { alert('먼저 급여 계산을 해주세요.'); return; }
            const company = getActiveCompany();
            const companyName = escapeHtml(company.name || '');
```

새 코드:

```js
        function generateContract() {
            if (!currentCalculation) { alert('먼저 급여 계산을 해주세요.'); return; }
            const company = getActiveCompany();
            if (!company.name || !company.bizNo) {
                alert('회사 정보가 완전하지 않아 근로계약서를 만들 수 없습니다.\n[회사 관리] 탭에서 상호명과 사업자등록번호를 먼저 입력해주세요.');
                return;
            }
            const companyName = escapeHtml(company.name || '');
```

- [ ] **Step 4: 엣지 케이스를 검증한다 (통과 확인)**

브라우저를 새로고침한 뒤 순서대로 진행한다.

**(C) 필수 프로필 검증**

1. 사이드바 드롭다운에서 Step 1에서 비워 둔 회사(이름이 `(이름 없음)`) 를 선택
2. **급여 계산** 탭 → 이름 `엣지테스트`, 계약월급 `2000000` → `급여 계산하기`
3. `근로계약서 작성` → `계약서 생성` → `회사 정보가 완전하지 않아 근로계약서를 만들 수 없습니다...` alert 확인
4. 미리보기 영역이 비어 있는지 확인:
   ```js
   console.log('미리보기 비어있음:', document.getElementById('contractPreviewArea').innerHTML === '');  // → true
   ```
5. **회사 관리** 탭 → 해당 회사 `수정` → 상호명 `테스트상사`, 사업자등록번호 `111-22-33333` 입력 → `저장`
6. 2~3단계 반복 → 이번엔 계약서가 정상 생성되는지 확인

**(B) 활성 회사 삭제 시 자동 전환**

7. 사이드바 드롭다운에서 `테스트상사` 가 선택된 상태인지 확인
8. **회사 관리** 탭 → `테스트상사` 행의 `삭제` → confirm `확인`
9. 삭제 후 사이드바 드롭다운이 자동으로 `농업회사법인(주)육구이` 로 바뀌었는지 확인
10. **직원 관리** 탭에 육구이 직원이 보이는지 확인

콘솔 확인:

```js
console.log('회사 수:', getCompanies().length);              // → 1
console.log('활성 id:', getActiveCompanyId());                // → default
console.log('활성 회사명:', getActiveCompany().name);          // → 농업회사법인(주)육구이
```

**(A) 마지막 회사 삭제 방지**

11. **회사 관리** 탭 → 남은 유일한 회사의 `삭제` 클릭
12. `회사는 최소 1개 이상 유지해야 합니다.\n마지막 남은 회사는 삭제할 수 없습니다.` alert 확인 (confirm 창은 뜨지 않아야 한다)
13. 목록에 회사가 그대로 1개 남아 있는지 확인

콘솔 확인:

```js
console.log('회사 수(삭제 차단됨):', getCompanies().length);   // → 1
```

- [ ] **Step 5: 커밋**

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git add index.html
git commit -m "fix: 회사 삭제/계약서 생성 엣지 케이스 방어

회사가 0개가 되면 활성 회사도 데이터 네임스페이스도 사라지므로 마지막
회사 삭제를 막는다. 활성 회사를 지우면 남은 회사로 자동 전환하고,
상호명·사업자등록번호가 비면 계약서 생성을 막는다.

Co-Authored-By: Claude Code (Sonnet 4.6) <noreply@anthropic.com>"
```

---

## Task 10: 전체 수동 회귀 테스트

**Files:**
- Modify: 없음 (검증 전용 Task). 결함이 발견되면 해당 Task로 돌아가 수정한 뒤 이 Task를 처음부터 다시 수행한다.

**사전 준비:** 브라우저 devtools 콘솔에서 아래를 실행해 완전히 깨끗한 상태에서 시작한다. 실제 사용 중인 데이터가 있는 브라우저라면 먼저 **데이터 관리 → 데이터 다운로드**로 백업받아 둔다.

```js
localStorage.clear();
// 마이그레이션 대상이 될 '기존 육구이 데이터'를 인위적으로 만든다
localStorage.setItem('employees', JSON.stringify([
  { id: 1001, name: '기존직원A', contractSalary: 3000000, data: { name:'기존직원A', contractSalary:3000000, startTime:'08:00', endTime:'17:00', breakTime:1, monthlyOffDays:8, mealAllowance:200000, vehicleAllowance:0, childcareAllowance:0, researchAllowance:0, dailyMealCost:8000, mealsPerDay:1 }, salaryHistory: [{ date:'2025-01-02', oldSalary:0, newSalary:3000000 }], createdAt: '2025-01-02' }
]));
localStorage.setItem('attendanceData', JSON.stringify([
  { id: 1, date: '2026-08-03', employeeId: 1001, type: 'vacation', customReason: '' }
]));
localStorage.setItem('customMemo', '기존 메모입니다');
location.reload();
```

- [ ] **Step 1: 마이그레이션 회귀 (설계서 테스트 1번)**

1. 페이지가 로드되면 사이드바 드롭다운에 `농업회사법인(주)육구이` 가 선택돼 있는지 확인
2. **직원 관리** 탭 → `기존직원A` 가 재직 직원 목록에 있는지 확인
3. **근태 관리** 탭 → 2026년 8월로 이동 → 3일 칸에 `기존직원A(연차)` 표시가 있는지 확인
4. **참고사항** 탭 → 메모 textarea에 `기존 메모입니다` 가 들어 있는지 확인
5. **일용직 근로계약서** 탭 → 버튼이 활성 상태이고 안내문이 숨겨져 있는지 확인

콘솔 확인:

```js
console.log('companies:', JSON.parse(localStorage.getItem('companies')));
console.log('activeCompanyId:', localStorage.getItem('activeCompanyId'));   // → default
console.log('직원:', employees.map(e => e.name));                            // → ["기존직원A"]
console.log('근태:', attendanceData.length);                                 // → 1
console.log('flat 키 보존:', localStorage.getItem('employees') !== null);     // → true
console.log('양식 시드:', localStorage.getItem('dailyContractXlsx_default').length);  // → 49008
```

- [ ] **Step 2: 새 회사 추가 (설계서 테스트 2번)**

1. **회사 관리** 탭 → `새 회사 입력` → 아래 값 입력 후 `저장`
   - 상호명: `주식회사 두번째`
   - 사업자등록번호: `222-33-44444`
   - 대표자: `이영희`
   - 전화: `02-999-8888`
   - 소재지: `서울시 마포구 월드컵북로 100`
2. 추가 alert 확인 → 목록에 2번째 행이 생기고 폼 제목이 `회사 수정: 주식회사 두번째` 로 바뀌는지 확인
3. 도장 `이미지 선택` → 임의의 PNG 업로드 → `도장 이미지가 저장되었습니다.` 확인 → 미리보기에 이미지가 뜨는지 확인
4. 일용직 양식 `파일 선택` → 임의의 `.xlsx` 업로드 → `등록됨 (약 N KB)` 로 바뀌는지 확인

콘솔 확인:

```js
const c2 = getCompanies().find(c => c.id !== 'default');
console.log('두번째 회사:', c2);
console.log('도장 저장됨:', !!localStorage.getItem('stampImage_' + c2.id));           // → true
console.log('양식 저장됨:', !!localStorage.getItem('dailyContractXlsx_' + c2.id));    // → true
```

- [ ] **Step 3: 회사 전환 시 데이터 분리 (설계서 테스트 3번)**

1. 사이드바 드롭다운을 `주식회사 두번째` 로 변경
2. **직원 관리** 탭 → `재직 직원이 없습니다.` 인지 확인
3. **근태 관리** 탭 → 2026년 8월 3일 칸에 아무 표시도 없는지 확인
4. **참고사항** 탭 → 메모 textarea가 비어 있는지 확인

콘솔 확인:

```js
console.log('직원:', employees.length);          // → 0
console.log('근태:', attendanceData.length);      // → 0
console.log('메모:', document.getElementById('customMemo').value);  // → (빈 문자열)
```

- [ ] **Step 4: 회사 간 데이터가 섞이지 않는지 (설계서 테스트 4번)**

1. `주식회사 두번째` 상태에서 **급여 계산** 탭 → 이름 `두번째직원`, 계약월급 `2800000` → `급여 계산하기` → `직원 정보 저장`
2. **직원 관리** 탭 → `두번째직원` 만 있는지 확인
3. 드롭다운을 `농업회사법인(주)육구이` 로 변경
4. **직원 관리** 탭 → `기존직원A` 만 있고 `두번째직원` 은 없는지 확인
5. **참고사항** 탭 → 메모가 `기존 메모입니다` 로 되돌아오는지 확인
6. 다시 `주식회사 두번째` 로 전환 → **직원 관리** 탭에 `두번째직원` 이 그대로인지 확인

콘솔 확인:

```js
const ids = getCompanies().map(c => c.id);
console.log('육구이 직원:', JSON.parse(localStorage.getItem('employees_default')).map(e => e.name));
console.log('두번째 직원:', JSON.parse(localStorage.getItem('employees_' + ids.find(i => i !== 'default'))).map(e => e.name));
```

기대 결과:
```
육구이 직원: ["기존직원A"]
두번째 직원: ["두번째직원"]
```

- [ ] **Step 5: 새 회사에서 근로계약서 생성 (설계서 테스트 5번)**

1. 활성 회사가 `주식회사 두번째` 인 상태에서 **급여 계산** 탭
2. 이름 `두번째직원`, 계약월급 `2800000` → `급여 계산하기`
3. `근로계약서 작성` → 계약 시작일 오늘 → `정규직 (기간의 정함이 없음)` 체크 → `계약서 생성`
4. 미리보기 "갑" 표에 아래 값이 보이는지 눈으로 확인:
   - 사업장 명칭: `주식회사 두번째`
   - 전화: `02-999-8888`
   - 소재지: `서울시 마포구 월드컵북로 100`
   - 대표: `이영희`
   - 사업자등록번호: `222-33-44444`
5. 맨 아래 서명란에도 같은 값 + Step 2에서 올린 도장 이미지가 보이는지 확인

콘솔 확인:

```js
const html = document.getElementById('contractPreviewArea').innerHTML;
['주식회사 두번째', '02-999-8888', '서울시 마포구 월드컵북로 100', '이영희', '222-33-44444'].forEach(function(s) {
  console.log(s, '→', html.includes(s));
});
console.log('육구이 잔존:', html.includes('농업회사법인㈜육구이'));   // → false
console.log('도장 삽입:', html.includes('<img src="data:image'));    // → true
```

- [ ] **Step 6: 회사별 일용직 xlsx 다운로드 (설계서 테스트 6번)**

1. 활성 회사 `주식회사 두번째` → **일용직 근로계약서** 탭 → 버튼이 활성 상태인지 확인 → 클릭 → 다운로드된 `근로계약.xlsx` 가 **Step 2에서 올린 파일과 같은 내용**인지 확인
2. **회사 관리** 탭 → `주식회사 두번째` `수정` → 일용직 양식 `삭제` → confirm `확인`
3. **일용직 근로계약서** 탭 → 버튼이 흐려지고 노란 안내문이 보이는지 확인 → 클릭해도 아무 일도 없는지 확인
4. 드롭다운을 `농업회사법인(주)육구이` 로 전환 → 일용직 탭 → 버튼 활성 확인 → 다운로드 시 **원래 내장돼 있던 육구이 양식**이 나오는지 확인

콘솔 확인:

```js
console.log('버튼 disabled(육구이):', document.getElementById('dailyContractBtn').disabled);   // → false
```

- [ ] **Step 7: 회사별 백업/복원 (설계서 테스트 7번)**

1. 활성 회사 `농업회사법인(주)육구이` → **데이터 관리** 탭 → `데이터 다운로드` → 파일명 `급여계산기_백업_농업회사법인(주)육구이_YYYYMMDD.json` 확인 (이 파일을 **파일A** 라 한다)
2. 드롭다운을 `주식회사 두번째` 로 전환 → `데이터 다운로드` → 파일명에 `주식회사 두번째` 가 들어가는지 확인 (**파일B**)
3. `주식회사 두번째` 활성 상태에서 `데이터 업로드 (복원)` → **파일B** 선택 → confirm 내용 확인 → `확인`
4. 복원 후 **직원 관리** 탭에 `두번째직원` 이 그대로인지 확인
5. 드롭다운을 `농업회사법인(주)육구이` 로 전환 → **직원 관리** 탭에 `기존직원A` 가 **영향 없이** 그대로인지 확인

콘솔 확인:

```js
const ids2 = getCompanies().map(c => c.id);
console.log('육구이 직원(불변):', JSON.parse(localStorage.getItem('employees_default')).map(e => e.name));  // → ["기존직원A"]
console.log('두번째 직원(복원됨):', JSON.parse(localStorage.getItem('employees_' + ids2.find(i => i !== 'default'))).map(e => e.name));  // → ["두번째직원"]
```

- [ ] **Step 8: 회사 삭제 시나리오 (설계서 테스트 8번)**

1. 드롭다운을 `주식회사 두번째` 로 전환 (활성 회사를 삭제하는 상황 만들기)
2. **회사 관리** 탭 → `주식회사 두번째` 행 `삭제` → confirm `확인`
3. 드롭다운이 자동으로 `농업회사법인(주)육구이` 로 바뀌는지 확인
4. **직원 관리** 탭에 `기존직원A` 가 보이는지 확인
5. **회사 관리** 탭 → 남은 육구이 행 `삭제` 클릭 → `회사는 최소 1개 이상 유지해야 합니다.` alert 확인 (confirm 창 미표시)
6. 목록에 회사가 1개 그대로 남아 있는지 확인

콘솔 확인:

```js
console.log('회사 수:', getCompanies().length);                    // → 1
console.log('활성 id:', getActiveCompanyId());                      // → default
// 삭제된 회사의 네임스페이스 키가 남아 있지 않은지 확인 (마이그레이션 전 flat 키는 '_'가 없어 걸리지 않는다)
console.log('잔존 키:', Object.keys(localStorage).filter(k => k.includes('_') && !k.endsWith('_default')));  // → []
```

- [ ] **Step 9: 인쇄(PDF 출력) 회귀 확인**

1. **급여 계산** 탭 → 이름 `기존직원A`, 계약월급 `3000000` → `급여 계산하기` → `근로계약서 작성` → `계약서 생성`
2. 미리보기 하단 `PDF 출력 (인쇄)` 클릭 → 인쇄 미리보기에서 사이드바/헤더가 숨겨지고 계약서만 나오는지 확인 (기존 `@media print` 동작 유지)
3. 인쇄 취소

- [ ] **Step 10: 콘솔 에러 확인**

devtools Console 탭을 열고 다음을 순서대로 클릭하며 **빨간 에러가 하나도 없는지** 확인한다:

급여 계산 → 직원 관리 → 근태 관리 → 일용직 근로계약서 → 참고사항 → 회사 관리 → 데이터 관리

`[마이그레이션]` / `[연차수당]` 로 시작하는 회색 `console.log` 는 정상이다.

- [ ] **Step 11: 커밋 (문서만 — 코드 변경이 없다면 생략)**

Task 10에서 코드 수정이 발생했다면 해당 Task 번호를 언급해 커밋한다. 수정이 없었다면 커밋하지 않는다.

```bash
cd "C:/Users/sdc32/Desktop/.claude/692manager-hue/salary-calculator"
git status --short
```

기대 결과: 변경 사항 없음 (`git status --short` 출력이 비어 있음).

---

## 완료 후 확인 목록

- [ ] `grep -n "localStorage.getItem('employees')\|localStorage.setItem('employees'\|localStorage.getItem('attendanceData')\|localStorage.getItem('stampImage')\|localStorage.getItem('customMemo')" index.html` → 출력 없음
- [ ] `grep -n "농업회사법인㈜육구이" index.html` → 출력 없음 (`DEFAULT_COMPANY` 는 `(주)` 표기라 걸리지 않는다)
- [ ] `git log --oneline -9` 로 Task 1~9의 커밋 9개가 순서대로 있는지 확인
