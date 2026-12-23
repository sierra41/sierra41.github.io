---
title: "옹기종냥 · Kitty Huddle"
permalink: /apps/kitty-huddle/
layout: single
author_profile: true
image: /assets/images/apps/kitty-huddle/feature.jpg
app_id: kitty-huddle
document_type: app
nav_order: 8
production_version: "1.0.0"
production_version_code: 9
last_modified_at: 2026-12-23T12:00:00+09:00
toc: true
toc_sticky: true
toc_label: 목차
---

<img src="/assets/images/apps/kitty-huddle/icon.png" alt="옹기종냥 앱 아이콘" width="96" height="96" style="border-radius: 20px; margin-bottom: 1rem;">

옹기종냥은 뒤섞인 고양이를 옮겨 같은 고양이 넷을 한 상자에 모으는 Android 정렬 퍼즐 게임입니다. 모든 방은 실제로 풀리는 배치로만 나오고 시간 제한이 없습니다. 방을 깨면 받는 코인으로 상자 집을 꾸밉니다.

<figure>
  <img src="/assets/images/apps/kitty-huddle/feature.jpg" alt="상자 세 개에 종류별로 모인 고양이와 옹기종냥 제목을 담은 홍보 이미지" width="1024" height="500" style="width: 100%; height: auto; border-radius: 12px;">
</figure>

## 게임 화면

아래 이미지를 누르면 크게 볼 수 있습니다.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr)); gap: 1.25rem; margin: 1.5rem 0;">
  <figure style="margin: 0;">
    <a href="/assets/images/apps/kitty-huddle/sort.jpg"><img src="/assets/images/apps/kitty-huddle/sort.jpg" alt="같은 고양이 넷을 한 상자에 모으는 게임 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>같은 고양이 모으기</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/kitty-huddle/rewind.jpg"><img src="/assets/images/apps/kitty-huddle/rewind.jpg" alt="막힌 길 안내와 되감기 버튼이 보이는 게임 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>막히면 되감기</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/kitty-huddle/clear.jpg"><img src="/assets/images/apps/kitty-huddle/clear.jpg" alt="고양이가 모두 잠들고 코인을 받은 클리어 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>방 클리어</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/kitty-huddle/house.jpg"><img src="/assets/images/apps/kitty-huddle/house.jpg" alt="소품을 놓은 3층 상자 집에 고양이들이 놀러 온 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>상자 집 꾸미기</figcaption>
  </figure>
</div>

## 주요 기능과 플레이 방법

- 상자 맨 위의 고양이를 끌거나 눌러서 옮깁니다. 빈 상자나 같은 고양이 위에 놓을 수 있습니다.
- 같은 고양이 넷이 한 상자에 모이면 잠듭니다. 모두 모으면 다음 방으로 갑니다.
- 고양이는 여덟 종류이고 색뿐 아니라 몸 모양이 다릅니다.
- 더 풀 수 없는 상태가 되면 알려 주고, 풀 수 있던 지점으로 되감습니다.
- 힌트와 한 수 전을 쓸 수 있고, "처음부터"를 누르면 무료로 다시 채워집니다.
- 어려운 방일수록 코인을 더 많이 받습니다. 코인으로 3층 상자 집의 층을 열고 소품을 놓으면 퍼즐에서 만난 고양이가 놀러 옵니다.

## 서비스 정보

- 앱 이름: 옹기종냥 (Kitty Huddle)
- 플랫폼: Android
- 지원 언어: 한국어·영어
- 로그인·계정 생성: 없음
- 결제: 없음 · 가격: 무료
- 광고: 선택형 보상형 광고(코인 2배, 상점 코인, 힌트와 한 수 전 충전), 방을 네 번 깰 때마다 다음 방으로 넘어갈 때 전면 광고. 광고를 보지 않아도 모든 방을 풀 수 있습니다.
- 대상 연령: 13세 이상
- 문의: sicorp.apps@gmail.com (게임 화면의 편지 아이콘)
- 패키지명: `com.sicorp.kittyhuddle`

## 데이터 안내

게임 진행은 기기에 저장하며 개발자 서버로 보내지 않습니다. 광고는 Google AdMob과 UMP 동의 SDK가 처리하며, 필요한 지역에서는 시작 시 동의 화면이 나옵니다. 업데이트 확인과 "고양이 친구들" 카드의 게임 목록은 GitHub Pages의 공개 파일을 HTTPS로 조회합니다. 앱이 요청하는 위험 권한은 없습니다. 자세한 내용은 [개인정보처리방침](/policies/kitty-huddle/)을 참고하세요.

## 기술과 프로그램 구조

- Flutter·Dart (게임 엔진과 그림 파일 없이 고양이와 소품을 코드로 그림)
- `shared_preferences`(기기 저장), `google_mobile_ads`(광고·UMP 동의)
- 시작·복귀 시 최소 지원 버전 확인과 Google Play 업데이트 안내, 메일 앱으로 버그 신고

```text
lib/
  game/      규칙, 풀이 확인, 방 생성, 조정 수치
  home/      상자 집 규칙과 가격표
  save/      기기 저장 형식
  ads/       광고 위치·빈도 규칙과 AdMob 연동
  ui/        게임, 상자 집, 고양이와 소품 그림
  l10n/      한국어·영어 문구
  support/   강제 업데이트, 버그 신고
```

서버와 데이터베이스가 없어 이용자 수에 따른 운영 비용이 없습니다.

## 현재 출시 상태

- 현재 버전: <span data-production-version="{{ page.production_version }}" data-production-version-code="{{ page.production_version_code }}">{{ page.production_version }} (Version Code {{ page.production_version_code }})</span>
- 출시 상태: 2026년 12월 22일부터 Google Play 프로덕션에서 제공 중. [앱 설치 페이지](https://play.google.com/store/apps/details?id=com.sicorp.kittyhuddle)
- 출시 지역: 지원 가능한 178개 국가·지역
- 출시 기록: [옹기종냥 1.0.0 첫 프로덕션 출시](/records/kitty-huddle-production-release/)

## 정책

- [개인정보처리방침](/policies/kitty-huddle/)
- 계정 기능이 없어 계정 삭제 안내는 해당 없습니다. 기기의 게임 정보는 앱 삭제 또는 앱 저장공간 삭제로 지울 수 있습니다.
