# ⚙️ 우지훈

안녕하세요. 장비 제어와 머신비전을 배우고 있는 **예비 개발자 우지훈**입니다.

반도체 장비 Hook-up 배관 설치에 참여했으며, 배관 도통·가압 검사와 연결부 체결 상태 검수, 배관 내부 파티클 검사를 담당했습니다. 현장에서 장비가 움직이는 모습을 보면서 어떤 신호를 주고받고, 어떤 조건에서 다음 동작으로 넘어가는지 궁금해졌습니다.

이후 C# 라인 컨트롤러에서 MQTT와 USB 시리얼로 장비를 연동하고, 웨이퍼별 공정 추적과 MES 이력 재전송을 구현했습니다. C++과 OpenCV로는 IC의 누락 핀 위치를 검출했습니다.

앞으로 작업자가 장비 상태와 정지 원인을 쉽게 파악할 수 있는 제어 소프트웨어를 만드는 개발자로 성장해 나가겠습니다.

## 🛠️ 기술 스택

| 분야 | 프로젝트에서 사용한 기술 |
| --- | --- |
| 언어 | <img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat&amp;logo=cplusplus&amp;logoColor=white"> <img alt="Python" src="https://img.shields.io/badge/Python-326C99?style=flat&amp;logo=python&amp;logoColor=white"> |
| 장비 통신 | <img alt="TCP/IP" src="https://img.shields.io/badge/TCP%2FIP-305B78?style=flat"> <img alt="Serial" src="https://img.shields.io/badge/Serial-405566?style=flat"> <img alt="MQTT" src="https://img.shields.io/badge/MQTT-660066?style=flat&amp;logo=mqtt&amp;logoColor=white"> |
| 머신비전 · 하드웨어 | <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-5150BA?style=flat&amp;logo=opencv&amp;logoColor=white"> <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat&amp;logo=raspberrypi&amp;logoColor=white"> |
| 데스크톱 | <img alt="WPF" src="https://img.shields.io/badge/WPF-165A91?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="WinForms" src="https://img.shields.io/badge/WinForms-186499?style=flat&amp;logo=dotnet&amp;logoColor=white"> |
| 서버 · 데이터 | <img alt="ASP.NET Core" src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?style=flat&amp;logo=dotnet&amp;logoColor=white"> <img alt="Flask" src="https://img.shields.io/badge/Flask-303641?style=flat&amp;logo=flask&amp;logoColor=white"> <img alt="MySQL" src="https://img.shields.io/badge/MySQL-336884?style=flat&amp;logo=mysql&amp;logoColor=white"> |

## 🚀 주요 프로젝트

<table>
<tr>
<td width="33%" align="center"><a href="https://github.com/woozz-517/MiniFab"><img src="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/minifab-line-overview.jpg" alt="웨이퍼 모형 검사 라인의 공급기, 검사 벨트, 로봇팔과 마킹 장치" width="195"></a></td>
<td width="33%" align="center"><a href="https://github.com/woozz-517/Manufacturing"><img src="https://raw.githubusercontent.com/woozz-517/woozz-517/main/images/manufacturing-line-overview.jpg" alt="전자 부품 검사 라인의 카메라, 컨베이어와 분류함" width="195"></a></td>
<td width="33%" align="center"><a href="https://github.com/woozz-517/TimeBudget"><img src="https://raw.githubusercontent.com/woozz-517/TimeBudget/main/docs/images/auto-allocation.png" alt="TimeBudget 자동 배치 미리보기 화면" width="260"></a></td>
</tr>
<tr>
<td valign="top"><strong>🏭 <a href="https://github.com/woozz-517/MiniFab">MiniFab</a><br>C#·WPF 기반 웨이퍼 모형 검사·분류 라인 통합 제어 시스템</strong><br>웨이퍼별 위치와 판정을 추적하고 로봇 적재와 불량 다이 마킹을 제어했습니다.<br><br><sub>C# · MQTT · USB Serial</sub></td>
<td valign="top"><strong>🔍 <a href="https://github.com/woozz-517/Manufacturing">Manufacturing</a><br>MFC·OpenCV 기반 전자 부품 핀 누락 검사 및 자동 분류 시스템</strong><br>IC 측면 검사로 누락 핀을 찾고 판정과 사진을 저장·조회하는 API를 개발했습니다.<br><br><sub>C++ · OpenCV · ASP.NET Core</sub></td>
<td valign="top"><strong>📅 <a href="https://github.com/woozz-517/TimeBudget">TimeBudget</a><br>C# 기반 일정 자동 배치 알고리즘</strong><br>가용 시간에 맞춰 일정을 자동 배치하고 저장 직전 입력 변경을 감지했습니다.<br><br><sub>C# · WinForms · MySQL</sub></td>
</tr>
<tr>
<td align="center"><a href="https://www.youtube.com/watch?v=eWcBXXi4GRo"><strong>▶ 시연 영상 · 08:39</strong></a><br><a href="https://github.com/woozz-517/MiniFab#role">담당 업무</a> · <a href="https://github.com/woozz-517/MiniFab#history">개발 이력</a></td>
<td align="center"><a href="https://www.youtube.com/watch?v=IWfzISdm600"><strong>▶ 시연 영상 · 06:25</strong></a><br><a href="https://github.com/woozz-517/Manufacturing#role">담당 업무</a> · <a href="https://github.com/woozz-517/Manufacturing#history">개발 이력</a></td>
<td align="center"><a href="https://www.youtube.com/watch?v=cgF_cvMFdVg"><strong>▶ 시연 영상 · 04:34</strong></a><br><a href="https://github.com/woozz-517/TimeBudget#role">담당 업무</a> · <a href="https://github.com/woozz-517/TimeBudget#history">개발 이력</a></td>
</tr>
</table>

## 📂 추가 프로젝트

| 프로젝트 | 구현 내용 | 주요 기술 | 시연 영상 |
| --- | --- | --- | :---: |
| 📦 [FleetFlow](https://github.com/woozz-517/FleetFlow)<br>**C++·SFML 기반 다중 로봇 물류 자동화 시뮬레이터** | 물류 로봇 4대의 창고 시뮬레이터에서 재고 예약과 불합격품 대체 출고 구현 | C++17 · SFML | [▶&nbsp;01:55](https://www.youtube.com/watch?v=afay9RR7FGo "FleetFlow YouTube 시연 영상") |
| 🕹️ [PerfectPilot](https://github.com/woozz-517/PerfectPilot)<br>**Raspberry Pi 조종기와 TCP로 연동하는 3D 비행 게임** | 조종 입력을 TCP로 비행 게임에 보내고, 게임에서 받은 경고를 LED와 부저로 전달 | C# · Godot .NET · Raspberry Pi | [▶&nbsp;05:36](https://www.youtube.com/watch?v=7rziiV-6V5M "PerfectPilot YouTube 시연 영상") |
| 📈 [PipePressureTest](https://github.com/woozz-517/PipePressureTest)<br>**C#·WinForms 기반 반도체 장비 배관 압력 검사 시뮬레이터** | 배관 압력 검사의 조건 입력부터 판정과 이력 조회까지 재현 | C# · WinForms | [▶&nbsp;03:30](https://www.youtube.com/watch?v=Dp6Opb-wLLM "PipePressureTest YouTube 시연 영상") |

## 📚 교육 과정

2026년 6월부터 모블교육센터평생교육원에서 머신비전과 제조 장비 제어 소프트웨어 개발을 배우고 있습니다.

C 언어로 제어문, 함수, 배열, 포인터 등 프로그래밍 기초를 익혔습니다. C#으로는 자료구조와 WinForms 화면 개발, MySQL 연동을 실습했습니다. C++을 활용한 TCP 통신과 OpenCV 영상 처리, Python 기반 딥러닝도 배웠습니다.

**[📂 실습 코드 바로가기](https://github.com/woozz-517/Practice)**
