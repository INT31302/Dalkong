# Changelog

이 프로젝트의 주요 변경사항은 [Keep a Changelog](https://keepachangelog.com/ko/1.1.0/) 형식을 따르며, 버전 관리는 [Semantic Versioning](https://semver.org/lang/ko/)을 따릅니다.

## [Unreleased]

## [1.1.0] - 2026-12-14

### Added
- 앱 버전 표기(`v1.1.0`) 추가 (메뉴 막대 우클릭 메뉴 및 설정 창)
- GitHub Releases 기반 macOS OTA 자동 업데이트 기능 추가 (자동/수동 확인, SHA-256 무결성 검증, DMG 다운로드 후 자동 교체 및 재시작)

### Changed
- OTA 자동 업데이트(네트워크 조회 및 앱 번들 교체)를 위해 메인 앱의 App Sandbox 비활성화 (`MonthWidgetExtension`은 기존 샌드박스 유지)

## [1.0.0] - 2026-12-14

### Added
- macOS 메뉴 막대 팝오버 월간 달력 및 선택 날짜 일정 조회 기능
- 새 일정 추가 기능 (캘린더 선택, 시작·종료 시간, 반복, 알림 설정)
- 표시할 캘린더 필터, 주 시작 요일, 주차 표시, 메뉴 막대 날짜 형식 환경설정
- 로그인 시 자동 실행 및 `WidgetKit` 기반 데스크톱 월간 달력 위젯(`MonthWidgetExtension`) 지원
- 릴리즈 자동화 스크립트(`scripts/release.sh`) 및 GitHub Actions 릴리즈 워크플로우 추가
