---
title: "클린 릴리프 1.0.19 첫 프로덕션 출시"
date: 2026-12-07
categories: [Records]
app_id: clean-relief
permalink: /records/clean-relief-production-release/
excerpt: "Clean Relief 1.0.19 (22)의 Google Play 프로덕션 공개 기록"
---

클린 릴리프: 방청소 게임(Clean Relief: Cozy Cleaning)의 **1.0.19 (Version Code 22)**가 **2026년 11월 12일 오전 10시 14분(KST)** Google Play 프로덕션에 첫 출시됐습니다. 지원 가능한 **178개 국가·지역**에서 제공됩니다. 12월 5일 Play Console의 프로덕션 트랙에서 해당 버전의 게시 상태와 출시 범위를 확인했고, 공개 Google Play 등록정보에서도 같은 버전을 확인했습니다.

## 첫 출시에 담긴 내용

어질러진 침실과 주방을 하나씩 정리하는 청소 게임입니다.

- 창문을 열고 방과 서랍 속 쓰레기를 쓰레기통으로 옮기고, 가구와 바닥의 얼룩을 문질러 닦습니다.
- 이불·러그·행주·발매트를 물 적시기부터 건조까지 6단계로 세탁하고, 주방 싱크대에서 접시를 3단계로 설거지합니다.
- 막힐 때는 힌트로 다음 청소 대상을 확인할 수 있습니다.
- 청소와 세탁·설거지 진행은 기기에 자동 저장되며, 완료한 방은 다시하기로 처음부터 플레이할 수 있습니다.
- 한국어와 영어를 지원합니다.

회원가입이나 로그인 없이 이용하며, 게임 진행과 설정은 개발자 서버로 전송하지 않습니다. 처음 다음 방으로 이동할 때 전면 광고가 표시될 수 있고, 무료 힌트를 모두 사용한 뒤에는 선택형 보상 광고로 힌트를 충전할 수 있습니다. 앱을 시작하거나 다시 열 때 최소 지원 버전을 확인해, 업데이트가 필요하면 Google Play로 안내합니다.

## 확인한 내용

출시 전 `flutter analyze`와 관련 테스트 36개가 통과했고, AAB의 서명·패키지·버전과 프로덕션 광고 설정, 광고 ID 권한 제거를 확인했습니다. 출시 후에는 AdMob에서 앱의 Google Play 연결과 app-ads.txt 인증, 광고 게재 준비 상태를 확인했습니다.

- [Google Play에서 설치](https://play.google.com/store/apps/details?id=com.sicorp.cleanrelief)
- [앱 기능과 이용 안내](/apps/clean-relief/)
- [개인정보처리방침](/policies/clean-relief/)
