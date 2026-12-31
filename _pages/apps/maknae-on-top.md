---
title: "막내온탑 · Maknae On Top"
permalink: /apps/maknae-on-top/
layout: single
author_profile: true
last_modified_at: 2027-01-01T02:45:00+09:00
image: /assets/images/apps/maknae-on-top/feature.jpg
app_id: maknae-on-top
document_type: app
nav_order: 12
production_version: "1.0.0"
production_version_code: 13
toc: true
toc_sticky: true
toc_label: 목차
---

<img src="/assets/images/apps/maknae-on-top/icon.png" alt="막내온탑 앱 아이콘" width="96" height="96" style="border-radius: 20px; margin-bottom: 1rem;">

막내온탑은 한국 회사의 막내가 되어 하루를 미니게임으로 보내는 Android 캐주얼 게임입니다. 인사, 메신저 답장, 축의금, 점심, 회식, 퇴근에서 눈치와 체력을 지키면 인턴에서 부장까지 승급합니다.

<figure>
  <img src="/assets/images/apps/maknae-on-top/feature.jpg" alt="엘리베이터 앞에 선 회사 사람들과 막내온탑 제목을 담은 홍보 이미지" width="1024" height="500" style="width: 100%; height: auto; border-radius: 12px;">
</figure>

## 게임 화면

아래 이미지를 누르면 크게 볼 수 있습니다.

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(min(100%, 200px), 1fr)); gap: 1.25rem; margin: 1.5rem 0;">
  <figure style="margin: 0;">
    <a href="/assets/images/apps/maknae-on-top/home.jpg"><img src="/assets/images/apps/maknae-on-top/home.jpg" alt="직급과 승급 점수가 보이는 첫 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>첫 화면</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/maknae-on-top/greet.jpg"><img src="/assets/images/apps/maknae-on-top/greet.jpg" alt="엘리베이터에서 만난 이사님에게 인사 방법을 고르는 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>인사</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/maknae-on-top/grill.jpg"><img src="/assets/images/apps/maknae-on-top/grill.jpg" alt="불판 위 고기를 뒤집는 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>고기 굽기</figcaption>
  </figure>
  <figure style="margin: 0;">
    <a href="/assets/images/apps/maknae-on-top/gift.jpg"><img src="/assets/images/apps/maknae-on-top/gift.jpg" alt="결혼식에 갈지와 축의금 액수를 정하는 화면" loading="lazy" style="display: block; width: 100%; max-width: 280px; height: auto; margin: 0 auto; border-radius: 12px;"></a>
    <figcaption>축의금</figcaption>
  </figure>
</div>

## 주요 기능과 플레이 방법

- 한 주는 월·수·금 사흘이고, 하루는 짧은 장면 네 개로 이루어집니다. 미니게임은 15가지입니다.
- 장면마다 눈치와 체력이 오르내립니다. 한 주를 마치면 등급을 받고, 점수가 차면 승급합니다. 강등은 없습니다.
- 직급은 인턴, 사원, 주임, 대리, 과장, 차장, 부장 7단계이고 직급마다 다른 상황이 나옵니다.
- 상사 유형 6가지가 돌아가며 나와 같은 행동도 결과가 달라집니다.
- 엔딩 8개와 한국 회사 문화를 설명하는 문화 카드 27장을 모을 수 있습니다.
- 회식 장면에 술자리 예절이 나오지만 마신 양으로 점수를 매기지 않습니다. 등장하는 회사와 인물은 모두 지어낸 것입니다.

## 서비스 정보

- 앱 이름: 막내온탑 (Maknae On Top)
- 플랫폼: Android
- 지원 언어: 한국어·영어
- 로그인·계정 생성: 없음
- 결제: 없음 · 가격: 무료
- 광고: 선택형 보상형 광고(체력이 낮을 때 홍삼, 장면 다시 하기. 각각 하루 한 번), 첫 사흘이 지난 뒤 이틀에 한 번 하루 정산 후 전면 광고
- 대상 연령: 16세 이상
- 문의: sicorp.apps@gmail.com (설정의 "버그 신고와 문의")
- 패키지명: `com.sicorp.maknaeontop`

## 데이터 안내

게임 진행은 기기에 저장하며 개발자는 별도 서버를 운영하지 않습니다. 게임 개선을 위해 연 화면, 장면·하루·한 주의 결과 같은 이용 통계를 Google Analytics for Firebase로 수집하며, 유럽경제지역·영국·스위스에서는 동의한 경우에만 수집합니다. 광고는 Google AdMob과 UMP 동의 SDK가 처리하며, 필요한 지역에서는 시작 시 동의 화면이 나옵니다. 업데이트 확인은 GitHub Pages의 공개 파일을 HTTPS로 조회합니다. 앱이 요청하는 위험 권한은 없습니다. 자세한 내용은 [개인정보처리방침](/policies/maknae-on-top/)을 참고하세요.

## 기술과 프로그램 구조

- Flutter·Dart
- `shared_preferences`(기기 저장), `google_mobile_ads`(광고·UMP 동의), `firebase_analytics`(이용 통계)
- 시작·복귀 시 최소 지원 버전 확인과 Google Play 업데이트 안내, 메일 앱으로 버그 신고

```text
lib/
  game/      규칙, 상황 문구, 조정 수치, 승급과 엔딩
  ui/        홈, 한 주 진행, 미니게임 화면
  app_state  기기 저장과 설정
  ad_rules   광고 위치·빈도 규칙
```

서버와 데이터베이스가 없습니다.

## 현재 출시 상태

- 현재 버전: <span data-production-version="{{ page.production_version }}" data-production-version-code="{{ page.production_version_code }}">{{ page.production_version }} (Version Code {{ page.production_version_code }})</span>
- 출시 상태: 2026년 12월 31일부터 Google Play 프로덕션에서 제공 중. [앱 설치 페이지](https://play.google.com/store/apps/details?id=com.sicorp.maknaeontop)
- 출시 지역: 지원 가능한 178개 국가·지역
- 출시 기록: [막내온탑 1.0.0 첫 프로덕션 출시](/records/maknae-on-top-production-release/)

## 정책

- [개인정보처리방침](/policies/maknae-on-top/)
- 계정 기능이 없어 계정 삭제 안내는 해당 없습니다. 기기의 게임 정보는 앱 삭제 또는 앱 저장공간 삭제로 지울 수 있습니다.
