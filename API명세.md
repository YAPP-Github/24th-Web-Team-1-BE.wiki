# Main

### base URI : /api/v1

## 이미지 등록
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/images|[이미지등록](./이미지등록)|X|보류|

## 구독 관련
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|POST|/workbooks/{workbookId}/subs|[학습지구독](./학습지구독)|X||
|POST|/workbooks/{workbookId}/unsubs|[학습지 구독 취소](./학습지_구독_취소)|X||
|POST|/writers/{writerId}/subs|[작가 구독](./작가_구독)|X||
|POST|/writers/{writerId}/unsubs|[작가 구독 취소](./작가_구독_취소)|X||
|POST|/subscriptions/unsubs|[전체 수신거부](./전체_수신거부)|X||

## 학습지, 아티클 관련
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|GET|/workbooks/{workbookId}|[학습지 단건 조회](./학습지_단건_조회)|X||
|GET|/articles/{articleId}|[아티클 단건 조회](./아티클_단건_조회)|X||
|GET|/workbooks|[학습지 목록 조회](./학습지_목록_조회)|X||
|GET|/articles|[아티클 목록 조회](./아티클_목록_조회)|X||

## 문제 관련
|HTTP 메소드|URI|설명|인증여부|기타|
|--|--|--|--|--|
|GET|/problems/{problemId}|[문제 개별 조회](./문제_개별_조회)|X||
|POST|/problems/{problemId}|[문제 단건 제출(정답확인)](./문제_단건_제출(정답확인))|X||
|GET|/problems/unsubmitted|[밀린 문제 ID 목록 조회](./밀린_문제_ID_조회)|O||

# Admin -> 비공개 전환 필요
