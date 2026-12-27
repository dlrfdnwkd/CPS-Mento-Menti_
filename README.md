<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="토링 ToRing. 멘토와 멘티를 잇는 서비스. Java · Spring · MySQL · jQuery" width="100%">
</picture>

# 토링(ToRing): 멘토와 멘티를 잇는 서비스

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)

배우고 싶은 사람(멘티)과 가르쳐 줄 사람(멘토)을 연결하고, 스터디 공간과 실시간 영상을 제공하는 웹 서비스입니다. 2018~2019년에 대학에서 세 명이 함께 만들었습니다.

## 할 수 있는 일

| 기능 | 내용 |
|---|---|
| 멘토 찾기 | 과목별 멘토를 카드로 보고 검색 |
| 멘티 모집 | 모집 글 등록과 신청. 기간이 지나면 1분마다 도는 스레드가 "모집 완료"로 바꿉니다 |
| 그룹 스터디 | 그룹마다 게시판과 자료 올리기 |
| 실시간 멘토링 | 멘토의 카메라 영상을 웹에서 시청 |
| 후기와 자료실 | 여러 파일을 함께 올리는 게시판 |
| 현황 | 회원 비율, 모집·신청·매칭 수를 차트로 표시 |

## 구조

| 위치 (`src/main`) | 하는 일 |
|---|---|
| `java/kr/cps/toring/controller` | 화면과 요청 처리 |
| `java/kr/cps/toring/service`, `dao`, `model` | 업무 규칙, DB 코드, 데이터 |
| `webapp/WEB-INF/views` | JSP 화면 |

## 실행하려면
- Java, Maven, 서블릿 컨테이너, MySQL이 필요합니다.
- `webapp/WEB-INF/config/jdbc.properties`의 접속 정보를 자신의 환경에 맞게 바꿉니다. `UserDAO.java`는 접속 정보를 따로 가지고 있고, 비밀번호는 환경 변수 `DB_PASSWORD`에서 읽습니다. 테이블을 만드는 SQL은 저장소에 없습니다.
- 실시간 영상은 당시의 내부망 카메라 주소로 되어 있어 그대로는 나오지 않습니다.

## 더 읽기
- [설계와 구현 보고서](docs/보고서.md): 만든 까닭, 화면, 핵심 코드 설명(당시 README 원문)

## 라이선스
[MIT](LICENSE)
