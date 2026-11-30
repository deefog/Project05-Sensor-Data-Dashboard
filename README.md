# Project 05. GUI 기반 맞춤형 센서 데이터 통합 대시보드 (교육용)

> **설계 중심 포트폴리오**: 실제 하드웨어 제작이나 소프트웨어 구현을 수행하지 않았으며, 시스템 구조와 알고리즘, 단계별 고도화 방안을 설계·분석한 문서입니다.

## 1. 프로젝트 개요
온도, 조도, 압력 등 아날로그 센서 데이터를 하나의 인터페이스에서 수집·실시간 시각화·분석·저장하는 교육용 MBL(Microcomputer-Based Laboratory) 시스템을 설계합니다. 고가 실험 장비의 핵심 기능을 분석하고, 저비용 하드웨어와 Python 기반 소프트웨어를 이용한 대안 구조를 제안합니다.

## 2. 프로젝트 목표
- 다중 센서 데이터의 통합 수집 구조 설계
- 아날로그 신호의 디지털 변환과 물리량 보정 과정 분석
- 데이터 수신과 GUI 렌더링의 독립적 처리 구조 설계
- 통신 오류 검출, 노이즈·이상치 처리 알고리즘 설계
- 시각화, 통계 분석, 파일 저장 기능 정의

## 3. 가상 하드웨어 구성
| 구성 요소 | 역할 |
|---|---|
| Arduino Uno R4 또는 Nano Every | 센서 데이터 수집 및 전송 |
| 써미스터 (NTC) | 온도에 따른 저항 변화 측정 |
| CdS 조도 센서 | 빛의 세기에 따른 저항 변화 측정 |
| 로드셀 + HX711 | 하중에 따른 미세 저항 변화 측정 |
| USB UART | 보드–PC 직렬 통신 |
| PC | 데이터 처리 및 GUI 실행 |

※ 설계상 가정한 구성이며, 실제 구매·제작·성능 검증을 수행하지 않았습니다.

## 4. 소프트웨어 구성
Python, PySerial, PyQt5, PyQtGraph, NumPy, Pandas, OpenPyXL

## 5. 시스템 처리 흐름
```mermaid
flowchart LR
A[센서 입력] --> B[Arduino ADC / HX711]
B --> C[USB 직렬 통신]
C --> D[수신 및 버퍼링]
D --> E[시간 동기화 및 신호 처리]
E --> F[실시간 그래프]
E --> G[CSV / XLSX 저장]
```

## 6. 핵심 기술
1. ADC 기반 아날로그 신호의 디지털 변환과 센서 보정
2. 멀티스레딩 기반 수신·GUI 분리
3. 링 버퍼 기반 실시간 데이터 관리
4. 타임스탬프 기반 다중 센서 동기화
5. 이동평균·칼만 필터 기반 노이즈 완화
6. Z-score 및 변화율(위상 평면) 기반 이상치 후보 탐지
7. COBS·CRC-16 기반 통신 오류 검출 구조

## 7. 설계 범위 및 한계
성능 향상 수치, CPU 점유율, 처리 속도, 측정 정확도는 실험으로 검증된 결과가 아니라 **설계 목표 또는 검증이 필요한 항목**입니다. CRC-16은 오류 검출 기법이며 데이터 무결성을 100% 보장하지 않고, PyQtGraph의 GPU 가속(OpenGL)은 환경에 따라 선택적으로 검토합니다. 핵심 물리 원리는 전기회로(분압), 센서의 저항 변화, ADC, 신호 처리입니다.

## 8. 주요 설계 문서
- [01_System_Overview.md](01_System_Overview.md)
- [02_Algorithm_and_Mathematical_Model.md](02_Algorithm_and_Mathematical_Model.md)
- [03_Technical_Evolution_Roadmap.md](03_Technical_Evolution_Roadmap.md)
- [04_Vibe_Coding_Prompt_Sequence.md](04_Vibe_Coding_Prompt_Sequence.md)
