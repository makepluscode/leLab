# LeLab 디버깅 로그 (2026-06-14)

**환경:** Windows 11 · SO-101 leader/follower · USB-serial 2개(CH343) = COM3 · COM4

> 확실히 검증된 이슈와 해결만 기록합니다. 사용법 전반은 [EXPERIMENTAL.md](EXPERIMENTAL.md) 참고.

---

## 1. 실행 중인 `lelab`이 소스 수정을 반영하지 않음

- **원인:** `lelab`이 `uv tool`로 설치되어 별도 복사본(`%APPDATA%\uv\tools\lelab\`)에서 실행됨. `E:\LeLab` 소스를 수정해도 런타임에 반영되지 않음.
- **확인:** 추가한 `[teleop-debug]` 로그가 처음에는 출력되지 않음.
- **해결:** `uv tool install --editable E:\LeLab --reinstall` 실행 → 이후 소스 수정이 즉시 반영됨.

## 2. leader·follower 포트가 둘 다 COM4 → 텔레오퍼레이션 연결 실패

- **증상:** 텔레오퍼레이션 시작 시 `Could not connect to the leader arm on COM4`.
- **원인:** leader와 follower 포트가 모두 COM4로 저장됨. follower가 COM4를 먼저 열어버려서 leader가 같은 포트를 열지 못함.
- **로그:**
  ```
  follower connected OK
  leader connect FAILED on COM4: ConnectionError: Could not connect on port 'COM4'.
  ```
- **해결:** 두 팔은 서로 다른 포트여야 함 → leader = COM4, follower = COM3로 분리.

## 3. UI의 포트 출처는 포트 `.txt` 파일이 아니라 "로봇 레코드"

- **확인:** `~/.cache/huggingface/lerobot/ports/{leader,follower}_port.txt`를 수정해도 UI가 요청하는 포트는 바뀌지 않음. `~/.cache/huggingface/lerobot/robots/<name>.json`(로봇 레코드)을 수정하니 바뀜.
- **해결:** 포트 변경은 로봇 레코드에서 해야 함(API: `POST /robots/{name}`). 변경 후 **브라우저 새로고침** 필요(폼은 로드 시점에 채워짐).

## 4. 물리적 포트 매핑 확정 (움직임 테스트)

- **방법:** "손대지 않았는데 어느 팔이 저절로 움직이나"로 구분. 구동(`send_action`)되는 쪽이 follower.
- **확정:** 물리 **leader 팔 = COM4**, 물리 **follower 팔 = COM3**.
- **주의:** 이 매핑은 USB 열거 순서에 따라 세션마다 바뀔 수 있으므로 고정으로 가정하지 말 것.

## 5. follower가 한쪽으로 돌진 후 스톨/굳음 → follower 캘리브레이션 불일치

- **증상:** 텔레오퍼레이션 중 follower(COM3)가 좌측으로 끝까지 회전 → 하드스톱에서 스톨 → 굳음. 전원을 재투입해도 반복되고, 약 20초 뒤 크래시.
- **로그:**
  ```
  Error during teleoperation loop: Write timeout
  ClearCommError failed (PermissionError(13, '액세스가 거부되었습니다'))   # COM3 USB 드롭(brownout)
  ```
- **원인:** follower 영점(homing)이 실제 팔과 불일치. 과거 포트 혼동(둘 다 COM4) 상태에서 엉뚱한 팔 기준으로 캘리브된 것으로 추정.
- **해결:** follower(COM3) 재캘리브레이션. 재캘리 후 homing 값이 크게 바뀌고(예: `shoulder_lift` +1785 → −1634, `wrist_flex` +695 → −1998), 두 팔의 관절 범위(range)가 거의 일치하도록 정상화됨.
- **상태:** 캘리브 수치 정상 확인. 이후 세션에서 텔레오퍼레이션 정상 동작까지 검증 완료.

---

## 부록: 추가한 디버깅 로그 (코드 변경, 미커밋)

- `lelab/teleoperate.py` — 시작 시 시스템 포트 vs 요청 포트 비교, `leader == follower` 중복 경고, 팔별 연결 성공/실패를 `exc_info=True`로 출력.
- `lelab/calibrate.py` — `connect()` 전 포트 존재 확인, `connect()` 실패 시 `exc_info=True`로 출력.
- 확인 방법: 서버 로그에서 `grep teleop-debug` / `grep calib-debug`.
