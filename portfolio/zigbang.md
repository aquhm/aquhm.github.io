---
layout: portfolio-detail
title: 직방 3D 단지 투어
permalink: /portfolio/zigbang/
description: React Native 기반 직방 앱에 Unity 모듈을 연동한 3D 아파트 단지 투어. UI/UX 개선, 매물 데이터 연동과 비동기 요청 취소, Material Pooling·Culling 기반 모바일 성능 최적화를 담당했습니다.
image: /images/portfolio/zigbang_image2.webp
---

<div class="portfolio-header">
  <h1>직방 3D 단지 투어 - 실감형 부동산 가상 투어</h1>
</div>

<div class="portfolio-main-image">
  <img src="{{ '/images/portfolio/zigbang_image2.webp' | relative_url }}" alt="직방 3D 단지 투어 메인 이미지" width="737" height="1479" fetchpriority="high" decoding="async">
</div>

<div class="project-section">
  <h2>프로젝트 개요</h2>

  <div class="project-details">
    <p><strong>개발 기간:</strong> 2020.11 - 2021.04</p>  
    <p><strong>개발 환경:</strong> Unity, C#, React Native 연동, REST API, GitHub, Jira</p>
    <p><strong>플랫폼:</strong> Android, iOS</p>
    <p><strong>개발 규모:</strong> 전체 6인 중 클라이언트 3~4인</p>
    <p><strong>담당 역할:</strong> UI/UX 개발 · 모바일 성능 최적화</p>
  </div>

  <div class="project-description">
    <p>React Native 기반 직방 앱에 Unity Engine을 모듈로 연동해 아파트 단지를 3D로 둘러보는 서비스입니다. 사용자 경험 개선과 서비스 안정화에 주력했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>주요 기능 및 담당 업무</h2>

  <div class="feature-section">
    <h3>UI/UX 개발 및 연출</h3>
    <ul>
      <li>Unity UI(UGUI) 기반 전체 UI 시스템 개선과 연출 작업</li>
      <li>REST API로 받은 매물 메타데이터를 3D 단지 위에 시각화</li>
      <li>로컬 캐시로 첫 사용자에게만 보이는 온보딩 튜토리얼 구현</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>매물 데이터 연동과 비동기 요청 취소</h3>
    <ul>
      <li>매물 시세·공시가격 API 연동</li>
      <li>응답이 늦으면 이전 요청의 결과가 뒤늦게 도착해 화면 상태가 꼬이던 문제를, 요청마다 CancellationToken을 두어 새 요청 전에 이전 요청을 취소하는 비동기 처리로 해결</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>모바일 성능 최적화</h3>
    <ul>
      <li>건물 객체에 쓰이는 재질(Material)을 매번 만들지 않고 모아 두었다가 재사용(Pooling)해 객체 생성 지연과 메모리 사용 감소</li>
      <li>화면에 보이지 않는 단지 주변 건물은 그리지 않도록(Culling) 처리해 렌더링 부담 감소</li>
      <li>폴더블 기기에서 해상도가 바뀔 때 화면 출력용 텍스처를 다시 만들도록 대응</li>
    </ul>
  </div>
</div>

<div class="project-section">
  <h2>주요 성과</h2>
  <ul>
    <li>서비스 런칭 및 런칭 후 안정화에 기여</li>
    <li>재질 재사용(Pooling)·보이지 않는 건물 렌더링 생략(Culling)으로 모바일 환경 성능 최적화</li>
    <li>실제 매물 정보와 3D 시뮬레이션 통합 구현</li>
  </ul>
</div>

<div class="project-section">
  <h2>주요 기술 적용 경험</h2>

  <div class="challenge-section">
    <h3>모바일 환경 최적화</h3>
    <p>단지마다 건물 객체와 주변 건물이 많아 모바일에서 객체 생성 지연과 렌더링 부담이 컸습니다. Material Pooling으로 생성 지연을 줄이고, 화면 밖 주변 건물을 컬링해 렌더링 부담을 낮춰 객체 생성 지연과 메모리 사용, 렌더링 부담을 함께 줄였습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>폴더블 기기 대응</h3>
    <p>화면이 접히고 펼쳐질 때 해상도가 바뀌며 렌더 텍스처가 맞지 않는 문제를, 해상도 변경 이벤트를 감지해 렌더 텍스처를 다시 생성하는 방식으로 해결했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>프로젝트 회고 및 배운 점</h2>

  <div class="reflection-content">
    <p>게임 엔진 기술을 부동산이라는 실용적인 도메인에 적용한 경험이었습니다.</p>
    <p>짧은 기간에 완성도를 높이기 위해 팀원들과 긴밀하게 협업한 것이 런칭의 핵심이었습니다.</p>
  </div>
</div>

<div class="portfolio-media-gallery">
  <h2>미디어 갤러리</h2>
  <div class="image-gallery">
    <h3>기능 스크린샷</h3>
    <div class="gallery-grid">
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/zigbang_image1.webp' | relative_url }}" alt="호 상세 뷰" width="743" height="1408" loading="lazy" decoding="async">
        <p>호 상세 뷰</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/zigbang_image3.webp' | relative_url }}" alt="전경 뷰" width="737" height="1522" loading="lazy" decoding="async">
        <p>전경 뷰</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/zigbang_image4.webp' | relative_url }}" alt="매물정보 시각화" width="402" height="866" loading="lazy" decoding="async">
        <p>매물정보 시각화</p>
      </div>
    </div>
  </div>
  <div class="video-container">
    <h3>프로젝트 소개 영상</h3>
    <div class="video-embed">
      <iframe src="https://www.youtube.com/embed/Wtx45Vvjse4?si=nk1xs0PIVl2y_A99" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
    </div>
  </div>
</div>

<div class="portfolio-nav">
  <a href="{{ '/portfolio/soma/' | relative_url }}">← Soma</a>
  <a href="{{ '/portfolio/' | relative_url }}">프로젝트 목록</a>
  <a href="{{ '/portfolio/makers_games/' | relative_url }}">쿼터뷰 모바일 전략 시뮬레이션 →</a>
</div>
