# 행동 (행복한 동행)

자전거 · 조깅 · 걷기 주행거리를 기부금으로 환산해, 동호회 사람들과 함께 보육원·불우이웃을 돕는 **GPS 운동 + 기부 모임** 앱 `행동`의 Expo Web 빌드입니다.

- 웹 실행(데모): https://m-i-n-w-o-o.github.io/haengdong/
- Expo Web(React Native Web) 정적 번들 — GitHub Pages `/haengdong/` 서브패스용으로 내보냄
- 이 저장소에는 **빌드 산출물만** 올라 있습니다. 소스·기획서·목업은 포함되지 않습니다.

## 기술 스택

- Expo SDK 58 · React Native 0.88 · React 19 · expo-router 58 (웹 출력: `single`, Metro 번들러)
- react-native-web 0.21 · react-native-svg 15 · @expo/vector-icons (Ionicons 채움 계열)
- AsyncStorage 로컬 영속화, expo-location/Open-Meteo 날씨(웹에서는 데모 폴백)
- 폰트: Pretendard (SIL Open Font License) 번들

## 화면 구성 (v1.1 · 하단 5탭)

1. **라운지** — 「동행 쉼터」 채팅 · 접속자 목록 · 금지어/도배 차단 · 동호회 마크 (태그 필터 삭제)
2. **주행** — 자전거/조깅/걷기 GPS·데모 주행, 종목별 1km당 단가, **경로 타임랩스(1×/4×/10×)**, **평균속도 급상승 구간 자동 감지·점검 모달**, `60km/h↑` 차량 의심 플래그, 타 앱 캡처 OCR(컴팩트)
3. **기록** — 총 주행시간·거리·상승고도·칼로리 4칸 요약, 기간/인원 선택 모핑 차트, 인원별 점유율 도넛·가로 막대, 연간 활동 잔디, 그룹 누적 km·종목별 단가(회장 전용), 행동 일정 달력, 단체방 게시판, 최근 주행 기록(각 기록에서 타임랩스 재생)
4. **기부** — 공식 기부처 계좌 원탭 복사, 월간 정산, 이체 영수증 OCR·회장 확인, 입금 완료 명단 실시간 공유, 차트/표
5. **MY** — 개인정보·닉네임 변경, 동호회 로고/마크, Privacy Zone(반경 300m 자동 숨김), 알림·탈퇴 설정

상단 공통: 왼쪽 로고 + 현재 화면 이름(라운지/주행/기록/기부/MY), 오른쪽 날씨 배지 · 알림 종(빨간 점) · ☰ 메뉴.
☰ 메뉴: **행동 소개**(광고형 풀스크린 6장 슬라이드) · **공지사항**(최신 배지·펼치기) · 이용약관 · 위치정보 동의 안내.

## 데모 실행 팁

- `?demo=1` 저장 상태 무시·시드 초기화
- `?tab=lounge|ride|group|donate|my` 특정 탭으로 시작 (`group` = 「기록」 탭)
- `?president=1` 동호회장 모드, `?splash=1` 스플래시 유지

웹 데모는 서버 없이 한국어 데모 시드 데이터와 브라우저 저장소(AsyncStorage)로 동작하는 프로토타입입니다. 실제 결제·송금·기부 수집 기능은 없습니다.

## 파일 구성

- `index.html` · `404.html` (SPA 라우팅 폴백) · `.nojekyll` · `favicon.ico` · `metadata.json`
- `_expo/static/js/web/` — Expo Router 엔트리 및 라우트 번들
- `assets/` — 앱 로고·Pretendard 폰트·@expo/vector-icons·expo-router 자산
