---
layout: portfolio-detail
title: 이카루스 온라인
permalink: /portfolio/icarus/
description: PC 3D MMORPG 이카루스 온라인의 북미 런칭 프로젝트. 넥슨(Nexon America) 플랫폼 연동, 넥슨 게임 런처 SDK와 연동한 멀티스레드 패치 CLI, 서비스 안정화와 북미 대응 기능 개발을 담당했습니다.
image: /images/portfolio/icarus_image4.webp
---

<div class="portfolio-header">
  <h1>이카루스 온라인 - 북미 런칭 프로젝트</h1>  
</div>

<div class="portfolio-main-image">
  <img src="{{ '/images/portfolio/icarus_image4.webp' | relative_url }}" alt="이카루스 온라인 메인 이미지" width="1024" height="769" fetchpriority="high" decoding="async">
</div>

<div class="project-section">
  <h2>프로젝트 개요</h2>

  <div class="project-details">
    <p><strong>개발 기간:</strong> 2015.10 - 2018.01</p>
    <p><strong>개발 환경:</strong> C++, STL, CryEngine3, WinAPI, MFC, ActionScript 3.0, Scaleform 4.0, Visual Studio, SVN, Mantis</p>  
    <p><strong>플랫폼:</strong> Windows</p>  
    <p><strong>개발 규모:</strong> 전체 70~75인 중 클라이언트 6~8인</p>
    <p><strong>담당 역할:</strong> 북미 런칭 TF · 패치 CLI 단독 설계·구현 · 클라이언트 기능 개발</p>
  </div>

  <div class="project-description">
    <p>국내에서 서비스 중이던 PC MMORPG를 대형 게임사 넥슨(Nexon America)이 북미에 퍼블리싱하게 되어 북미 런칭 TF에 합류했습니다. 넥슨 플랫폼(로그인·런처) 연동, 대용량 패치 시스템, 서비스 안정화와 북미 대상 클라이언트 기능 개발을 담당했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>주요 기능 및 담당 업무</h2>

  <div class="feature-section">
    <h3>넥슨 게임 런처 SDK 연동 멀티스레드 패치 CLI 단독 설계·구현</h3>
    <ul>
      <li>북미 서비스 런칭에 맞춰 넥슨 게임 런처 SDK와 연동해야 했는데 런처의 기본 패처는 파일 단위 교체만 지원해, 런처가 호출하는 C++ 패치 CLI를 만들어 약 9만 개 리소스가 묶인 pak 내부를 바뀐 파일만 갱신</li>
      <li>패치 CLI가 변경분을 추리고 진행률·결과를 런처에 알리며, pak 갱신은 엔진 pak DLL을 수정한 뒤 CLI에서 그 API를 호출하도록 연동</li>
      <li>싱글 스레드였던 다운로드·압축 해제를 코어 수만큼의 워커 스레드로 병렬화하고, 스레드 안전하지 않은 pak 쓰기만 RAII 스코프 락으로 직렬화</li>
      <li>크래시 시 미니덤프(MiniDumpWriteDump)를 자동으로 남겨 사용자 PC 오류도 원인을 추적할 수 있게 구성</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>서비스 안정화</h3>
    <ul>
      <li>네트워크 끊김 자동 복구: 소켓 종료 코드(WSA 10053/10054)로 복구 가능한 끊김을 분류해 입력·이동을 잠그고, 로비 서버 재인증 후 게임 서버로 자동 복귀</li>
      <li>pak 용량 초과 패치 문제 해결: 엔진 pak DLL의 아카이브 쓰기 경로에서 pak 크기를 확인해, 용량 기준을 넘는 새 파일은 확장 pak에 기록하도록 수정</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>북미 대응 기능 및 콘텐츠</h3>
    <ul>
      <li>넥슨(Nexon America) 계정 로그인·플랫폼 연동</li>
      <li>마우스 조준형 전투 조작(액션 모드): 기존 자동 타겟 시스템을 확장해 대상 자동 선택·고정과 UI 활성 상태와의 입력 우선순위 구현</li>
      <li>PC 사양 판정과 저사양 모드: CPU·GPU 이름을 벤치마크 점수 테이블과 매칭해 사양을 판정하고, 기준에 못 미치는 사용자에게 저사양 설정 안내</li>
      <li>UI 크기 조절·퀘스트 네비게이션 등 북미 대상 UI/UX와 이용자 간 대전(PvP)·협력(PvE) 콘텐츠 개발</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>Excel COM 기반 로컬라이징 도구</h3>
    <ul>
      <li>번역 엑셀을 키 기준으로 비교해 바뀐 행만 통합 파일에 병합하고(사전 점검 모드, 변경 전후 로그, 중복 키 경고) 게임용 바이너리로 내보내는 MFC 도구에서, 큰 파일이 느려지던 서드파티 라이브러리 평가판을 Excel COM 자동화로 교체</li>
      <li>게임 쪽에서는 긴 영문을 위한 문자열 길이 제한 완화와 치환 키 충돌 버그를 수정하고, 국가별 텍스트·이미지 리소스 자동 교체 구현</li>
    </ul>
  </div>
</div>

<div class="project-section">
  <h2>주요 성과</h2>
  <ul>
    <li>멀티스레드 패치 시스템으로 약 9만 개 파일 규모의 패치를 안정적으로 배포</li>
    <li>서비스 중 발견된 패처 문제를 직접 고치며 설치·업데이트 안정화</li>
    <li>북미 퍼블리셔 넥슨의 플랫폼 연동과 북미 대응 기능 개발로 북미 서비스 런칭에 기여</li>
  </ul>
</div>

<div class="project-section">
  <h2>주요 기술 적용 경험</h2>

  <div class="challenge-section">
    <h3>패치 CLI와 엔진 DLL 연동</h3>
    <p>넥슨 게임 런처가 명령 인자로 CDN 주소와 설치 경로를 넘겨 실행하는 C++ 패치 CLI를 단독으로 만들었습니다. 진행률은 JSON으로, 결과는 종료 코드로 런처에 알리고, pak 내부 갱신은 엔진 쪽 pak DLL을 수정·업데이트한 뒤 CLI가 그 C API를 LoadLibrary·GetProcAddress로 호출하게 했습니다. 병렬로 돌릴 구간(다운로드·압축 해제)과 직렬이어야 하는 구간(pak 쓰기)을 먼저 나눈 뒤, 다운로드·압축 해제는 코어 수만큼의 워커 스레드로 병렬화하고 pak 쓰기만 RAII 스코프 락으로 직렬화했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>CryPack 파일 분할 패치</h3>
    <p>pak 파일이 용량 기준을 넘으면 패치가 막히는 문제가 있었습니다. 엔진 pak DLL의 아카이브 쓰기 경로에서 pak 크기를 확인해 기준을 넘는 새 파일은 확장 pak에 기록하도록 고쳤고, 분할 여부는 CLI가 호출하는 DLL API와 설정으로 제어했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>네트워크 끊김 자동 복구</h3>
    <p>끊길 때마다 로비 화면을 거쳐 게임에 다시 들어와야 하던 흐름을 바꿨습니다. 소켓 종료 코드(WSA 10053/10054)로 복구 가능한 끊김을 분류해 입력·이동을 잠그고, 로비 서버 재인증 후 게임 서버로 자동 복귀하는 흐름을 C++로 구현했습니다. 재시도는 2초 간격 최대 30회로, 복귀 제한 시간은 일반 상황과 맵 이동 중으로 나눴고, 서버 설정으로 기능을 켜고 끌 수 있게 했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>액션 모드 타게팅·입력 처리</h3>
    <p>마우스로 조준하는 전투 조작을 위해 기존 자동 타겟 시스템을 확장해 타겟 고정, 탑승 중 타겟 획득·해제 거리 분리, UI 활성 상태와의 입력 우선순위를 구현했습니다. 전투·입력·UI·옵션 코드에 걸친 변경은 기능 플래그로 분리해, 북미 서비스용 액션 전투 모드를 기존 클릭 조작과 함께 제공했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>PC 사양 판정과 저사양 모드</h3>
    <p>CPU·GPU 이름을 정규화해 벤치마크 점수 테이블과 매칭하고, 테이블에 없는 장비는 VRAM·코어 수로 대체 판정했습니다. 기준에 못 미치는 사용자에게 최초 1회 안내해 저사양 설정을 고를 수 있게 했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>프로젝트 회고 및 배운 점</h2>

  <div class="reflection-content">
    <p>이카루스 온라인의 북미 런칭 TF에 합류해 글로벌 서비스 준비 과정을 경험했습니다.</p>

    <p>멀티스레드 패치 CLI를 만들며 네트워크 프로그래밍과 멀티스레딩을 깊이 다뤘고, 싱글 스레드였던 첫 버전부터 서비스 중 발견된 문제를 직접 고치며 계속 개선했습니다.</p>

    <p>퍼블리셔 넥슨과 협업하며 지역별 이용자 요구를 반영하는 글로벌 서비스 개발을 이해하게 되었습니다.</p>
  </div>
</div>

<div class="portfolio-media-gallery">
  <h2>미디어 갤러리</h2>
  

  <div class="image-gallery">
    <h3>기능 스크린샷</h3>
    <div class="gallery-grid">
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/icarus_image2.webp' | relative_url }}" alt="펠로우 소환수" width="1440" height="901" loading="lazy" decoding="async">
        <p>펠로우 소환수</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/icarus_image3.webp' | relative_url }}" alt="로비 캐릭터 선택" width="1599" height="896" loading="lazy" decoding="async">
        <p>로비 캐릭터 선택</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/icarus_image1.webp' | relative_url }}" alt="거점 콘텐츠" width="822" height="406" loading="lazy" decoding="async">
        <p>거점 콘텐츠</p>
      </div>
    </div>
  </div>
  <div class="video-container">
    <h3>프로젝트 소개 영상</h3>
    <div class="video-embed">
      <iframe src="https://www.youtube.com/embed/1mp1ZvCoS40?si=gyy_ZvbtjOkVKG8S" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>
  </div>
</div>

<div class="portfolio-nav">
  <a href="{{ '/portfolio/makers_games/' | relative_url }}">← 쿼터뷰 모바일 전략 시뮬레이션</a>
  <a href="{{ '/portfolio/' | relative_url }}">프로젝트 목록</a>
  <a href="{{ '/portfolio/iris/' | relative_url }}">아이리스 온라인 →</a>
</div>
