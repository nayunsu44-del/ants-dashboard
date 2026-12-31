# ANTS 파밍 현황판

GesundAI와 다른 풀들의 스테이킹과 남은 한도, 풀마다 ANTS 하나를 캐는 값, 모델 가격, ANTS 시세, 예상 ANTS, 시간당 사용액, 스트레스 테스트를 보여주는 한 장짜리 페이지예요. 열어 두면 1분마다 새 값을 읽어요.

- 모든 수치는 추정치이고, 매수나 매도 권유가 아니에요.
- 데이터: [AntSeedStats](https://antseedstats.com) (CC BY 4.0). 보는 사람의 브라우저가 공개 API에서 직접 읽어요.
- 입력한 값, 지갑 주소, 시간당 기록은 보는 사람의 브라우저에만 저장돼요.

## 실행과 배포

빌드와 패키지 설치가 필요 없어요. Node.js 22 이상에서 이렇게 실행해요.

```
node server.js
```

`0.0.0.0`의 `PORT`(기본값 8080)에서 열려요. Cloud Run에는 `index.html`, `server.js`, `package.json`을 그대로 올리고 시작 명령을 `node server.js`로 두면 돼요. 데이터베이스, 로그인, API 키는 쓰지 않아요.
