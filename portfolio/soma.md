---
layout: portfolio-detail
title: Soma 프로젝트
permalink: /portfolio/soma/
description: WebRTC 기반 3D 아바타 가상 오피스 Soma. 초기 개발부터 B2B 유료 런칭과 운영까지 참여해 UI 프레임워크, 온디바이스 얼굴 인식 재석 판정, C#과 네이티브 코드 연동, PC 런처 유지보수를 맡았습니다.
image: /images/portfolio/soma_image1.webp
---

<div class="portfolio-header">
  <h1>Soma - WebRTC 기반 3D 아바타 가상 오피스</h1>
</div>

<div class="portfolio-main-image">
  <img src="{{ '/images/portfolio/soma_image1.webp' | relative_url }}" alt="Soma 프로젝트 메인 이미지" width="600" height="600" fetchpriority="high" decoding="async">
</div>

<div class="project-section">
  <h2>프로젝트 개요</h2>

  <div class="project-details">
    <p><strong>개발 기간:</strong> 2021.04 - 2024.11</p>  
    <p><strong>개발 환경:</strong> Unity, C#, WebRTC(Agora SDK), Barracuda(ONNX), REST API, WebSocket, Objective-C, Electron, TypeScript, Python, Jira, ClickUp</p>
    <p><strong>플랫폼:</strong> Windows, macOS, Android, iOS</p>  
    <p><strong>개발 규모:</strong> 전체 8~15인 중 클라이언트 2~5인</p>
    <p><strong>담당 역할:</strong> 클라이언트 개발 · UI 프레임워크 설계 · 얼굴 인식 기능 설계·구현 · 네이티브 플러그인·PC 런처 유지보수</p>
  </div>

  <div class="project-description">
    <p>Unity 기반 3D 아바타 가상 오피스에 WebRTC 화상 통화를 결합한 재택근무 서비스로, 프로젝트 초기부터 재택근무를 도입하는 다수 기업 고객을 대상으로 한 B2B 유료 런칭과 운영까지 참여했습니다. Windows·macOS·Android·iOS를 지원하며, 사내 직원이 첫 사용자였기에 VOC와 피드백을 빠르게 반영하며 서비스를 개선했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>주요 기능 및 담당 업무</h2>

  <div class="feature-section">
    <h3>커뮤니케이션 시스템 (Agora SDK)</h3>
    <ul>
      <li>Agora SDK 기반 WebRTC 화상 통화에 화면 공유·유튜브·이미지 공유를 결합</li>
      <li>화상·화면 공유·유튜브·이미지 공유를 상태 패턴으로 나눠 공통 인터페이스로 관리해, 새 공유 방식을 기존 코드 수정 없이 상태 추가만으로 넣을 수 있게 구성</li>
      <li>SDK 콜백으로 웹캠·마이크·스피커의 목록·변경 이벤트와 접근 권한 처리</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>얼굴 인식 기반 재석 상태 감지 (온디바이스)</h3>
    <ul>
      <li>자리에 없는 사용자가 Active로 보이는 VOC를 해결하기 위해, PC는 경량 얼굴 검출 모델(BlazeFace, ONNX)을 Barracuda로 GPU 추론하고 모바일은 Agora 얼굴 인식을 쓰도록 플랫폼별 디텍터를 공통 인터페이스로 분리</li>
      <li>검출은 1초에 한 번으로 제한하고 연속 2회(모바일 5회) 확인으로 한 프레임 오탐을 방지</li>
      <li>모니터 사진으로 통과하던 문제는 얼굴 키포인트가 직전 결과와 완전히 같으면 사진으로 판정하는 규칙으로 차단</li>
      <li>모바일 카메라·PC 웹캠 영상을 판정용으로 서버에 보내지 않고 기기 안에서 판정하는 부분을 구현해, 자리 비움 표시 기능의 기반으로 사용</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>아키텍처 설계 및 UI 프레임워크 개발</h3>
    <ul>
      <li>스크립트 하나에 데이터·로직·UI 책임이 몰린 구조를 Reactive Programming(Rx) 기반 MVP 구조로 나누고, 제네릭 Presenter와 이벤트 스트림으로 UI 생명주기·상태 전환을 관리하는 UI 프레임워크 설계</li>
      <li>Scene 관리·서비스 계층으로 도메인과 프레젠테이션 로직 분리</li>
      <li>REST API 비동기 처리(타임아웃·재시도·파일 업로드)와, 서버 패킷을 타입별 객체로 만들어 해당 처리 로직으로 연결하는 패킷 라우터 구조 설계</li>
      <li>구조를 나누며 늘어나는 반복 코드는 코드 생성과 IDE 라이브 템플릿으로 줄이고, 사용자 이벤트 로깅 구조 설계</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>콘텐츠 및 UI/UX 개발</h3>
    <ul>
      <li>로그인·로비·대시보드·집중 모드·채팅·팀 관리 등 주요 콘텐츠 UI 개발</li>
      <li>디자인 시스템 기준의 재사용 컨트롤을 UI Kit로 에디터에 통합해 디자인 일관성을 유지하고 새 화면 개발 시간 단축</li>
      <li>DOTween을 활용한 UI 애니메이션</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>C#과 Windows C++ DLL·macOS Bundle 네이티브 연동</h3>
    <ul>
      <li>OS 알림: Windows는 WinToast 기반 오픈소스 C++ DLL을 포크해 extern "C" API로 수정하고, macOS는 UNUserNotificationCenter를 쓰는 Objective-C++ Bundle을 구현한 뒤 C#에서 각각 DllImport로 호출</li>
      <li>공통 인터페이스(INotificationManager)와 조건부 컴파일로 플랫폼 구현을 분리해 같은 인터페이스로 알림 제공</li>
      <li>macOS 화면 공유용 창 목록은 네이티브가 할당한 메모리를 C#에서 값 복사한 뒤 네이티브 해제 함수로 돌려주도록 처리</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>크로스 플랫폼 권한 대응 및 최적화</h3>
    <ul>
      <li>카메라·마이크·화면 녹화·OS 알림 권한을 Windows(레지스트리 확인)·macOS·iOS별 네이티브 연동으로 확인해, 거부 상태면 안내 후 시스템 설정으로 이동하고 미결정 상태면 권한을 요청</li>
      <li>기기 사양을 벤치마크로 판정해 그래픽 품질 자동 설정</li>
      <li>이미지 로컬 캐시에 MD5 해시 기반 중복 제거와 만료 캐시 자동 정리를 적용해 네트워크 트래픽을 줄이고 오프라인 사용성 개선</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>Electron·TypeScript PC 런처 유지보수·리팩토링</h3>
    <ul>
      <li>외주로 만든 PC 런처를 이어받아 딥링크(키 검증) 기반 로그인 인증과 토큰 검증·만료 전 자동 갱신·로그아웃 처리 구현</li>
      <li>메인·렌더러 프로세스가 주고받던 IPC 이벤트 이름을 기능별 상수 모듈로 모아 TypeScript 컴파일 단계에서 검증되게 정리</li>
      <li>Unity 클라이언트가 런처를 통해 OS 알림을 띄우는 IPC 메시지(IpcNotification) 추가, 로그인 전에도 런처 업데이트 알림이 보이도록 다운로드·설치 안내 흐름 개선</li>
    </ul>
  </div>
</div>

<div class="project-section">
  <h2>주요 성과</h2>
  <ul>
    <li>재택근무를 도입하는 다수의 기업 고객을 대상으로 B2B 유료 서비스 런칭</li>
    <li>실사용자 피드백을 기반으로 기능을 개선하고 운영 안정화</li>
    <li>PC·모바일 4개 플랫폼 동시 지원</li>
  </ul>
</div>

<div class="project-section">
  <h2>주요 기술 적용 경험</h2>

  <div class="challenge-section">
    <h3>화면 공유 시스템</h3>
    <p>Agora SDK로 전체 화면·특정 앱 창·웹캠 화면 공유를 구현하고, 이미지·유튜브·화이트보드 등 여러 콘텐츠를 공유하는 시스템을 만들었습니다. 공유 화면을 3D 오브젝트 위에 띄우는 상호작용도 구현했으며, 새 공유 방식은 기존 코드 수정 없이 추가할 수 있게 설계했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>온디바이스 얼굴 인식 재석 감지</h3>
    <p>Agora의 얼굴 인식은 모바일 SDK에만 있어 PC용 방법이 따로 필요했습니다. 클라우드 추론은 영상 전송에 따른 개인정보·비용 문제가 있어, 추가 네이티브 라이브러리 없이 Unity 안에서 GPU로 추론할 수 있는 Barracuda와 경량 얼굴 검출 모델(BlazeFace)을 골랐습니다. 1초에 한 번만 추론하고 연속 2회(모바일 5회) 확인으로 오탐을 막았으며, 판정용 영상은 서버에 보내지 않았습니다. 모니터 사진으로 통과하던 문제는 얼굴 키포인트 6개가 직전 결과와 완전히 같으면 사진으로 판정하는 규칙으로 추가 모델 없이 막았고, 이 판정은 이후 단계적 자리 비움 표시 기능의 기반이 됐습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>C#과 네이티브 코드 연동</h3>
    <p>Unity에서 OS 알림을 띄우기 위해 Windows는 WinToast 기반 오픈소스 C++ DLL을 포크해 extern "C" export(Initialize, ShowToast)와 앱 이름 기반 초기화로 수정했고, macOS는 UNUserNotificationCenter를 쓰는 Objective-C++ Bundle을 구현했습니다. C#에서는 DLL과 Bundle의 API를 각각 DllImport로 선언하고, 공통 인터페이스와 조건부 컴파일로 플랫폼 구현을 분리했습니다. macOS 화면 공유용 창 목록은 CGWindowListCopyWindowInfo로 수집하는데, 네이티브 코드가 할당한 메모리는 C#의 가비지 컬렉터가 해제하지 못하므로 C#에서 값을 복사한 뒤 네이티브 해제 함수를 호출해 누수 없이 돌려주도록 했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>프로젝트 회고 및 배운 점</h2>

  <div class="reflection-content">
    <p>게임 엔진으로 업무용 서비스를 만든다는 접근에 처음에는 의구심도 있었지만, 사내 직원을 첫 사용자로 삼아 실제 업무 환경에서 테스트하고 피드백을 모으며 아바타 조작·인터랙션 같은 게임적 요소와 화면 공유·화상 회의 같은 업무 기능을 자연스럽게 융합할 수 있었습니다.</p>

    <p>OS별 네이티브 기능(권한, 알림, 창 정보)을 통합하며 플랫폼 지식을 넓혔고, 런처 유지보수로 Electron·TypeScript까지 경험의 폭을 넓혔습니다.</p>
  </div>
</div>

<div class="portfolio-media-gallery">
  <h2>미디어 갤러리</h2>
  

  <div class="image-gallery">
    <h3>기능 스크린샷</h3>
    <div class="gallery-grid">
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/soma_image2.webp' | relative_url }}" alt="커뮤니케이션 시스템" width="1466" height="769" loading="lazy" decoding="async">
        <p>커뮤니케이션 시스템</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/soma_image3.webp' | relative_url }}" alt="화면 공유 ux" width="605" height="341" loading="lazy" decoding="async">
        <p>화면 공유 ux</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/soma_image4.webp' | relative_url }}" alt="로비 아바타 선택" width="1600" height="901" loading="lazy" decoding="async">
        <p>로비 아바타 선택</p>
      </div>
    </div>
  </div>
<div class="video-container">
    <h3>프로젝트 소개 영상</h3>
    <div class="video-embed">
      <iframe src="https://www.youtube.com/embed/7iLVSo0nUUU?si=4zMUr9jXgQ1OC8h6" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>
  </div>
</div>

<div class="portfolio-nav">
  <a href="{{ '/portfolio/digital_twin/' | relative_url }}">← 디지털 트윈 건물 관제</a>
  <a href="{{ '/portfolio/' | relative_url }}">프로젝트 목록</a>
  <a href="{{ '/portfolio/zigbang/' | relative_url }}">직방 3D 단지 투어 →</a>
</div>
