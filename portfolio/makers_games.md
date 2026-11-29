---
layout: portfolio-detail
title: 쿼터뷰 모바일 전략 시뮬레이션
permalink: /portfolio/makers_games/
description: 쿼터뷰 방식 모바일 전략 시뮬레이션 게임 Conquest of Arkland(ProjectR). 초기 개발부터 소프트 런칭까지 참여해, 장르 전환 이후 성장 콘텐츠 클라이언트와 반복 작업을 줄이는 개발 도구를 만들었습니다.
image: /images/portfolio/maker_image1.webp
---

<div class="portfolio-header">
  <h1>Conquest of Arkland (ProjectR) - 쿼터뷰 모바일 전략 시뮬레이션</h1>
</div>

<div class="portfolio-main-image">
  <img src="{{ '/images/portfolio/maker_image1.webp' | relative_url }}" alt="쿼터뷰 모바일 전략 시뮬레이션 메인 이미지" width="1600" height="778" fetchpriority="high" decoding="async">
</div>

<div class="project-section">
  <h2>프로젝트 개요</h2>

  <div class="project-details">
    <p><strong>개발 기간:</strong> 2018.01 - 2020.10</p>
    <p><strong>개발 환경:</strong> Unity, C#, Unity Editor, XML, VBA, REST API, GitHub, Jira</p>
    <p><strong>플랫폼:</strong> Android, iOS</p>
    <p><strong>개발 규모:</strong> 전체 25~30인 중 클라이언트 6인</p>
    <p><strong>담당 역할:</strong> 성장 콘텐츠 클라이언트 개발 · 개발 도구 제작</p>
  </div>

  <div class="project-description">
    <p>쿼터뷰 방식 모바일 전략 시뮬레이션(SLG) 게임의 초기 개발부터 소프트 런칭까지 참여했습니다. 개발 중반 장르가 바뀐 뒤에는 건물·병사·연구 등 성장 콘텐츠의 클라이언트와 개발 도구를 만들었습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>주요 기능 및 담당 업무</h2>

  <div class="feature-section">
    <h3>장르 전환 대응과 성장 콘텐츠 클라이언트 개발</h3>
    <ul>
      <li>개발 중반(2019.04) 게임 방향이 영웅 전투 중심에서 영지 건설·부대 운영 중심으로 바뀌자, 쓰이지 않게 된 클라이언트 코드를 정리하고 UI 프레임워크 이전(NGUI에서 UGUI로)에 참여</li>
      <li>건물 건설·레벨업·철거, 병사 훈련·치료, 가속 아이템 기능을 맡아, 데이터 변경 이벤트로 기능별 로직과 UI를 나누는 MVC 방식 구조로 리팩토링하며 개발</li>
      <li>여러 성장 요소의 효과를 합산하는 계산 모듈 4종과 171가지 능력치를 한곳에서 계산해 보여 주는 기능 구현</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>콘텐츠 시스템 개발</h3>
    <ul>
      <li>장르 전환 전후로 성장·전투·소셜(길드형 단체) 콘텐츠와 상점·인벤토리 같은 재화 시스템의 클라이언트 개발</li>
      <li>항목이 많은 목록 화면은 코루틴으로 UI 생성을 여러 프레임에 분산(프레임당 30ms 예산)해 진입 시 프레임 드롭에 대응</li>
    </ul>
  </div>

  <div class="feature-section">
    <h3>개발 도구로 반복 작업 줄이기</h3>
    <ul>
      <li>UI 코드가 화면 요소를 이름으로 찾아 프리팹 이름이 어긋나면 화면이 깨지는 문제를 막으려고, 코드에 쓰인 UI 이름과 프리팹 오브젝트를 나란히 비교·수정하는 Unity 에디터 창 제작</li>
      <li>다국어화를 위해 모든 UI 프리팹 문구를 찾아 번역 키를 만들고 일괄 치환하는 도구(LocaleKeyConverter) 제작, 번역 키 3,797개를 자동 생성해 프리팹에 반영</li>
      <li>기획 엑셀 49종에 버튼 하나로 XML을 만드는 VBA 매크로를 적용해 기획 데이터 반영을 엑셀 안의 버튼 한 번으로 단축</li>
    </ul>
  </div>
</div>

<div class="project-section">
  <h2>주요 성과</h2>
  <ul>
    <li>초기 개발부터 소프트 런칭까지 클라이언트 기능 개발 참여</li>
    <li>장르 전환 이후 건물·병사·연구 등 성장 콘텐츠 클라이언트를 주도 개발</li>
    <li>Unity 에디터 창·다국어 키 변환 도구(번역 키 3,797개)·VBA 매크로로 UI·다국어·기획 데이터 반복 작업 자동화</li>
  </ul>
</div>

<div class="project-section">
  <h2>주요 기술 적용 경험</h2>

  <div class="challenge-section">
    <h3>장르 전환 때의 코드 정리</h3>
    <p>개발 중반 게임 방향이 영웅 전투 중심에서 영지 건설·부대 운영 중심으로 바뀌자, 쓰이지 않게 된 클라이언트 코드를 정리하고 UI 프레임워크 이전(NGUI에서 UGUI로)에 참여했습니다. 이후 새 건물 체계는 데이터 변경 이벤트를 받는 기능별 로직 클래스와 UI로 나눠 개발했습니다.</p>
  </div>

  <div class="challenge-section">
    <h3>코루틴 기반 UI 생성 프레임 분산</h3>
    <p>연구소·건설 큐처럼 항목이 많은 화면은 열 때 UI를 한 번에 생성해 프레임 드롭이 생겼습니다. 코루틴으로 UI 생성을 여러 프레임에 분산해 한 프레임 처리가 30ms를 넘으면 다음 프레임으로 넘기고, 한 번 만든 뒤에는 다시 만들지 않고 값만 갱신하도록 최적화했습니다.</p>
  </div>
</div>

<div class="project-section">
  <h2>프로젝트 회고 및 배운 점</h2>

  <div class="reflection-content">
    <p>개발 중반 장르가 바뀌며 많은 코드를 걷어 내고 새 시스템으로 옮기는 과정을 직접 겪었습니다. 기능별로 로직과 UI를 나눠 두면 바뀌는 범위를 좁힐 수 있다는 점을 실무로 체감했습니다.</p>  </div>
</div>

<div class="portfolio-media-gallery">
  <h2>미디어 갤러리</h2>
  <div class="image-gallery">
    <h3>기능 스크린샷</h3>
    <div class="gallery-grid">
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/maker_image1.webp' | relative_url }}" alt="게임 플레이 화면 1" width="1600" height="778" loading="lazy" decoding="async">
        <p>월드맵 화면</p>
      </div>
      <div class="gallery-item">
        <img src="{{ '/images/portfolio/maker_image2.webp' | relative_url }}" alt="게임 플레이 화면 2" width="1600" height="778" loading="lazy" decoding="async">
        <p>영지 화면</p>
      </div>
    </div>
  </div>
</div>

<div class="portfolio-nav">
  <a href="{{ '/portfolio/zigbang/' | relative_url }}">← 직방 3D 단지 투어</a>
  <a href="{{ '/portfolio/' | relative_url }}">프로젝트 목록</a>
  <a href="{{ '/portfolio/icarus/' | relative_url }}">이카루스 온라인 →</a>
</div>
