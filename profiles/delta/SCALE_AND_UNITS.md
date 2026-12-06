# Igus DLE-DR-0001 (delta) — 스케일·단위 검증

작성: 2026-11-25  
대상: `collector_robot_modbus` / `DEVICE_KEY=delta`  
맵: `profiles/delta/plc_memory_map.json`

## 1. 수집 경로

```
igus TinyCtrl (DLE-DR-0001)
  └─ (현장) PLC holding  ← LabVIEW Robot-Delta 클러스터가 쓰던 영역
       └─ collector_robot_modbus (Modbus TCP)
            └─ middleware_edge_forwarder → OPC UA AAS
```

- 엔드포인트: `192.168.1.120:502`, **unit id = 1** (`delta.env`)
- AAS 초안에 적힌 `unit 2` / `holding 1024–1033` 은 **현 장비와 불일치** (unit1에서 1024은 illegal, unit2의 1024·4096은 전부 0)
- 실제 관절/TCP 블록: **holding 4096+** (LabVIEW 클러스터 배치)

## 2. 컨트롤러 사양 (근거)

| 출처 | 내용 |
|------|------|
| [CPR Modbus Server Wiki](https://wiki.cpr-robots.com/index.php/Modbus_Server) | Position 변수: 레지스터당 **precision 0.1** → `1234` = `123.4°` 또는 `123.4 mm` |
| [iRC User Guide V14](https://cpr-robots.com/download/igusRobotControl/Documentation/UserGuide_iRC_V14.pdf) | 관절 = **degrees**, Cartesian XYZ = **mm** |
| [CRI V17](https://wiki.cpr-robots.com/images/8/81/CPR_RobotInterfaceCRI_V17.pdf) | 위치·각도 단위 = **mm / degrees** (float) |
| [iRC Delta guide](https://cpr-robots.com/download/igusRobotControl/Documentation/UserGuide_iRC_delta.pdf) | 프로젝트 예: **DLE-DR-0001** |

참고: TinyCtrl **네이티브** Modbus position 변수는 축당 **i16 1워드 ×0.1** 이다.  
본 수집기는 PLC에 복사된 **i32 워드쌍** 레이아웃을 유지하고, 물리 단위만 컨트롤러 사양(° / mm)에 맞춘다.

## 3. 필드별 배율 결정

| 샘플 | 주소 | 타입 | scale | 단위 | 판정 | 근거 |
|------|------|------|-------|------|------|------|
| J13/J14/J15_Position | 4098/4100/4102 | i32 | **0.1** | ° | **수정** | iRC Modbus precision 0.1, 관절=degrees. 구맵 scale 없음(×1)은 사양과 불일치 |
| J13/J14/J15_Speed | 4104/4106/4108 | i32 | **0.1** | (TBD, % 또는 °/s) | 유지 | LabVIEW DeltaRAWdata 열2와 동일. iRC joint velocity는 % 계열이 많아 단위는 PARTIAL |
| J13/J14/J15_Torque | 4110/4112/4114 | i32 | **0.01** | (TBD) | 유지 | LabVIEW 클러스터 관례. TinyCtrl position 맵에 torque 항목 없음 → 단위 미확정 |
| X/Y/Z | 4116/4118/4120 | i32 | **0.001** | mm | 유지 | LabVIEW: “I32 ×0.001 → mm”. 네이티브 Modbus position 변수는 ×0.1이나, 본 PLC 블록은 µm 정수 인코딩 |
| ServoEnabled | 4122 | i32 | (없음) | — | **의심** | 실측값이 TCP raw(`-10110`)와 동일 패턴. enable 플래그로 쓰기 부적합. 북향 미매핑 |

레이아웃: `position` 블록 `u16[8]@4096` 에서 `at: 2` 로 앞 2워드(헤더성 `4700`)를 건너뛰고 J13부터 읽음 — LabVIEW 클러스터와 일치, 유지.

## 4. 변경 이력

| 일자 | 항목 | before | after |
|------|------|--------|-------|
| 2026-11-25 | Joint Position scale | (없음 = ×1) | **0.1** |

예: raw `-136` → 발행값 `-13.6` (°).

## 5. 실측 메모 (2026-11-25)

PLC unit1 raw (로봇 정지 상태):

```
4096: 4700          (스킵)
4098: 0      → J13 = 0.0 °
4100: -136   → J14 = -13.6 °
4102: 4352   → J15 = 435.2 °   ← 델타 관절 범위로 비정상 → 레지스터 내용/매핑 추가 검증 필요
4116..4120: -10110 → X=Y=Z = -10.11 mm
4122: -10110 → ServoEnabled (TCP와 동일, 의심)
```

정지 중이라 값이 안 바뀌는 것은 정상일 수 있다. 다만 J15 절대값이 비정상이면 **배율 적용 후에도 소스 매핑 추가 확인**이 필요하다.

## 6. 운영

```bash
# 맵 수정 후
sudo systemctl restart collector-robot-modbus-delta.service
journalctl -u collector-robot-modbus-delta.service -n 20 --no-pager
```

환경: `delta.env` → `MEMORY_MAP_FILE=profiles/delta/plc_memory_map.json`

## 7. unit 2 + 고객용 Modbus 맵 (2026-12-01)

`192.168.1.120:502` 는 **unit 1 과 unit 2 가 서로 다른 데이터**를 내준다.

| unit | 응답 | 비고 |
|------|------|------|
| 1 | holding 4096+ 블록만 응답. 엑셀 주소(128~, 152~, 160~, 192~ 등)는 예외 2 | 위 4~5절의 PLC 복사 블록. 값이 의심스러움 |
| 2 | 엑셀 `MODBUS` 열 주소가 그대로 응답. holding 4096 블록은 전부 0 | 서보 피드백(J13~J15) |

검증: 펜던트 J1/J2/J3 = `-9919 / -10027 / -9922` PUU 일 때 unit 2 의 152/154/156(i32, le)을 읽으면 **정확히 같은 값**이 나왔다.
펜던트 J1~J3 = 엑셀의 J13~J15 이다.

맵: `profiles/delta/delta_unit2_memory_map.json` (`delta.env` 가 사용)

| 항목 | 주소 | 타입 | scale | 단위 |
|------|------|------|-------|------|
| J13/J14/J15_Position | 152/154/156 | i32 | 없음 | PUU |
| J13/J14/J15_Speed | 184/186/188 | i32 | 0.1 | RPM |
| J13/J14/J15_Torque | 216/218/220 | i32 | 0.01 | % |

포인트마다 `"unit": 2` 로 slave id 를 지정한다(`MemoryMapPoint.unit`).
