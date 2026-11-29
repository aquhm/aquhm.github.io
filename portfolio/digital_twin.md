---
layout: portfolio-detail
title: 디지털 트윈 건물 관제 시스템
permalink: /portfolio/digital_twin/
description: 건물 내외부를 디지털 트윈으로 구현해 시설물 상태와 알림을 실시간으로 관제하는 Unity SI 프로젝트. 서버 상태와 관계없이 개발·시연할 수 있는 데이터 통신 구조와 고객 현장별 구성·빌드 자동화 도구(Service Builder)를 설계했습니다.
image: /images/portfolio/digital_twin_image1.webp
---

<div class="portfolio-header">
  <h1>디지털 트윈 건물 관제 시스템</h1>
</div>

<div class="portfolio-main-image">
  <img src="{{ '/images/portfolio/digital_twin_image1.webp' | relative_url }}" alt="디지털 트윈 건물 관제 시스템" width="1000" height="750" fetchpriority="high" decoding="async">
</div>

<div class="project-section">
  <h2>프로젝트 개요</h2>

  <div class="project-details">
    <p><strong>개발 기간:</strong> 2025.08 - 진행 중 (이에이트)</p>
    <p><strong>개발 환경:</strong> Unity, C#, Kafka, REST API, JSON, Visual Scripting, Git, Visual Studio, Rider, Claude Code</p>
    <p><strong>플랫폼:</strong> Windows</p>
    <p><strong>개발 규모:</strong> 전체 10~12인 중 클라이언트 4~6인</p>
    <p><strong>담당 역할:</strong> 클라이언트 개발 · 클라이언트 아키텍처 설계 · 빌드·구성 자동화 도구 개발</p>
  </div>

  <div class="project-description">
    <p>건물 내외부를 디지털 트윈으로 구현해 시설물 상태와 알림을 Kafka·REST API로 받아 3D 공간에 실시간으로 보여 주는 관제 SI 시스템입니다. 백엔드 개발 상황이나 현장 네트워크 환경과 관계없이 개발·시연할 수 있는 데이터 통신 구조를 만드는 데 주력했습니다.</p>
    <p>고객 현장마다 건물·설비·API 구성이 달라, 여러 현장을 하나의 코드로 운영할 수 있도록 현장 구성부터 빌드까지 자동화하는 에디터 도구(Service Builder)도 개발했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>주요 기능 및 담당 업무</h2>

  <div class="feature-section">
    <h3>서버 상태와 관계없이 개발·시연할 수 있는 데이터 통신 구조</h3>
    <ul>
      <li>REST API 통신 로직을 Command 패턴으로 추상화해, 데이터 소스(Remote API / Local File)와 관계없이 같은 인터페이스로 실행</li>
      <li>서버 점검·오프라인 시연처럼 통신이 안 되는 상황에 대비해, 실시간 통신으로 받은 JSON을 로컬에 캐싱하고 필요할 때 쓰는 Fallback 구현</li>
      <li>JSON Config 값 하나로 실시간 모드와 캐시 모드를 전환해 시연·테스트 안정성 확보</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>고객 현장별 구성·빌드 자동화 도구 (Service Builder)</h3>
    <ul>
      <li>현장이 늘 때마다 코드에 쌓이던 현장별 분기를 코드 대신 현장별 설정 데이터(Unity ScriptableObject)로 분리해, 코드 수정 없이 설정만으로 신규 현장을 구성하는 구조 설계</li>
      <li>매니저 배치·데이터 준비·환경 설정 파일 생성·현장별 빌드를 버튼 하나로 일괄 수행 (빌드한 커밋 정보 기록)</li>
      <li>에디터 없이 명령줄로도 실행할 수 있게 해 CI 서버에서도 같은 빌드를 실행</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>디지털 트윈 데이터 사전 생성(베이크)과 공간 조회 개선</h3>
    <ul>
      <li>객체 약 2만 4천 개 규모 에디터 베이크(데이터 사전 생성)의 병목을 단계별 계측으로 찾아 사전 조회 방식으로 바꿔, 베이크 시간을 210초에서 40초로 약 80% 단축</li>
      <li>매번 전체를 훑던 공간별 객체 조회를 구간 표·이진 탐색 색인으로 재설계해 호출당 약 0.9 ms에서 1 µs 미만으로 개선</li>
      <li>세 설계안 벤치마크와 전수 비교로 결과가 같음을 검증한 뒤 공용 코어에 반영해 다른 프로젝트에도 적용</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>디지털 트윈 데이터 연동 및 시각화</h3>
    <ul>
      <li>시설물 상태와 알림 정보를 Kafka, REST API로 받아 3D 공간에 실시간으로 시각화</li>
      <li>비동기 처리와 Reactive Programming으로 여러 경로의 수신 데이터 처리와 UI 반영 구조 개선</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>Visual Scripting 기반 개발 생산성 향상</h3>
    <ul>
      <li>Visual Scripting 환경을 구축해 3D 오브젝트 인터랙션과 UI 연동 로직을 컴포넌트화</li>
      <li>반복되는 UI 상호작용·시나리오 로직을 Instruction Command 단위로 구성해 프로토타이핑·수정 시간 단축</li>
      <li>GUI로 설정한 로직(Visual Scripting SDK)의 값을 문자열 키로 다루던 코드를, 값과 타입별 Get/Set 접근 코드를 자동 생성하는 방식으로 바꿔 런타임 오타 오류와 수작업 동기화를 없애고 IDE 자동완성·컴파일 단계 검증 확보</li>
    </ul>
  </div>
</div>

<div class="project-section">
  <h2>주요 성과</h2>
  <ul>
    <li>국내 대형 전자 제조사 건물 3개 현장을 디지털 트윈으로 구축해 실시간 관제에 적용</li>
    <li>신규 현장 추가를 코드 수정 없이 설정 추가만으로 처리하는 구조 확보</li>
    <li>에디터 베이크 시간 약 80% 단축(210초에서 40초), 공간별 객체 조회 호출당 약 0.9 ms에서 1 µs 미만으로 개선</li>
    <li>백엔드 의존성을 분리해 서버·네트워크 상태와 무관한 개발·시연·테스트 환경 구축</li>
  </ul>
</div>

<div class="project-section">
  <h2>주요 기술 적용 경험</h2>

  <div class="challenge-section">
    <h3>백엔드와 분리된 하이브리드 데이터 통신</h3>
    <p>백엔드는 늘 클라이언트와 함께 개발 중이고 시연 현장의 네트워크는 통제할 수 없어서, 서버 준비나 현장 연결 상태 때문에 시연이 무너지는 상황을 구조적으로 막고자 했습니다. 데이터 소스를 Command 패턴으로 추상화해 Remote API와 로컬 캐시가 같은 인터페이스로 실행되게 하고, 실시간 응답을 로컬에 쌓아 서버가 내려가도 마지막 데이터로 전체 흐름이 동작하게 했습니다. 모드 전환은 설정 파일 하나로 처리해 백엔드 일정과 관계없이 개발과 시연을 이어갈 수 있었습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>설정 기반 다중 현장 구조</h3>
    <p>현장이 늘수록 분기문이 코드 곳곳에 퍼지는 문제를 막기 위해 분기를 코드가 아닌 설정으로 옮겼습니다. 현장별 구성을 설정 데이터에 담고 활성 현장은 한 곳에서만 관리해 모든 서브시스템이 같은 값을 참조하게 했으며, 배치·데이터 준비·환경 설정·빌드를 버튼 하나로 묶어 신규 현장 추가가 설정 작성과 데이터 준비만으로 끝나게 했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>계측으로 시작한 베이크·조회 개선</h3>
    <p>베이크가 3분 30초씩 걸리자 감으로 고치지 않고 단계별 계측부터 넣었습니다. 시간의 약 80%가 메타데이터 순차 비교 한 구간에 몰려 있어 사전 조회 방식으로 바꿨고, 공간 조회는 세 가지 색인 설계안을 같은 조건에서 비교해 구간 표와 이진 탐색 방식을 골랐습니다. 결과가 이전과 같은지 전수 비교로 확인한 뒤 공용 코어에 반영했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>프로젝트 회고 및 배운 점</h2>

  <div class="reflection-content">
    <p>반복 작업을 도구로 해소하는 데 특히 공을 들인 프로젝트입니다. 보일러플레이트는 코드 생성으로, 반복되는 세팅은 에디터 도구로 바꿨습니다. 실제 서버처럼 동작하는 테스트 에뮬레이터를 만들어 백엔드 일정과 관계없이 안정성을 검증했고, Claude·Codex 같은 AI 에이전트를 개발 과정에 적극 활용해 작업 효율을 높였습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>함께 진행한 프로젝트: 브라우저 원격 렌더링 공용 런처</h2>

  <div class="project-details">
    <p><strong>개발 환경:</strong> C#(.NET Framework 4.8), WebRTC, Node.js, TypeScript, Unreal Engine 5.8(Pixel Streaming 2), Unity 6000.3(Render Streaming), Inno Setup, PowerShell, Claude Code</p>
    <p><strong>플랫폼:</strong> Windows</p>
    <p><strong>담당 역할:</strong> C# 공용 런처·설치·업데이트 체계 설계·구현</p>
  </div>

  <div class="project-description">
    <p>사용자 PC의 언리얼·유니티 앱을 창 없이 실행하고, 영상을 같은 PC의 웹 브라우저에 WebRTC로 표시하는 시스템입니다.</p>
  </div>

  <div class="feature-section">
    <h3>엔진 무관 C# 공용 런처와 웹 실행 흐름</h3>
    <ul>
      <li>런처를 Windows 레지스트리에 URL 프로토콜로 등록해, 웹 버튼 하나로 설치 확인·다운로드·실행·WebRTC 영상 표시까지 잇는 C# 런처 설계</li>
      <li>매니페스트 기반 버전 비교와 SHA-256 검증으로 업데이트</li>
      <li>Job Object로 종료 시 자식 프로세스가 남지 않게 하고, 로컬 서버는 127.0.0.1로만 열도록 구성</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>결과</h3>
    <ul>
      <li>런처를 한 번만 설치하면 이후에는 웹 버튼만으로 배포 서버에서 언리얼·유니티 빌드를 받아 설치·업데이트</li>
      <li>사용자 PC의 GPU로 렌더링한 고품질 3D 화면을 별도 앱 창 없이 브라우저에서 바로 사용</li>
      <li>관리자 권한 없이 동작하며, 엔진 조합과 관계없이 최대 2개 세션을 동시에 실행</li>
    </ul>
  </div>
</div>

<div class="portfolio-nav">
  <a href="{{ '/portfolio/' | relative_url }}">프로젝트 목록</a>
  <a href="{{ '/portfolio/soma/' | relative_url }}">Soma →</a>
</div>
