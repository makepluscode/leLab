# LeLab 실전 사용 기록 (EXPERIMENTAL)

**환경:** Windows 11 · SO-101 leader/follower · RTX 3060 · USB-serial 2개(CH343) = COM3 · COM4

> Windows + SO-101 + RTX 3060 환경에서 **데이터 수집 → 학습 → 추론**까지 실제로 돌려보며 정리한
> 설정·명령·에러·해결 모음입니다. 정식 가이드 작성 시 참고용 원자료입니다. (작성: 2026-06-14)
>
> 텔레오퍼레이션·포트 관련 초기 디버깅 이력은 [LOG.md](LOG.md) 참고.

---

## 0. 이 기계 환경 (전제)

| 항목 | 값 |
|------|-----|
| OS | Windows 11 |
| GPU | NVIDIA GeForce RTX 3060 (12GB) |
| 로봇 | SO-101 leader/follower |
| 시리얼 포트 | CH343 2개 → **COM3, COM4** (매핑 고정 아님, 아래 §2 참고) |
| lelab 설치 | **uv tool (editable)** — 런타임 복사본: `C:\Users\<user>\AppData\Roaming\uv\tools\lelab\` |
| lelab 파이썬 | `C:\Users\<user>\AppData\Roaming\uv\tools\lelab\Scripts\python.exe` |
| 소스 트리 | `E:\LeLab` (editable 설치라 소스 수정이 런타임에 바로 반영) |

> ⚠️ editable이라도 **서버 실행 중에는 패키지 재설치 불가**(DLL 점유). 환경 변경 전 lelab을 먼저 종료할 것.

---

## 1. 일회성 사전 설정 (Prerequisites)

### 1-1. lelab 실행은 항상 UTF-8 모드로 (cp949 크래시 방지)
한글 Windows 콘솔(cp949)에서 lelab의 이모지 `print()`가 `UnicodeEncodeError`를 내고,
`/recording-status`가 500을 반복해 **UI가 멈춘 것처럼** 보입니다. 반드시 UTF-8로 실행:

```powershell
$env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"; lelab
```

### 1-2. Hugging Face 로그인 (녹화에 사실상 필수)
녹화 시 데이터셋 이름은 반드시 `네임스페이스/이름` 형식이어야 합니다.
프런트엔드는 **HF 로그인 상태일 때만** 사용자명을 자동으로 붙여줍니다
(`Landing.tsx`: 인증 시 `username/datasetName`, 미인증 시 이름만 전송 → lerobot이 `split("/")`에서 `ValueError`).

```powershell
hf auth login    # https://huggingface.co/settings/tokens 에서 토큰 발급 후 붙여넣기
```
- 토큰 권한: 로컬 녹화/학습엔 **Read**면 충분, Hub 업로드까지 하려면 **Write**.
- `Login successful` + `Token is valid` 확인. (만료/무효 토큰이 남아 있으면 401이 나니 새 토큰으로 재로그인)

### 1-3. 학습용 의존성 설치 (SmolVLA)
기본 환경엔 `transformers`가 없어 SmolVLA 학습이 `ImportError`로 죽습니다. lerobot 핀을 건드리지 않고 추가:

```powershell
uv tool install --editable E:\LeLab `
  --with "transformers<5.6.0,>=5.4.0" `
  --with "num2words<0.6.0,>=0.5.14" `
  --with "accelerate<2.0.0,>=1.7.0"
```

### 1-4. GPU용 torch로 교체 (CUDA)
기본 설치는 `torch==2.10.0+cpu` → 학습이 CPU로 떨어져 사실상 불가능.
**같은 버전의 CUDA(cu128) 빌드로 교체** (cu124에는 2.10.0 휠 없음 → cu128 사용):

```powershell
uv pip install --python "C:\Users\<user>\AppData\Roaming\uv\tools\lelab\Scripts\python.exe" `
  --reinstall torch==2.10.0 torchvision==0.25.0 `
  --index-url https://download.pytorch.org/whl/cu128
```

검증:
```powershell
& "C:\Users\<user>\AppData\Roaming\uv\tools\lelab\Scripts\python.exe" -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
# 기대: 2.10.0+cu128 True NVIDIA GeForce RTX 3060
```

> ⚠️ 이후 `uv tool install`을 다시 돌리면 torch가 `+cpu`로 되돌아갈 수 있음 → CUDA 안 잡히면 1-4를 재실행.

---

## 2. 하드웨어 / 시리얼 포트

- SO-101 두 팔은 CH343으로 **COM3 / COM4**에 잡힙니다. **leader↔follower의 COM 매핑은 USB 열거 순서에 따라 세션마다 바뀔 수 있음** (고정 가정 금지).
- 현재 검증된 매핑(2026-06-14): **leader = COM4, follower = COM3**.
- 저장 위치:
  - `~/.cache/huggingface/lerobot/ports/leader_port.txt`
  - `~/.cache/huggingface/lerobot/ports/follower_port.txt`
- 사용 가능 포트 확인(PowerShell): `[System.IO.Ports.SerialPort]::GetPortNames()`
- **핵심 원칙: 텔레오퍼레이션 / 녹화 / 추론은 같은 COM 포트를 독점 사용** → 동시에 두 가지가 포트를 열면
  `Could not connect on port 'COMx'` 또는 `Port is in use! / 액세스가 거부됨`. **한 번에 하나만**.

---

## 3. 서버 실행

```powershell
$env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"; lelab
```
- uvicorn `:8000`, 빌드된 프런트엔드를 `/`에 서빙, 브라우저 자동 오픈.
- torch + lerobot 임포트 때문에 기동에 수십 초 걸림.
- 접속: http://localhost:8000

---

## 4. 캘리브레이션 (웹 UI)

웹 캘리브레이션은 2단계: **① 호밍(중립 위치 자동 캡처) → ② 가동범위 기록(모든 관절을 끝까지 움직임)**.

1. 시작 시 모든 관절을 **가동범위 중간**에 둔다(인코더 wrap-around 방지; 안 그러면 `Motor discontinuity` 에러).
2. 호밍 단계에서 현재 자세를 기준으로 homing offset 자동 계산.
3. 가동범위 단계에서 각 관절을 **최소~최대까지 충분히** 움직인 뒤 완료.
4. 저장 위치:
   - leader(teleop): `~/.cache/huggingface/lerobot/calibration/teleoperators/so_leader/<name>.json`
   - follower(robot): `~/.cache/huggingface/lerobot/calibration/robots/so_follower/<name>.json`

> 사례: leader 그리퍼 회전 손목(`wrist_roll`, 모터 id 5)이 180° 오조립 → 웹 UI로 재캘리브레이션(호밍 offset + 범위 재캡처)으로 보정, 텔레오퍼레이션으로 검증.

---

## 5. 텔레오퍼레이션

- leader를 움직이면 follower가 따라옴 + 실시간 조인트 스트리밍.
- 잘 되면 하드웨어/캘리브레이션/포트가 정상이라는 좋은 검증 지표.
- **주의:** 텔레오퍼레이션이 켜져 있으면 COM 포트를 점유 → 그 상태로 녹화/추론을 시작하면 포트 충돌로 실패.
  녹화/추론 전 반드시 **정지**.

---

## 6. 데이터 수집 (Recording)

### 절차
1. (사전) **HF 로그인** 되어 있을 것(§1-2). 우측 HF 칩에 사용자명 표시 확인. (로그인 직후엔 페이지 **새로고침**)
2. **텔레오퍼레이션/실시간 미리보기/여분 탭 모두 닫기** (COM 포트 + 카메라 점유 해제).
3. 녹화 화면에서:
   - **데이터셋 이름**: 영상처럼 **이름만** 입력 (예: `so101_pick_caramel`). 로그인 상태면 `사용자명/이름`으로 자동 조합.
   - **Task** 설명, **episodes 수**, episode_time_s, reset_time_s, **카메라(top, wrist)** 선택.
4. 시작. 진행: 에피소드 기록(녹화) → 리셋 → 다음 에피소드 … 설정 개수만큼.
5. 데이터셋 저장 위치(로컬): `~/.cache/huggingface/lerobot/<namespace>/<name>_<timestamp>/`
   - `push_to_hub`는 기본 false → **로컬 저장**. Hub 업로드는 별도(Upload).

### 주의/함정
- 데이터셋 이름에 **네임스페이스 없으면 즉시 실패**(`ValueError: not enough values to unpack`). → §1-2 로그인으로 해결.
- 시작 직후 **2초 만에 종료**되면 실패한 것(실제 녹화 아님). 화면의 "Dataset Summary / Episodes: N"은 설정값일 뿐.
- 카메라는 한 프로세스만 열 수 있음 → 브라우저 미리보기가 점유 중이면 lerobot이 못 엶. 녹화 시작 시 프런트가 스트림을 해제하지만, 안정 위해 다른 카메라 앱/탭 닫기.
- 연속 재시작 시 모터 버스 일시 글리치(`TxRxResult: no status packet`)로 1초 실패가 끼는 경우 있음 → 보통 재시도하면 붙음. 안 풀리면 lelab 재시작.

---

## 7. 학습 (Training)

### 절차
1. (사전) §1-3 의존성 + §1-4 CUDA torch 완료, lelab은 **그 환경으로 재시작**되어 있어야 학습 서브프로세스가 GPU/transformers를 물려받음.
2. 학습 설정:
   - **Policy**: `smolvla` (예시)
   - **Dataset**: 방금 만든 `<namespace>/<name>_<timestamp>`
   - **Steps**: 빠른 검증은 `1000`, 실사용은 수천~2만
   - **batch_size**: RTX 3060(12GB)에서는 **4** 권장(8은 OOM 위험)
   - **save_freq**: 기본 1000 (steps=1000이면 마지막에 체크포인트 1개 저장)
3. 시작 후 확인 포인트:
   - 로그 config에 **`'device': 'cuda'`** (CPU면 §1-4 안 됨)
   - "Switching to cpu" 메시지가 **없어야** 함
   - 첫 메트릭은 `log_freq`(기본 250) 스텝에서 출력
4. 상태/메트릭은 API로도 확인: `GET /jobs/{job_id}` (current_step, current_loss, checkpoint_count 등).
5. 체크포인트 저장 위치:
   `~/.cache/huggingface/lerobot/outputs/train/<job>/run/checkpoints/<step>/pretrained_model`

### 검증 결과(예)
- steps=1000, batch_size=4, device=cuda → loss ~0.37, checkpoint 1개. (5 에피소드/1000스텝은 **품질 X, 파이프라인 검증용**)

---

## 8. 추론 (Run inference)

### 절차
1. **텔레오퍼레이션/실시간 미리보기/여분 탭 모두 닫기** (COM 포트 충돌 방지).
2. (권장) 깨끗한 1회 완주를 위해 **lelab 재시작**으로 포트 핸들 정리 후, 탭 하나만 열고 추론만 실행.
3. 학습된 체크포인트 선택 후 Run inference. 내부적으로 `lerobot-rollout` 서브프로세스가 동작.
4. 동작: 정책 로드(cuda) → 카메라/follower 연결 → 60초간 30fps로 follower 구동.
5. 추론 로그 파일: `~/.cache/huggingface/lerobot/inference_logs/<timestamp>.log`

### 주의/함정
- follower 연결 중 그리퍼(id 6)에서 `Failed to write 'Torque_Enable' ... Incorrect status packet!` →
  Feetech 시리얼 일시 글리치. lerobot 재시도 1회뿐이라 한 번에 죽음 → **다시 시도**하면 대개 붙음.
- 롤아웃 도중 `Failed to sync read 'Present_Position' ... Port is in use!` / `ClearCommError ... 액세스가 거부됨` →
  **다른 무언가가 COM3를 동시에 점유**(텔레오퍼레이션/대시보드 미리보기/잔여 핸들). → 추론 중엔 포트를 독점하도록 정리, 필요시 lelab 재시작.
- **품질**: 1000스텝/5에피소드면 평균 자세로 수렴하거나 어설픈 움직임. 작업 성공률을 보려면 데이터·스텝을 늘릴 것.

### 검증 결과(예)
- 첫 시도: id6 토크 에러로 즉시 종료(일시적). 재시도: 연결 성공 → **팔이 약 22초간 실제 구동** 후 포트 경합으로 중단.
- 결론: **수집 → GPU 학습 → 추론(로봇 구동)** 엔드투엔드 파이프라인 검증 완료. 남은 과제는 (a) 추론 중 포트 독점, (b) 데이터/스텝 증량.

---

## 9. 트러블슈팅 요약표

| 증상 / 에러 | 원인 | 해결 |
|---|---|---|
| 녹화 상태창이 멈춤, `/recording-status` 500, `UnicodeEncodeError: 'cp949'` | 한글 콘솔에서 이모지 print 크래시 | lelab을 `PYTHONUTF8=1`로 실행 (§1-1) |
| 녹화 시작 2초 만에 종료, `ValueError: not enough values to unpack (expected 2, got 1)` | 데이터셋 이름에 네임스페이스 없음 | HF 로그인(§1-2) 후 이름만 입력(자동으로 `user/name`) |
| 401 Client Error / `Invalid user token` | 만료·무효 HF 토큰 | 새 토큰으로 `hf auth login` 재로그인 |
| `Could not connect on port 'COM3'` (녹화/추론 시작 시) | 텔레오퍼레이션 등이 포트 점유 | 텔레오퍼레이션 정지 / lelab 재시작으로 포트 해제 |
| 학습 `ImportError: 'transformers' is required` | smolvla 의존성 미설치 | §1-3 설치 |
| 학습 로그 `Device 'cuda' is not available. Switching to 'cpu'` | torch가 `+cpu` 빌드 | §1-4 cu128 torch로 교체 |
| 모터 `TxRxResult: no status packet / Incorrect status packet` (id 6 등) | Feetech 시리얼 일시 글리치 (재시도 1회뿐) | 다시 시도. 반복되면 그리퍼(id6) 케이블/전원/데이지체인 점검 |
| 추론 중 `Port is in use! / ClearCommError ... 액세스가 거부됨` | COM 포트 동시 점유(경합) | 추론 중 다른 포트 사용 금지(텔레오퍼레이션·미리보기·여분 탭 끄기), lelab 재시작 |

---

## 10. 자주 쓰는 명령 모음

```powershell
# 서버 실행 (항상 UTF-8)
$env:PYTHONUTF8 = "1"; $env:PYTHONIOENCODING = "utf-8"; lelab

# HF 로그인
hf auth login

# 학습 의존성
uv tool install --editable E:\LeLab --with "transformers<5.6.0,>=5.4.0" --with "num2words<0.6.0,>=0.5.14" --with "accelerate<2.0.0,>=1.7.0"

# CUDA torch (cu128)
uv pip install --python "C:\Users\<user>\AppData\Roaming\uv\tools\lelab\Scripts\python.exe" --reinstall torch==2.10.0 torchvision==0.25.0 --index-url https://download.pytorch.org/whl/cu128

# GPU 확인
& "C:\Users\<user>\AppData\Roaming\uv\tools\lelab\Scripts\python.exe" -c "import torch; print(torch.__version__, torch.cuda.is_available())"

# 사용 가능 COM 포트
powershell -c "[System.IO.Ports.SerialPort]::GetPortNames()"
```

### 참고 경로
- 캘리브레이션: `~/.cache/huggingface/lerobot/calibration/{teleoperators/so_leader, robots/so_follower}/*.json`
- 포트: `~/.cache/huggingface/lerobot/ports/{leader,follower}_port.txt`
- 데이터셋(로컬): `~/.cache/huggingface/lerobot/<namespace>/<name>_<timestamp>/`
- 학습 출력/체크포인트: `~/.cache/huggingface/lerobot/outputs/train/<job>/run/checkpoints/<step>/pretrained_model`
- 추론 로그: `~/.cache/huggingface/lerobot/inference_logs/<timestamp>.log`
