# 6일차 실습 — 주제 웹사이트
## 개요
- 주제: 별자리 · 밤하늘 소개 사이트 (사이트 이름: ★ 별빛 안내서)
- 원본: /root/day6-lab/site → 배포: /var/www/html/day6/
- 순수 HTML · CSS · JS (외부 라이브러리 · CDN 없이)
## 폴더 구조
- site/index.html : 메인 · site/pages/ : 나머지 페이지
- site/css/style.css : 모든 페이지가 함께 쓰는 스타일 파일 (하나만)
- docs/ : 세부 규칙 파일 (design · path · commands · rules, 아래 @ 줄로 불러옴 · 배포 안 함)
- backups/ : 배포 전 백업 (웹에 안 보이는 곳 · 배포 안 함)
@docs/design.md
@docs/path.md
@docs/commands.md
@docs/rules.md
