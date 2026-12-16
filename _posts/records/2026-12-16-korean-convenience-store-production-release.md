---
title: "한국 편의점 게임 1.0.0 첫 프로덕션 출시"
date: 2026-12-16
categories: [Records]
app_id: korean-convenience-store
permalink: /records/korean-convenience-store-production-release/
excerpt: "한국 편의점 게임 1.0.0 (6)의 Google Play 프로덕션 공개 기록"
---

한국 편의점 게임(Korean Convenience Store Game)의 **1.0.0 (Version Code 6)**이 **2026년 12월 16일 오전 9시(KST)** Google Play 프로덕션에 첫 출시됐습니다. 지원 가능한 **178개 국가·지역**에서 제공됩니다. 같은 날 Play Console 프로덕션 트랙에서 해당 버전이 "Google Play에 제공됨" 상태인 것을 확인했고, 공개 Google Play 등록정보도 열리는 것을 확인했습니다.

## 첫 출시에 담긴 내용

동네 편의점 계산대에서 2분짜리 하루 근무를 하는 캐주얼 시뮬레이션 게임입니다.

- 손님이 가져온 상품을 스캔해 계산하고, 1+1 상품은 하나 더 챙겨 줍니다.
- 컵라면에 물을 붓고, 전자레인지로 데우는 동안 다른 손님을 받습니다.
- 손님에게 꿀조합을 추천해 팁을 받고, 맞힌 조합은 도감(12개)에 모읍니다.
- 번 돈으로 새 상품, 매대 칸, 전자레인지, 두 번째 매대, 두 번째 1+1 행사를 사서 가게를 키웁니다. 가게가 커지면 손님도 늘어납니다.
- 실패 상태 없이 하루가 끝까지 진행되며, 진행은 기기에 자동 저장됩니다.
- 한국어와 영어를 지원합니다.

회원가입이나 로그인 없이 이용하며, 게임 진행과 설정은 개발자 서버로 보내지 않습니다. 근무 중에는 광고가 나오지 않습니다. 홈·정산 화면 하단 배너, 3일차부터 이틀에 한 번 다음 근무를 시작할 때 전면 광고가 나오고, 정산 매출 2배 같은 보상형 광고는 원할 때만 봅니다. 앱을 시작하거나 다시 열 때 최소 지원 버전을 확인해, 업데이트가 필요하면 Google Play로 안내합니다.

## 확인한 내용

출시 전 `flutter analyze`와 테스트 66개가 통과했고, AAB의 업로드 키 서명·패키지·버전과 프로덕션 광고 설정(테스트 광고 ID 없음)을 확인했습니다. 출시 후 AdMob에서 앱의 Google Play 연결을 마쳤고, app-ads.txt 인증과 광고 게재 준비 상태는 AdMob 검토를 기다리고 있습니다.

- [Google Play에서 설치](https://play.google.com/store/apps/details?id=com.sicorp.koreanconveniencestore)
- [앱 기능과 이용 안내](/apps/korean-convenience-store/)
- [개인정보처리방침](/policies/korean-convenience-store/)
