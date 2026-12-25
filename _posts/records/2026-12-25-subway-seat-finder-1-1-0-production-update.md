---
title: "지하철 빈자리 찾기 1.1.0 프로덕션 업데이트"
date: 2026-12-25
categories: [Records]
app_id: subway-seat-finder
permalink: /records/subway-seat-finder-1-1-0-production-update/
excerpt: "위치를 확인하지 못했을 때의 안내와 버그 신고를 추가한 1.1.0 (38)의 공개 출시 기록"
---

지하철 빈자리 찾기 **1.1.0 (Version Code 38)**이 **2026년 12월 25일 오후 10시 34분(KST)** Google Play 프로덕션에 공개됐습니다. 전체 출시이며 국가·지역 1곳에서 제공됩니다. 같은 날 Play Console에서 해당 버전의 ‘Google Play에 제공됨’ 상태를 직접 확인했습니다.

## 이번 업데이트

- 현재 위치를 확인하지 못하면 안내 없이 기본 역(노량진)을 보여 주던 문제를 고쳤습니다. 이제 위치 서비스 꺼짐, 권한 없음, 확인 실패 중 어떤 이유인지 알려 주고 ‘다시 시도’ 버튼을 표시합니다.
- 제한 시간 안에 위치를 측정하지 못하면 기기에 남아 있는 10분 이내의 최근 위치로 가까운 역을 찾습니다.
- 내 정보 화면에 ‘버그 신고’를 추가했습니다. 누르면 앱 버전이 채워진 이메일 초안이 열리며, 내용을 확인하고 직접 보내야 전송됩니다.

같은 날 서버도 업데이트했습니다. 30분으로 고정되어 있던 좌석 공유 시간이 이제 내릴 역까지 남은 역 수에 따라 30분에서 최대 3시간까지 늘어납니다.

앱이 요청하는 권한은 1.0.22와 같고, 정확한 위도·경도는 이전과 같이 앱 서버에 저장하지 않습니다. 개인정보처리방침은 이번 업데이트로 바뀌지 않았습니다.

## 확인한 내용

- 같은 버전이 12월 23일 내부 테스트 트랙에 먼저 제공된 뒤 프로덕션에 공개된 것을 Play Console에서 확인했습니다.
- 출시된 AAB의 버전·서명과 광고 설정을 확인했습니다. 서명 인증서는 1.0.22와 같습니다.
- 운영 서버의 상태 확인·업데이트 정책·실시간 열차 조회와 공개 개인정보처리방침이 정상 응답하는 것을 확인했습니다.

이전 업데이트는 [1.0.22 프로덕션 업데이트](/records/subway-seat-finder-1-0-22-production-update/)와 [프로덕션 업데이트 내역](/records/subway-seat-finder-production-updates/)에 있습니다.

- [Google Play에서 설치](https://play.google.com/store/apps/details?id=com.sicorp.subwayseatfinder)
- [앱 기능과 이용 안내](/apps/subway-seat-finder/)
- [개인정보처리방침](/policies/subway-seat-finder/)
