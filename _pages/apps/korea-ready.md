---
title: "Korea Ready"
permalink: /apps/korea-ready/
layout: single
author_profile: true
last_modified_at: 2026-12-31T19:00:00+09:00
image: /assets/images/apps/korea-ready/feature.jpg
app_id: korea-ready
document_type: app
nav_order: 14
toc: true
toc_sticky: true
toc_label: 목차
---

<img src="/assets/images/apps/korea-ready/icon.png" alt="Korea Ready 앱 아이콘" width="96" height="96" style="border-radius: 20px; margin-bottom: 1rem;">

Korea Ready는 한국에 오는 여행자가 서울 여행을 미리 겪어 보는 Android 시뮬레이션 게임이자 가이드입니다. 출발 전에 고른 카드, 유심, 앱, 숙소가 공항과 지하철, 시장, 늦은 밤의 결과를 바꿉니다.

<figure>
  <img src="/assets/images/apps/korea-ready/feature.jpg" alt="지도를 든 여행자가 궁 앞에 서 있는 Korea Ready 홍보 이미지" width="1024" height="500" style="width: 100%; height: auto; border-radius: 12px;">
</figure>

## 게임 화면

아래 이미지를 누르면 크게 볼 수 있습니다.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr)); gap: 1.25rem; margin: 1.5rem 0;">
  <figure style="margin: 0;">
    <a href="/assets/images/apps/korea-ready/scene.jpg"><img src="/assets/images/apps/korea-ready/scene.jpg" alt="한복 대여점에서 무엇을 빌릴지 고르는 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>선택</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/korea-ready/move.jpg"><img src="/assets/images/apps/korea-ready/move.jpg" alt="지하철, 택시, 걷기의 요금과 시간을 비교하는 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>이동</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/korea-ready/recap.jpg"><img src="/assets/images/apps/korea-ready/recap.jpg" alt="하루 동안 다닌 길이 약도로 그려진 결산 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>하루 결산</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/korea-ready/source.jpg"><img src="/assets/images/apps/korea-ready/source.jpg" alt="공식 안내의 출처와 기준일이 보이는 근거 자료 창" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>근거 자료</figcaption>
  </figure>
</div>

## 주요 기능과 플레이 방법

- 2박, 3박, 4박 중에 고르고 여행 예산을 직접 정합니다. 예산이 적을수록 어렵습니다.
- 고를 때마다 돈, 시간, 체력이 바뀝니다. 출발 전에 챙긴 것에 따라 같은 선택도 결과가 달라집니다.
- 서울 10개 지역 중에 갈 곳을 고르고, 지하철·택시·걷기의 요금과 시간을 비교해 이동합니다.
- 하루가 끝나면 다닌 길과 쓴 돈을 결산하고, 겪은 일은 110칸짜리 여행 도감에 모입니다.
- 가이드 탭에서 177개 정보를 여행 순서와 동네별로 볼 수 있습니다. 게임과 가이드의 ! 표시를 누르면 출처와 기준일이 나옵니다.
- 요금과 규칙은 2026년 12월에 확인한 내용이며 바뀔 수 있습니다. 호스텔 요금 등 일부 값은 게임용으로 정한 값입니다. 정부 기관이나 앱에 나오는 회사와 제휴 관계가 없습니다.

## 서비스 정보

- 앱 이름: Korea Ready
- 플랫폼: Android
- 지원 언어: 한국어·영어
- 로그인·계정 생성: 없음
- 결제: 없음 · 가격: 무료
- 광고: 도감·가이드 화면의 배너, 여행당 한 번 고를 수 있는 보상형 광고(비상금), 첫 여행을 마친 뒤 이틀에 한 번 하루 결산 후 전면 광고
- 대상 연령: 13세 이상
- 문의: sicorp.apps@gmail.com (설정의 "버그 신고와 문의")
- 패키지명: `com.sicorp.koreaready`

## 데이터 안내

여행 진행은 기기에 저장하며 개발자는 별도 서버를 운영하지 않습니다. 게임 개선을 위해 연 화면과 게임 속 여행의 진행 결과 같은 이용 통계를 Google Analytics for Firebase로 수집하며, 유럽경제지역·영국·스위스에서는 동의한 경우에만 수집합니다. 광고는 Google AdMob과 UMP 동의 SDK가 처리하며, 필요한 지역에서는 시작 시 동의 화면이 나옵니다. 업데이트 확인은 GitHub Pages의 공개 파일을 HTTPS로 조회합니다. 실제 위치를 포함해 앱이 요청하는 위험 권한은 없습니다. 자세한 내용은 [개인정보처리방침](/policies/korea-ready/)을 참고하세요.

## 기술과 프로그램 구조

- Flutter·Dart
- `shared_preferences`(기기 저장), `google_mobile_ads`(광고·UMP 동의), `firebase_analytics`(이용 통계)
- 시작·복귀 시 최소 지원 버전 확인과 Google Play 업데이트 안내, 메일 앱으로 버그 신고

```text
lib/
  game/        장면, 선택과 결과, 이동 시간·요금, 출처, 가이드
  ui/          시작, 여행, 도감, 가이드, 설정 화면
  ads/         광고 위치·빈도 규칙
  trip_store   기기 저장
  stats        이용 통계 화면·이벤트
```

서버와 데이터베이스가 없습니다.

## 현재 출시 상태

- 출시 준비 중입니다. 아직 Google Play에 공개되지 않았습니다.

## 정책

- [개인정보처리방침](/policies/korea-ready/)
- 계정 기능이 없어 계정 삭제 안내는 해당 없습니다. 기기의 여행 기록은 앱 삭제 또는 앱 저장공간 삭제로 지울 수 있습니다.
