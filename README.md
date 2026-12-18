# 이재욱 · Jaeuk Lee

성균관대학교 기계공학부와 전자전기공학부를 전공하고 있습니다. 설계 결과를 직접 확인할 수 있도록 프로젝트별 코드와 실험 자료를 모았습니다.

## 1. 설계 프로젝트

각 프로젝트에서 설계 선택을 바꾸고 어떤 결과를 확인했는지 정리했습니다.

| 프로젝트 | 설계 질문 | 확인한 결과 |
| --- | --- | --- |
| [MNIST CNN 가속기](https://github.com/skku970412/mnist-cnn-fpga) | 병렬 처리로 연산 시간을 얼마나 줄일 수 있을까? | 100 MHz에서 8.938 ms → 0.675 ms |
| [DDR2 컨트롤러](https://github.com/skku970412/2025_W_URP_DDR2_bkctrl_sched) | 스케줄링 방식이 일부 요청의 긴 대기 시간에 어떤 영향을 줄까? | 7가지 접근 패턴과 7개 스케줄러의 로그 비교 |
| [8-bit SAR ADC](https://github.com/skku970412/SAR-ADC) | 공정·전압·온도가 변해도 전력과 신호 품질 목표를 함께 만족할까? | 회로 시뮬레이션 165조건 중 134조건에서 동시 충족 |
| [YOLO-Charge](https://github.com/skku970412/final_proj_EE_jolup) | 주차 위치가 달라도 충전 코일을 자동 정렬할 수 있을까? | 축소 모형에서 중심 오차 약 ±0.7 cm 이내 |

## 2. 결과를 직접 확인할 자료

- **FPGA** — [100개 입력의 보드 로그](https://github.com/skku970412/mnist-cnn-fpga/blob/main/results/mnist_board_accuracy_100_conv1k9_conv2out16_fc10_profile.csv)에서 예측값과 계층별 사이클을 대조할 수 있습니다.
- **메모리** — [시뮬레이션 로그](https://github.com/skku970412/2025_W_URP_DDR2_bkctrl_sched/tree/main/script.zip/LOGS)에서 시나리오가 같은 파일을 골라 평균 지연과 P99를 비교할 수 있습니다.
- **회로와 시스템** — [ADC 보고서](https://github.com/skku970412/SAR-ADC/blob/main/SAR_ADC_01-16.pdf)와 [전기차 충전 시연 포스터](https://github.com/skku970412/final_proj_EE_jolup/blob/main/assets/yolo-charge-poster.png)에 설계 조건과 검증 결과가 있습니다.

## 3. 오픈소스 기여

[gem5 #3304](https://github.com/gem5/gem5/pull/3304)에서 RISC-V 성능 카운터 쓰기를 구현했고, [Verilator #7890](https://github.com/verilator/verilator/pull/7890)에서 잘못된 스트리밍 연결식 사용을 검출하도록 수정했습니다. 두 변경 모두 원본 프로젝트에 병합됐습니다.

[GitHub 프로필과 전체 프로젝트](https://github.com/skku970412)
