API url = ~/api/post


## 1. GET

아무것도 넣지 않은 요청 -> 모든 Post 반환

Query String
  - ?**post_id**={숫자} : 가져오고 싶은 post_id

  - ?**category**={문자열} : 가져오고 싶은 post의 카테고리 제한
        * ["FREE"(자유), "QUES"(질문), "PROM"(홍보), "SUBJ"(교과목), "REQU"(요청), "UPDA"(업뎃)] 중 하나이어야 함.

  - ?**related_problem_id**={숫자} : 특정 문제(id)에 대한 모든 질문 post를 들고 옴

  - ?**keyword**={문자열} : 제목 or 작성자 or 관련문제에 특정 키워드가 들어가있는 post를 가져 옴 (검색 기능)


## 2. POST

Body(JSON)
  - **"title"**: {문자열} -> 제목

  - **"body"**: {문자열} -> 내용

  - **"category"**: {문자열} -> post의 카테고리
        * ["FREE"(자유), "QUES"(질문), "PROM"(홍보), "SUBJ"(교과목), "REQU"(요청), "UPDA"(업뎃)] 중 하나이어야 함.

  - **"related_problem_id"**: {숫자} -> post가 질문글일 때 해당 problem의 id를 넣어야 함.


## 3. PUT

Body(JSON)
  - **"post_id"**: {숫자} -> 수정하고 싶은 post의 id
  
  * POST 요청 때 넣을 수 있는 "title", "body", "category", "related_problem_id" 중 바꾸고 싶은 것만 Body에 추가


## 4. DELETE

Body(JSON)
  - **"post_id"**: 삭제하고 싶은 post의 id