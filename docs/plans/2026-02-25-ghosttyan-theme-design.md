# Ghosttyan - Obsidian Theme Design

## Overview

Ghostty 터미널 에뮬레이터의 기본 디자인을 충실하게 재현한 Obsidian 다크 테마.

## Design Decisions

- **접근 방식**: Ghostty Faithful - 실제 Ghostty 기본 팔레트와 UI 스타일 충실 재현
- **모드**: 다크 모드 전용
- **에디터 스타일**: 모던 노트 (터미널 컬러 + 일반 폰트/리치 포맷팅)
- **UI 크롬**: Ghostty titlebar-tabs 스타일 모방 (컴팩트, 통합 탭)
- **액센트**: Ghostty ANSI magenta (`#ad95b8`)

## Color Palette

Source: Ghostty Default StyleDark (https://github.com/ghostty-org/ghostty/discussions/5390)

### Backgrounds

| Token | Hex | Usage |
|-------|-----|-------|
| bg-deepest | `#1d1f21` | 사이드바, 탭바, 상태바, 코드블록 (ANSI black) |
| bg-primary | `#292c33` | 메인 에디터 (Ghostty default bg) |
| bg-elevated | `#363a43` | 호버, 팝업, 모달 (cursor-text 기반) |
| bg-surface | `#3e4350` | 인풋 필드, 검색바 |

### Text

| Token | Hex | Usage |
|-------|-----|-------|
| text-normal | `#ffffff` | 본문 텍스트 (Ghostty default fg) |
| text-muted | `#c5c8c6` | 보조 텍스트 (ANSI white) |
| text-faint | `#666666` | 비활성 텍스트 (ANSI bright black) |

### Accent (ANSI Magenta)

| Token | Hex | Usage |
|-------|-----|-------|
| accent | `#ad95b8` | 링크, 활성 탭, 토글 |
| accent-hover | `#bc99d4` | 호버 상태 (bright magenta) |
| accent-muted | `#8a7893` | 눌림 상태 |

### Semantic Colors (Ghostty ANSI palette)

| Color | Normal | Bright | Usage |
|-------|--------|--------|-------|
| Red | `#bf6b69` | `#c55757` | 에러, 삭제 |
| Green | `#b7bd73` | `#bcc95f` | 성공, 추가 |
| Yellow | `#e9c880` | `#e1c65e` | 경고, 태그 |
| Blue | `#88a1bb` | `#83a5d6` | 정보, 외부 링크 |
| Cyan | `#95bdb7` | `#83beb1` | 인라인 코드 |
| Magenta | `#ad95b8` | `#bc99d4` | 헤딩 강조 |

## UI Chrome Design

- **탭바**: `#1d1f21` bg, 활성 탭에 `#ad95b8` 하단 2px 보더
- **사이드바**: `#1d1f21` bg, 보더 없이 명도 차이로 구분
- **상태바**: `#1d1f21` bg, `#666666` 텍스트
- **border-radius**: 2-4px (터미널 각진 느낌)
- **스크롤바**: 얇고 `#363a43`, 호버 시 `#666666`
- **구분선**: 최소화, 명도 차이로 영역 구분

## Typography

- **에디터 본문**: 시스템 산세리프 (Obsidian 기본 존중)
- **코드/인라인 코드**: 모노스페이스 (사용자 설정 존중)
- **헤딩**: `#bc99d4` (bright magenta), 볼드

## Special Elements

- **코드 블록 배경**: `#1d1f21` (터미널 안의 터미널 느낌)
- **블록쿼트**: 왼쪽 보더 `#88a1bb` (blue)
- **태그**: `#e9c880` (yellow) 약한 배경
- **체크박스**: magenta 액센트

## Project Structure

```
ghosttyan/
  manifest.json
  theme.css
  screenshot.png
  LICENSE
```
