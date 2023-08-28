# Cooperation

## Git 

![스크린샷 2023-08-29 00 47 09](https://github.com/manito42/backend/assets/76278794/d24e58c4-1761-4242-81a7-3fca007251cb)

<br>

### 0. Repository Fork

1. Organization의 Repository Fork
2. Fork된 Repository -> settings
3. `Disable actions 체크 <- 가장 중요`

![스크린샷 2023-08-29 00 58 27](https://github.com/manito42/backend/assets/76278794/f9581a1a-6109-4847-96e7-884e40d3f529)

4. ⭐️ `git remote add upstream 메인-저장소-url.git` : Upstream 설정

<br>

### 1. Develop merge

1. Fork한 Repository에서 Organization Repository에 Fork Repository의 Pull Request 생성  
![스크린샷 2023-08-29 01 11 17](https://github.com/manito42/backend/assets/76278794/703fb553-00f7-47ee-9c45-b22c48960dcc)

2. 풀리퀘스트 세팅  
![스크린샷 2023-08-29 01 13 46](https://github.com/manito42/backend/assets/76278794/571eb498-fec1-45ea-bcd8-49bd9d4f60ef)

3. 코드 리뷰

4. ⭐️ 스쿼시 머지(Develop/Master 브랜치 커밋로그 깔끔하게 유지)

<br>

### 2. Master merge

1. Organization의 Master <- Develop으로 풀리퀘스트 작성
2. Merge Commit(❌Rebase AND ❌Squash)

