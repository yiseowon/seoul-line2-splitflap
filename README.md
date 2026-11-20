# 서울 2호선 플랩 행선기

## 최신 v0.10.1 도브테일 출력판

[릴리스와 전체 파일](../../releases/tag/v0.10.1-dovetail) · [Bambu Studio 출력 ZIP](../../releases/download/v0.10.1-dovetail/v10_X2D_dovetail_print_test_kit.zip) · [X2D USB 직접 출력 ZIP](../../releases/download/v0.10.1-dovetail/v10_X2D_dovetail_USB_print.zip)

단일 드럼의 모터 지지대를 도브테일로 변경했습니다. Ø84 mm 드럼에 테이퍼 축 플랩 40장이 들어갑니다. 끼움 시험판으로 축 홈을 고른 뒤 3.20, 3.35, 3.50 mm 중 한 판을 출력합니다. [조립 CAD](../../releases/download/v0.10.1-dovetail/dovetail_assembly.3mf) · [도브테일 상세](../../releases/download/v0.10.1-dovetail/dovetail_detail.png) · [검증 결과](../../releases/download/v0.10.1-dovetail/dovetail_verification.json) · [재생성 소스](../../releases/download/v0.10.1-dovetail/v10_dovetail_source.zip)

### 시뮬레이션 영상

- [4열 짧은 시연 · 14초](../../releases/download/v0.10.1-dovetail/01_line2_simulation_preview.mp4)
- [서울 2호선 본선·지선 전체 · 3분 3초](../../releases/download/v0.10.1-dovetail/02_line2_full_route_simulation.mp4)
- [단일 드럼 40장 물리 시뮬레이션 · 20초](../../releases/download/v0.10.1-dovetail/03_single_drum_physics_simulation.mp4)
- [51개 역의 제어 목표 자세 · 1분 1초](../../releases/download/v0.10.1-dovetail/04_51_station_controller_targets.mp4)

영상은 CAD와 시뮬레이션입니다. 최신 테이퍼 플랩의 단일 드럼 계산에서 연속 회전과 9° 단위 정지 모두 40장 전환을 확인했습니다. 실제 출력품의 내구성과 4열 실물 구동은 검증 전입니다.

## v0.10 단일 드럼 출력 시험

[출력용 ZIP과 X2D 두 판 다운로드](../../releases/tag/v0.10.0-print-test) · [조립 렌더](../../releases/download/v0.10.0-print-test/compact_preview.png) · [검증 데이터](../../releases/download/v0.10.0-print-test/v10_print_verification.json)

일체형 축 플랩 40장, 사각 관통홀 3개, 구조 부품 6개, 28BYJ-48 직결 구성입니다. 아래의 4열 조립 모델은 금속 핀을 사용한 기존 버전입니다.

흰 플랩과 검은 글자를 쓰는 4열 기계식 행선기다. Ø84 mm 드럼 4개에 40장씩 들어가며, 본체 크기는 **242 × 149.6 × 168 mm**다. 조립 모델의 표시 자세는 **상왕십리**다.

![4열 플랩 행선기 조립 렌더](cad_front.png)

## Bambu Studio 조립 모델

| 모델 | 볼 수 있는 부분 |
| --- | --- |
| [전체 조립](01_Line2_assembled.3mf) | 외장, 플랩 160장, 4개 카세트와 전장실 |
| [후면 개방](02_Line2_service_open.3mf) | 보드 트레이, USB-C·5V 전원 포트, 모터·홀 센서 배선 |
| [단일 드럼](03_Line2_drum_cassette.3mf) | 40장 로터, 스틸 핀, 막힌 포켓, 직결 모터와 지지대 |

3MF를 Bambu Studio에서 열면 색상 가져오기 화면에서 조립 자세를 볼 수 있다. 금속·보드·배선을 함께 포함한 조립 검토용 파일이다. 출력용 부품 배치와 슬라이싱 설정은 별도로 필요하다.

![보드 트레이와 배선이 보이는 후면](cad_rear.png)

## 구조

- Ø2 mm 스틸 핀을 플랩에 삽입하고 Ø2.36 mm 막힌 포켓에 끼운다. 직경 유격은 공칭 0.36 mm다.
- 28BYJ-48 모터는 중공 드럼 안에서 직결 허브를 돌린다. 카세트는 후면 전장 트레이를 걷어낸 뒤 슬라이드 레일을 따라 빠지는 구조다.
- 후면에는 보드 트레이 하나에 모터 커넥터 4개와 홀 센서 커넥터 4개를 배치했다. 모델은 XIAO ESP32-C3용 공간, Mac 연결용 USB-C, 별도 5V 모터 전원 입력을 포함한다.
- 단일 드럼 그림의 주황색 가이드는 조립 위치를 나타낸다. 전체 조립에서는 전면 섀시에 체결하는 부품이다.

![40장 드럼 카세트 상세](cad_drum.png)

## 검증 결과

| 항목 | 결과 |
| --- | --- |
| 정지 자세의 플랩·금속 핀·원판 및 케이스 | 검사한 쌍에서 CAD 부피 교차 0 mm³ |
| 로터 회전과 카세트 인출 | 빈 로터는 3° 간격 검사, 인출 경로는 3 mm 간격 검사에서 교차 0 mm³ |
| 모터 지지대와 배선 | 고정부와 겹친 곳을 수정한 뒤 검사한 조합에서 교차 0 mm³ |
| MuJoCo 단일 드럼 연속 구동 | 68°/s 지령으로 한 바퀴, 40장 넘김 감지 |
| MuJoCo 각 슬롯 개별 정지 | 40개 정지에서 목표 상·하 플랩 쌍과 일치. 최대 정지각 오차 0.43° |
| 추가 계산 조건 | 마찰계수 0.30과 토크 상한 20 mN·m를 각각 적용한 두 시험에서도 40장 넘김 감지 |
| 케이스 접촉 | 네 시뮬레이션 모두 모델링한 외장 충돌면과 접촉 0회 |

[검증 원본 JSON](verification.json)에는 검사항목별 수치, 모델 치수와 구동 조건이 들어 있다. 동역학 시험은 40개 수동 힌지와 모델링한 외장 접촉면을 사용한 **드럼 한 개**의 강체 계산이다. 실물의 토크–속도 곡선, 출력 공차와 핀 수명, 반복 탈착, 4모터 동시 전류, PCB 및 펌웨어는 실물 검증 전이다.

## 재현

[CAD·렌더·MuJoCo 검증 소스 ZIP](source.zip)을 풀고 압축을 푼 루트에서 실행한다. 검증 환경은 macOS와 Python 3.9이며 한글 렌더에 macOS의 Apple SD Gothic Neo를 사용한다.

```sh
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python cassette_v06/build.py
python cassette_v06/verify.py
python cassette_v06/render.py front
python cassette_v06/render.py rear
python cassette_v06/render.py drum
```
