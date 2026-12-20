---
title: "ReqLab — API Scenario Runner"
summary: "여러 API 요청을 JSON 시나리오로 연결해 자동 검증하고, 결과를 Markdown·JUnit 리포트로 남기는 도구"
type: project
tags: ["Web", "tech-projects"]
date: 2026-12-20
image:
  filename: "featured.jpg"
links:
  - icon: github
    icon_pack: fab
    name: "GitHub"
    url: "https://github.com/s44158619-code/reqlab-api-scenario-runner"
---

## 프로젝트 소개

API 기능을 확인할 때 요청을 하나씩 다시 보내고 응답을 눈으로 비교하는 반복을 줄이기 위해 만든 2026학년도 2학기 자율 개발 프로젝트입니다. JSON으로 여러 요청을 연결하면 순서대로 실행하고 상태 코드, JSON 값, 헤더, 지연시간을 자동으로 검증합니다.

## 주요 기능

- 여러 API 요청을 하나의 시나리오로 순차 실행
- 앞 단계 응답 값을 추출해 다음 요청의 URL·본문에 재사용
- 브라우저 화면에서 단계별 요청·응답·검증 결과 확인
- 명령줄 실행(`npm run scenario`)과 Markdown·JUnit XML 리포트 저장
- 새 실행 시 이전 요청 취소로 오래된 결과가 화면을 덮지 않도록 처리
- 내장 Mock API, 자동 테스트 41개, GitHub Actions 테스트

## 사용 기술

Node.js 24 · JavaScript ES Modules · HTML/CSS · Node.js Test Runner · GitHub Actions

## 역할과 기여

- 프로젝트 목표와 범위 결정, 실행 결과 확인, 최종 자료 검토를 맡았습니다.
- 코드 구현·자동 테스트·문서 작성에는 AI 도구(ChatGPT/Codex, Claude)를 활용했습니다. 활용 범위는 저장소 README의 「역할 및 기여」에 정리했습니다.

## 개발 기록

- [개발 리포트 — 시나리오 CLI와 Markdown·JUnit 리포트](https://github.com/s44158619-code/reqlab-api-scenario-runner/blob/main/docs/cli-development-report.md)
- [버그 리포트 — 중복 실행 시 이전 요청이 최신 결과를 덮는 문제](https://github.com/s44158619-code/reqlab-api-scenario-runner/blob/main/docs/bug-report.md)

## 실행 방법

```bash
npm start                      # http://127.0.0.1:4173
npm run scenario -- scenarios/mock-item-flow.json --mock --out report.md
npm test
```
