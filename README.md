# Meta Archive

Instagram 및 Facebook 계정 삭제 전 공식 JSON 반출본과 로컬 Chrome(CDP) 수집본을 결합해 무결성 검증 후 TrueNAS SCALE에 영구 보관·열람하기 위한 개인 아카이브 프로젝트입니다.

전체 아키텍처와 초기 설계 배경은 [implementation_plan.md](implementation_plan.md)를 참고하세요.

---

## 프로젝트 구조 (`pipeline/` ↔ `viewer/` 역할 분리)

- **`pipeline/` (`meta_archive_pipeline`) — Windows PC 전용 수집·검증·빌드·증분 동기화 CLI**
  - 공식 ZIP 안전 병합 해제(`extract`), Mojibake 복구, Chrome CDP 수집(`collect-ig`, `collect-fb`), Facebook 아바타·공유 링크 OG 썸네일 보강(`enrich-fb`), 무결성 검증 게이트(`verify`), 다단계 매칭 병합·XMP 사이드카·`archive.sqlite`·`manifest.sha256` 빌드(`build`), 공식 재내보내기 없는 증분 점검·빈틈 복구(`sync`)를 제공합니다.
- **`viewer/` (`meta_archive_viewer`) — TrueNAS SCALE 배포 전용 읽기 전용 웹 뷰어**
  - 초경량 **Python FastAPI + Zero-Build ES Module JS/CSS** 기반 100% 오프라인 SPA(Pretendard Variable 폰트 번들, `Dockerfile` + TrueNAS Custom App `compose.yaml` 포함)입니다.
  - `ARCHIVE_DIR`을 읽기 전용(`:ro`)으로 마운트해 **Memories · Instagram · Facebook · Messages · Search** 5개 뷰, 인물 교류 드로어(Person Drawer), 라이트박스, HTTP `Range` 영상 스트리밍을 제공합니다.
- **`workspace_data/` *(Git 제외)*:** 로컬 작업 데이터(`chrome-profile/`, `official-raw/`, `collected/`, `archive/`, `archive_backups/`, `sync-staging/`) 저장 경로.

---

## 표준 아카이브 출력 구조 (`workspace_data/archive/`)

`build` 또는 `sync --apply`가 완료되면 TrueNAS로 그대로 옮길 수 있는 자기완결형(self-contained) 아카이브가 생성됩니다.

```text
archive/
├── archive.sqlite                # 읽기 전용 SQLite 인덱스 (schema v1, FTS5 trigram + NFC, journal_mode=DELETE)
├── manifest.sha256               # archive/ 내 모든 파일의 SHA-256 체크섬 매니페스트
├── data/
│   ├── profiles.json             # Instagram / Facebook 프로필 메타데이터
│   ├── posts.json                # 게시물·댓글·좋아요/반응·공유 링크 카드
│   ├── stories.json              # 스토리 및 하이라이트
│   ├── connections.json          # 팔로워·팔로잉·친구 관계
│   ├── messages.json             # Instagram DM 및 Facebook Messenger(E2EE 포함) 대화 스레드
│   └── activities.json           # 내 댓글·저장 항목·리포스트 등 활동 기록
├── media/
│   ├── instagram/<category>/     # 원본 무손실 미디어 + .xmp 사이드카 (mtime 동기화)
│   └── facebook/<category>/
└── reports/
    └── ambiguous_matches.json    # 자동 병합을 보류한 모호 매칭 검토 목록
```

---

## 사전 요구 사항

- **데스크탑 (`pipeline/` 실행):**
  - [`uv`](https://docs.astral.sh/uv/) (Python 3.12+ 자동 관리)
  - 로컬 **Google Chrome** (기본 경로 `C:\Program Files\Google\Chrome\Application\chrome.exe`, `--chrome-path`로 변경 가능)
  - *참고:* 수집기는 실행 중인 로컬 Chrome에 CDP(`127.0.0.1:9222`)로 연결하므로 별도의 `playwright install`을 실행할 필요가 없습니다. DASH 오디오/비디오 병합에는 `imageio-ffmpeg`가 자동 포함됩니다.
- **TrueNAS SCALE (`viewer/` 배포):**
  - Docker Compose 기반 Custom App YAML 빌드 지원

---

## `meta-archive` CLI 사용법 가이드 (Windows PowerShell 기준)

모든 CLI 명령은 저장소 루트에서 `uv --directory pipeline run meta-archive ...` 형태로 실행합니다.

### 0. 설치 및 동작 확인

```powershell
# pipeline 및 viewer 의존성 동기화
uv --directory pipeline sync --all-extras
uv --directory viewer sync --all-extras

# CLI 버전 및 서브커맨드 도움말 확인
uv --directory pipeline run meta-archive --help
uv --directory pipeline run meta-archive version

# 특정 명령 옵션 확인 (예: collect-ig, sync)
uv --directory pipeline run meta-archive collect-ig --help
uv --directory pipeline run meta-archive sync --help

# 단위 테스트 실행
uv --directory pipeline run pytest -v
uv --directory viewer run pytest -v
```

### 1. 공식 Meta ZIP 안전 병합 해제 (`extract`)

Meta 공식 반출본의 `...-1.zip`, `...-2.zip` 파일은 분할 압축이 아니라 같은 폴더 구조를 공유하는 독립 ZIP이므로, Windows 탐색기 대신 `extract` 명령(장경로 `\\?\` 및 해시 충돌 보존 지원)으로 한 폴더에 병합 해제합니다. (이미 수동 해제한 폴더가 있다면 이 단계는 건너뛰고 이후 단계에서 해당 경로를 `--ig-official` 등에 바로 지정하면 됩니다.)

```powershell
uv --directory pipeline run meta-archive extract `
  --zip "C:\path\to\instagram-export-1.zip" `
  --zip "C:\path\to\instagram-export-2.zip" `
  --dest "workspace_data\official-raw\instagram"

uv --directory pipeline run meta-archive extract `
  --zip "C:\path\to\facebook-export-1.zip" `
  --dest "workspace_data\official-raw\facebook"
```

### 2. 수집용 전용 Chrome 실행 & 수동 로그인 (`launch-chrome`)

계정 비밀번호는 CLI 인자나 설정 파일에 저장하지 않습니다. 전용 Chrome을 띄운 뒤 **사용자가 직접 로그인(2단계 인증 포함)** 합니다.

```powershell
uv --directory pipeline run meta-archive launch-chrome `
  --profile-dir "workspace_data\chrome-profile" `
  --port 9222 `
  --url "https://www.instagram.com/"
```

- 열린 브라우저 창에서 Instagram(필요 시 새 탭에서 Facebook도) 로그인을 완료합니다.
- **보안 주의:** 모든 웹 수집이 끝나면 세션 쿠키가 저장된 `workspace_data\chrome-profile` 폴더를 반드시 삭제하세요.

### 3. Instagram 웹 데이터 수집 (`collect-ig`)

공식 JSON에 빠진 타인 댓글·대댓글·좋아요 명단·하이라이트·릴스·프로필 아바타를 보강합니다. 처음에는 반드시 **`--limit 3` 또는 `--shortcodes`로 소량 스모크 테스트** 후 전체 실행을 권장합니다.

```powershell
# (권장) 1단계 스모크 테스트: 최근 3개 게시물만 수집 확인
uv --directory pipeline run meta-archive collect-ig `
  --username "본인_인스타_아이디" `
  --pass core `
  --limit 3 `
  --output-dir "workspace_data\collected\instagram"

# 특정 shortcode 몇 개만 지정 테스트할 때
uv --directory pipeline run meta-archive collect-ig `
  --username "본인_인스타_아이디" `
  --pass core `
  --shortcodes "ABC1234,DEF5678"

# 2단계 전체 수집 (패스별 순차 실행 권장, 429/체크포인트 시 자동 일시중지)
uv --directory pipeline run meta-archive collect-ig --username "본인_인스타_아이디" --pass core
uv --directory pipeline run meta-archive collect-ig --username "본인_인스타_아이디" --pass likes
uv --directory pipeline run meta-archive collect-ig --username "본인_인스타_아이디" --pass connections
# (선택) 태그된 게시물 / 저장된 게시물
uv --directory pipeline run meta-archive collect-ig --username "본인_인스타_아이디" --pass tagged
uv --directory pipeline run meta-archive collect-ig --username "본인_인스타_아이디" --pass saved
```

- **중단 후 재개:** 수집 도중 멈추거나 429 쿨다운으로 일시 중지되어도 `--output-dir`의 `state.json` 체크포인트 덕분에 **같은 명령을 다시 실행하면 완료된 항목을 자동으로 건너뛰고 이어서 진행**합니다.
- `--no-download-avatars` 옵션을 주면 프로필 아바타 썸네일 다운로드를 생략할 수 있습니다.

### 4. Facebook 웹 데이터 수집 (`collect-fb`) 및 메타데이터 보강 (`enrich-fb`)

열린 Chrome에서 Facebook 로그인이 완료된 상태에서 패스별로 수집합니다. Facebook 게시물 댓글은 2단계 패스(`--pass comments`)로 분리 실행할 수 있습니다.

```powershell
# 스모크 테스트 (게시물 3건)
uv --directory pipeline run meta-archive collect-fb --pass posts --limit 3

# 전체 수집 (타임라인 게시물 → 게시물별 전체 댓글 보강 → 친구 목록 → 사진 앨범)
uv --directory pipeline run meta-archive collect-fb --pass posts
uv --directory pipeline run meta-archive collect-fb --pass comments
uv --directory pipeline run meta-archive collect-fb --pass friends
uv --directory pipeline run meta-archive collect-fb --pass albums
```

- `--no-download-avatars` 옵션으로 친구 아바타 다운로드를 건너뛸 수 있습니다.

수집된 `raw/` 페이로드에서 친구 프로필 사진과 공유 링크/게시물 썸네일을 병렬로 보강하려면 `enrich-fb`를 실행합니다(브라우저 불필요, 기존 파일 자동 건너뜀).

```powershell
# 친구 아바타 + 공유 링크 CDN/외부 OpenGraph(og:image) 썸네일 보강
uv --directory pipeline run meta-archive enrich-fb `
  --collected-dir "workspace_data\collected\facebook" `
  --concurrency 8
```

- `--no-friends`, `--no-links`, `--no-external-og`, `--limit N` 옵션으로 보강 대상을 세밀하게 제어할 수 있습니다.

### 5. 무결성 검증 게이트 (`verify`)

공식 반출본과 웹 수집본의 URI↔파일 누락, 0바이트/손상 이미지·MP4, 무음 손상 영상(`ERROR`)과 연×월 공백·수량 차이·FB E2EE 단절(`WARN`)을 3중 교차 대조합니다. **`ERROR`가 1건이라도 있으면 종료 코드 `1`로 실패**하므로 계정 삭제 전 반드시 `PASS (ERROR=0)`를 확인하세요.

```powershell
uv --directory pipeline run meta-archive verify `
  --ig-official "workspace_data\official-raw\instagram" `
  --fb-official "workspace_data\official-raw\facebook" `
  --ig-collected "workspace_data\collected\instagram" `
  --fb-collected "workspace_data\collected\facebook" `
  --report-out "workspace_data\verify_report.md"
```

- 메신저 보안 저장소 암호화 대화가 있는 경우 `--fb-e2ee "workspace_data\official-raw\fb-e2ee"`를 추가합니다.
- 보유한 입력 경로만 선택적으로 지정할 수 있으며, `--report-out`을 `.json` 확장자로 지정하면 JSON 리포트를 저장합니다.

### 6. 최종 표준 아카이브 빌드 (`build`)

Mojibake 복구 → 다단계 `dHash`/캡션/시간 매칭 병합 → 원본 미디어 무손실 복사(위장 `.avif`→`.jpg` 및 무확장자 매직바이트 확장자 정규화, SHA-256 충돌 회피 포함) + `.xmp` 타임존 사이드카 + `mtime` 동기화 → JSON 6종(`profiles`, `posts`, `stories`, `connections`, `messages`, `activities`) 및 읽기 전용 `archive.sqlite`(`FTS5 trigram` + Unicode NFC + `PRAGMA journal_mode=DELETE` + `VACUUM`) → `manifest.sha256` 생성 및 자체 검증까지 한 번에 수행합니다.

```powershell
uv --directory pipeline run meta-archive build `
  --ig-official "workspace_data\official-raw\instagram" `
  --fb-official "workspace_data\official-raw\facebook" `
  --fb-e2ee "workspace_data\official-raw\fb-e2ee" `
  --ig-collected "workspace_data\collected\instagram" `
  --fb-collected "workspace_data\collected\facebook" `
  --output-dir "workspace_data\archive" `
  --tz-offset "+09:00"
```

- 빌드가 끝나면 `workspace_data\archive\reports\ambiguous_matches.json`에 보류된 모호 매칭 항목이 있는지 확인하세요.

### 7. 공식 재내보내기 없이 증분 점검 · 빈틈 복구 (`sync`)

공식 반출본을 다시 기다리지 않고, 기존 `workspace_data\archive` 기준으로 **이후에 추가된 IG DM · FB 메신저(E2EE 포함) · 신규 게시물/댓글/좋아요 · 스토리 · 팔로우/친구 변동**과 **기존 빈틈(FB 중복 빈 스텁 병합, IG DM 누락 이미지 복구, IG 무음 영상 오디오 점검·복구)**을 Playwright(CDP)로 점검·반영할 수 있습니다.

```powershell
# 1단계: 전용 Chrome 실행 후 Instagram & Facebook 로그인 확인
uv --directory pipeline run meta-archive launch-chrome --profile-dir "workspace_data\chrome-profile" --port 9222

# 2단계: 사전 점검 (--dry-run, 아카이브를 건드리지 않고 추가/복구될 내역만 리포트)
uv --directory pipeline run meta-archive sync `
  --archive-dir "workspace_data\archive" `
  --cdp-url "http://127.0.0.1:9222" `
  --dry-run

# 3단계: 리포트 확인 후 실제 반영 (--apply: 자동 백업 → 병합 → 미디어/XMP → SQLite/manifest.sha256 재빌드)
uv --directory pipeline run meta-archive sync `
  --archive-dir "workspace_data\archive" `
  --cdp-url "http://127.0.0.1:9222" `
  --apply
```

- 주요 옵션:
  - `--offline-only`: 브라우저 연결 없이 기존 아카이브 내 FB 중복 빈 스텁 병합만 수행합니다.
  - `--ig/--no-ig`, `--fb/--no-fb`, `--dedup-fb/--no-dedup-fb`: 플랫폼 및 중복 병합 범위를 선택합니다.
  - `--wait-pin-sec 90`: FB 메신저 E2EE PIN 입력 화면 대기 시간(초)을 조정합니다.
  - `--staging-dir` *(기본 `workspace_data/sync-staging`)*, `--report-out` *(기본 `workspace_data/sync_report.json`)*, `--tz-offset` *(기본 `+09:00`)*.
- `--apply` 실행 시 기존 JSON/리포트는 `workspace_data\archive_backups\<UTC타임스탬프>\`에 자동 백업됩니다.

---

## 웹 뷰어 기능 및 로컬 미리보기 (`viewer/`)

### 주요 기능

- **Memories *(기본 홈)*:**
  - **On This Day:** 날짜별 과거의 오늘 게시물·스토리 타임머신(랜덤 날짜 이동 및 공유 게시물 포함 토글).
  - **Yearbook:** 연도별 활동 요약 및 타임라인 회고.
  - **Inner Circle:** Instagram과 Facebook을 통합한 주요 교류 인물 랭킹.
  - **Photo Wall & Keepsakes:** IG/FB 통합 사진·영상 모아보기(연도·플랫폼·장소 필터, 최신/오래된/랜덤 정렬, 브라우저 `localStorage` 기반 즐겨찾기).
- **Instagram:** 프로필·하이라이트, 3열 그리드/피드 전환, 보관 게시물·태그된 게시물·스토리·내 활동·팔로워/팔로잉 목록, 분할 상세 모달(캐러셀·대댓글 트리·좋아요 명단).
- **Facebook:** 연도별 아코디언 사이드바, 원본/공유 필터 및 리치 공유 링크 카드(OG 썸네일), 앨범, 친구·팔로잉, 보관 스토리, 내 활동.
- **Messages:** Instagram DM + Facebook Messenger(E2EE 포함) 통합 채팅 UI(좌/우 말풍선, 아바타, 대화방 내 검색, 미디어 모아보기, 음성·문서 첨부, 시점 이동 및 역방향 페이징).
- **Search:** 한글 1~2글자(`LIKE` 폴백) 및 3글자 이상(`FTS5 trigram`) 다중 단어 하이브리드 통합 검색, 플랫폼/유형 필터(게시물·댓글·메시지·스토리·내 활동·인물), 검색어 하이라이팅.
- **공통 UX & 성능:** 인물 클릭 시 **Person Drawer**(교류 기록 통합 보기), 무깜빡임 라이트박스, 라이트/다크 테마 전환, 단축키(`/` 검색 포커스, `Esc` 라이트박스→드로어→모달 순 닫기), HTTP `Range` 영상 스트리밍 및 매직바이트 MIME 감지.

### 로컬 미리보기 (Windows PowerShell)

TrueNAS로 옮기기 전에 Windows PC에서 완성된 `workspace_data\archive`를 바로 열어볼 수 있습니다.

```powershell
$env:ARCHIVE_DIR="C:\path\to\meta-archive\workspace_data\archive"
uv --directory viewer run uvicorn meta_archive_viewer.app:app --host 127.0.0.1 --port 8080
```

브라우저에서 `http://127.0.0.1:8080` 으로 접속해 Memories·Instagram·Facebook·Messages·Search 및 영상 시크바를 확인합니다.

---

## TrueNAS SCALE 전송 및 배포 흐름

1. **데이터·앱 1회 복사:** Windows에서 TrueNAS `meta-archive` 데이터셋(`/mnt/<pool>/meta-archive/`)으로 **SMB 공유 + `robocopy`(권장)** 또는 **SSH `scp`**를 사용해 아래 3개 폴더를 복사합니다.
   ```powershell
   # SMB 공유(예: \\truenas\meta-archive)가 연결된 경우 robocopy 예시
   robocopy "workspace_data\official-raw" "\\truenas\meta-archive\raw-cold" /E /COPY:DAT /R:3 /W:5
   robocopy "workspace_data\archive"      "\\truenas\meta-archive\archive"  /E /COPY:DAT /R:3 /W:5
   robocopy "viewer"                      "\\truenas\meta-archive\viewer"   /E /XD .venv __pycache__ .pytest_cache /R:3 /W:5
   ```
2. **체크섬 검증 & ZFS 스냅샷 (TrueNAS 셸):**
   ```bash
   cd /mnt/<pool>/meta-archive/archive
   sha256sum -c manifest.sha256 | grep -v ': OK$' || echo "ALL VERIFIED"
   ```
   모든 파일 검증이 끝나면 TrueNAS Web UI 또는 CLI에서 `meta-archive` 데이터셋의 **ZFS 스냅샷**을 생성합니다.
3. **Custom App YAML 배포:**
   - [viewer/compose.yaml](viewer/compose.yaml)에서 `<pool>` 두 곳을 실제 풀 이름(예: `tank`)으로 바꿉니다 (`build.context`는 TrueNAS SCALE 제약상 반드시 `/mnt/<pool>/meta-archive/viewer` 절대 호스트 경로 유지, 아카이브는 `/mnt/<pool>/meta-archive/archive:/data/archive:ro` 마운트).
   - 컨테이너는 기본적으로 비루트(`10001:10001`), 읽기 전용 루트 파일시스템(`read_only: true`), `cap_drop: [ALL]`, `no-new-privileges:true`, `/api/health` 헬스체크로 실행됩니다. TrueNAS 데이터셋 권한이 특정 UID/GID(예: `apps=568`) 전용인 경우 `compose.yaml`의 `user: "568:568"` 주석을 해제하세요.
   - TrueNAS SCALE Apps → Discover Apps → Custom App(YAML)에 붙여 넣어 빌드·기동합니다.
4. **네트워크 보안 & 마무리 정리:**
   - 웹 뷰어는 별도 앱 로그인 없이(Swagger/OpenAPI 비활성화) **LAN / Tailscale 내부망 전용**으로만 노출합니다.
   - 오프사이트 백업까지 완료한 뒤 로컬 `workspace_data\chrome-profile`을 삭제하고 SNS 계정 삭제를 진행합니다.
