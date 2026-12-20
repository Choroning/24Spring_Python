# [2024학년도 봄학기] 파이썬

![Last Commit](https://img.shields.io/github/last-commit/Choroning/24Spring_Python)
![Languages](https://img.shields.io/github/languages/top/Choroning/24Spring_Python)

이 레포지토리는 파이썬 과목의 강의 노트와 수업 결과물을 정리한 아카이브입니다.

*작성자: 박철원 (고려대학교(세종), 컴퓨터소프트웨어학과) - 2024년 기준 1학년*
<br><br>

## 📑 목차

- [레포지토리 소개](#about-this-repository)
- [강의 정보](#course-information)
- [사전 요구사항](#prerequisites)
- [레포지토리 구조](#repository-structure)
- [라이선스](#license)

---


<br><a name="about-this-repository"></a>
## 📝 레포지토리 소개

- `Lecture-Notes/`에는 강의자료 순서에 따른 강의 노트가 있고, 단원에 따라 강의자료의 문제나 직접 만든 문제를 모은 연습 문제와 풀이가 함께 있습니다.
- `Coursework/`에는 수업 시간에 작성한 단원별 파이썬 실습 코드(`Lab04`\~`Lab08`)와 해설, 자율 발표에서 소개한 도서관 열람실 좌석 예약 프로그램이 있습니다.
- 단원은 강의자료의 순서(`Lec01`\~`Lec08`)를 따르고, `Lec09`\~`Lec12`는 강의계획서에만 있고 수업에서 진행하지 않은 주제를 보충한 단원입니다. `Lec13`\~`Lec14`는 수업에서 다루지 않은 테스트와 디버깅, 효율과 복잡도를 보충한 단원이므로, 진도 표의 어느 주차에도 대응하지 않습니다. 모든 문서는 영어(`.md`)와 한국어(`.ko.md`) 파일이 짝을 이룹니다.

> **🤖 생성형 AI 도구 사용**
> 이 레포지토리는 문서화에 [Claude Code](https://claude.ai/download)를 사용합니다.

<br><a name="course-information"></a>
## 📚 강의 정보

- **학기:** 2024학년도 봄학기 (3월 - 6월)
- **소속:** 고려대학교(세종)

|학수번호      |강의명    |이수구분|교수자|개설학과|
|:----------:|:-------|:----:|:------:|:----------------|
|`DCCS165-01`|파이썬|학문의 기초|김승연 교수|컴퓨터소프트웨어학과|

### 과목 개요

광범위한 분야에서 활용되는 대표적 프로그래밍 언어인 파이썬을 배우는 1학년 대상 과목입니다. 컴퓨터의 구조와 파이썬의 기초에서 시작하여 자료형, 조건문, 반복문, 함수, 리스트와 딕셔너리, 클래스와 객체를 이론 수업과 실습으로 다룹니다. 교수자, 수업 일정, 평가, 수업 운영 규정, 진도는 [강의 정보 문서](Course-Information.ko.md)에 정리했습니다.

<br><a name="prerequisites"></a>
## ✅ 사전 요구사항

- 지정된 선이수 과목은 없습니다.
- 파이썬 3 설치(예: [python.org](https://www.python.org/) 배포판)

- **💻 개발 환경**

| 도구 | 회사 |  운영체제  | 비고 |
|:-----|:-------:|:----:|:------|
|IDLE|Python Software Foundation|macOS|Python 3.12|

<br><a name="repository-structure"></a>
## 🗂 레포지토리 구조

```plaintext
24Spring_Python
├── Lecture-Notes               Lecture notes, supplementary units, exercises, and solutions
├── Coursework                  Python lab code by unit with explanations, and the voluntary presentation program
├── images                      Figures in the lecture notes
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

단원 목록은 [`Lecture-Notes` 색인](Lecture-Notes/README.ko.md)에, 실습 코드와 자율 발표 프로그램은 [`Coursework` 색인](Coursework/README.ko.md)에 있습니다.

<br><a name="license"></a>
## 🤝 라이선스

이 레포지토리의 문서(강의 노트, 해설, 요약지)는 [CC BY-NC-SA 4.0](LICENSE), 코드는 [PolyForm Noncommercial 1.0.0](LICENSE-CODE)에 따라 배포됩니다. 강의자료와 교재에서 가져온 그림과 예제 코드, 강의가 배포한 과제 원본과 템플릿 코드는 원저작자에게 권리가 있으며 이 라이선스의 대상이 아닙니다.

---
