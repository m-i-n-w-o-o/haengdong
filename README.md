# 행동 (행복한 동행)

자전거 · 조깅 · 걷기 주행거리를 기부금으로 환산해, 동호회 사람들과 함께 보육원·불우이웃을 돕는 **GPS 운동 + 기부 모임** 앱 `행동`의 Expo Web 빌드입니다.

- 웹 실행(데모): https://m-i-n-w-o-o.github.io/haengdong/
- Expo Web(React Native Web) 정적 번들 — GitHub Pages `/haengdong/` 서브패스용으로 내보냄
- 이 저장소에는 **빌드 산출물만** 올라 있습니다. 소스·기획서·목업은 포함되지 않습니다.

## 기술 스택

- Expo SDK 58 · React Native 0.88 · React 19 · expo-router 58 (웹 출력: `single`, Metro 번들러)
- react-native-web 0.21 · react-native-svg 15 · @expo/vector-icons (Ionicons 아웃라인)
- AsyncStorage 로컬 영속화, expo-location/Open-Meteo 날씨(웹에서는 데모 폴백)
- 폰트: Pretendard (SIL Open Font License) 번들

## 화면 구성 (하단 5탭)

1. **라운지** — 전체 라운지 채팅 · 접속자 목록 · 태그 필터 · 금지어/도배 차단
2. **주행** — 자전거/조깅/걷기 GPS·데모 주행 기록, 종목별 1km당 단가, `60km/h↑` 어뷰징 플래그, 타 앱 완료 캡처 OCR 인증
3. **그룹** — 동호회 합산 km·예상 기부금, 회장 전용 단가 설정+변경 알림 이력, 기간/인원별 차트, 일정 달력, 게시판
4. **기부** — 공식 기부처 계좌 원탭 복사, 월간 정산, 이체 영수증 OCR·회장 확인, 입금 완료 명단 실시간 공유, 차트/표
5. **MY** — 닉네임·동호회 마크, Privacy Zone(반경 300m 자동 숨김), 월별 기록 요약·모핑 차트·연간 활동 잔디 히트맵

상단 공통: ☰ `행동 소개`(브랜드 페이지·공지·약관·위치정보 동의), 현재 위치 날씨 배지, 알림 종(빨간 점).

## 데모 실행 팁

- `?demo=1` 저장 상태 무시·시드 초기화
- `?tab=lounge|ride|group|donate|my` 특정 탭으로 시작
- `?president=1` 동호회장 모드, `?splash=1` 스플래시 유지

웹 데모는 서버 없이 한국어 데모 시드 데이터와 브라우저 저장소(AsyncStorage)로 동작하는 1차 프로토타입입니다. 실제 결제·송금·기부 수집 기능은 없습니다.

## 파일 구성

- `index.html` · `404.html` (SPA 라우팅 폴백) · `.nojekyll` · `favicon.ico` · `metadata.json`
- `_expo/static/js/web/` — Expo Router 엔트리 및 라우트 번들
- `assets/` — 앱 로고·Pretendard 폰트·@expo/vector-icons·expo-router 자산
