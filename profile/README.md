# 무빙 (Moving)

무빙은 이사할 고객이 여러 기사님의 견적을 받아 비교하고 한 곳을 선택하는 서비스입니다. 

[무빙 서비스 (helpisa.com)](https://helpisa.com)

![무빙 첫 화면. 이삿짐 트럭 아래에 여러 견적을 비교하는 서비스를 소개하는 문구가 보인다.](./moving.png)

## 한 건의 이사가 진행되는 과정

1. **견적 요청** — 고객이 출발지와 도착지, 이사 날짜, 옮길 짐을 입력합니다. 마음에 드는 기사님에게는 지정 견적을 요청할 수 있습니다.
2. **견적 비교와 확정** — 기사님은 받은 요청에서 금액과 메시지를 보냅니다. 고객은 견적을 나란히 놓고 선택한 기준에 따른 추천 이유를 확인한 뒤 하나를 확정합니다.
3. **이사 당일과 후기** — 두 사람은 견적에 연결된 채팅방에서 사진과 메시지를 주고받습니다. 기사님은 작업 단계를 기록하고, 고객은 작업 사진을 확인하거나 파손을 접수할 수 있습니다. 이사를 마치면 고객의 후기가 다음 고객의 비교 자료가 됩니다.

## 아키텍처

![개발·운영 환경별 배포 경로. 프론트엔드는 Amplify, API는 CloudFront와 Nginx를 거쳐 EC2, 데이터는 RDS와 S3에 저장된다.](./architecture.png)

## 저장소

| 저장소 | 주요 내용 |
| --- | --- |
| [프론트엔드](https://github.com/fs14-team3/moving-fe/tree/develop) | 고객의 견적 비교 화면, 기사님의 요청함, 사진 메시지를 주고받는 과정 |
| [백엔드](https://github.com/fs14-team3/moving-be/tree/develop) | 동시 견적 확정 처리, 리뷰 작업 큐, 배포와 복구 · [API 명세](https://github.com/fs14-team3/moving-be/blob/develop/docs/api/openapi.yaml) · [ERD](https://github.com/fs14-team3/moving-be/blob/develop/docs/db/erd.md) |

## 팀

<table>
  <tr>
    <th>팀원</th>
    <th>역할</th>
    <th>참여한 작업</th>
  </tr>
  <tr>
    <td nowrap><a href="https://github.com/taewon-wn">원태웅</a></td>
    <td nowrap>팀장 · 인프라</td>
    <td>개발·운영 환경과 CI/CD, 로그인·회원가입과 프로필 화면, 기사님 찾기·찜과 견적 요청 API, 견적 요청의 이사 상세 정보, 작업 사진, 이사 진행 단계와 파손 접수</td>
  </tr>
  <tr>
    <td nowrap><a href="https://github.com/haeun-chae">채하은</a></td>
    <td nowrap>FE 리드</td>
    <td>공통 컴포넌트와 API 요청 처리, 랜딩 페이지, 기사님 찾기·찜과 견적 요청 화면, 견적 상세와 공유, 견적 비교 화면과 추천 로직, 기사님 리뷰 요약</td>
  </tr>
  <tr>
    <td nowrap><a href="https://github.com/userhjwork">이현지</a></td>
    <td nowrap>BE 리드</td>
    <td>받은 요청과 견적 보내기·반려 API, 알림 API, 받은 견적 조회·확정과 리뷰 API, 리뷰 키워드 검색과 근거 문구 표시</td>
  </tr>
  <tr>
    <td nowrap><a href="https://github.com/kangyeon0413">이강연</a></td>
    <td nowrap>PM</td>
    <td>요구사항과 일정 관리, 공통 레이아웃과 GNB, 받은 요청·알림과 견적 보내기 화면, 내 견적 관리와 리뷰 화면, 이사 예상 비용 계산, 기사님 일정 달력</td>
  </tr>
  <tr>
    <td nowrap><a href="https://github.com/aksths">김민선</a></td>
    <td nowrap>팀원</td>
    <td>이메일·소셜 로그인과 세션 인증 API, 프로필과 마이페이지 API, 실시간 채팅과 사진 메시지</td>
  </tr>
</table>
