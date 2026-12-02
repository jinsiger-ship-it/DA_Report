# 대학가와 업무지구의 지하철 이용 패턴 비교

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jinsiger-ship-it/DA_Report/blob/main/subway_analysis.ipynb)

데이터분석입문 팀 과제입니다. 2026년 1~6월 서울 지하철 2호선 신촌·이대(대학가)와 역삼·선릉(업무지구)의 주중·주말 이용량과 시간대별 승하차 패턴을 비교했습니다.

## 발표 및 실행

- **발표**에는 위 Colab 버튼을 누르고 노트북에 저장된 표와 그래프 3개를 보면서 설명하면 됩니다.
- **Colab에서 재실행**하려면 **런타임 → 모두 실행**을 누르세요. 첫 셀이 GitHub에서 압축 데이터 두 조각을 받아 이어 읽습니다.
- **VS Code에서 재실행**하려면 저장소를 내려받고 `python -m pip install pandas matplotlib ipykernel`을 실행하세요. 노트북과 데이터 두 조각을 같은 폴더에 두고 Python 커널을 선택한 뒤 **모두 실행**을 누르세요.

## 주요 결과

| 구분 | 역 | 주말 하루 평균 이용량 ÷ 주중 하루 평균 이용량 | 주중 오전 7~10시 하차 비중 |
| --- | --- | ---: | ---: |
| 대학가 | 신촌 | 79.2% | 21.0% |
| 대학가 | 이대 | 63.0% | 22.2% |
| 업무지구 | 역삼 | 30.2% | 56.9% |
| 업무지구 | 선릉 | 36.6% | 48.8% |

비교한 네 역에서 업무지구 두 역의 주말 이용량 감소 폭이 더 컸고, 주중 오전 하차와 저녁 승차에 이용이 더 집중됐습니다. 주중은 월~금으로 집계했으며 공휴일과 방학은 별도로 구분하지 않았습니다.

## 파일 및 데이터 출처

| 파일 | 내용 |
| --- | --- |
| [subway_analysis.ipynb](./subway_analysis.ipynb) | 분석 코드, 실행 결과, 그래프와 해석 |
| [presentation.pptx](./presentation.pptx) | 발표용 슬라이드 |
| [데이터 1](./subway_ridership_20260630.csv.gz.part1) · [데이터 2](./subway_ridership_20260630.csv.gz.part2) | 2026년 상반기 전체 원본 CSV를 gzip으로 압축한 뒤 두 조각으로 나눈 파일 |

데이터는 [공공데이터포털의 서울교통공사 역별 일별 시간대별 승객유형별 승하차인원](https://www.data.go.kr/data/15099330/fileData.do)에서 제공하는 2026년 6월 30일 기준 자료입니다.
