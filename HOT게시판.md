# HOT게시판

# Request

## URL
>[GET] /boards/hot


## Header
| 메소드 | 파라미터 | 설명 |
|:-------|:----------|:-----|

## Body
| 이름 | 자료형 | 설명 |
|:-------|:----------|:-----|

# Response

## Body

#### SUCCESS
| 이름 | 자료형 | 설명 |
|:-------|:----------|:-----|
|status | Int | 상태 코드 |
|success | Boolean | 성공 여부 |
|message | String | 실행 결과 |
|data | JSON Object | toke json |

##### data   
| 이름 | 자료형 | 설명 | 
|:----|:----|:----| 
| board_category | String | 게시판 카테고리 | 
| board_id | String | 작성자 아이디 | 
| board_content | String | 작성 게시글 | 
| board_like_count | Int | 좋아요 개수 | 
| board_comment_count | Int | 댓글 개수 | 
| board_date | String | 작성 시간 | 

```
{
    "status": 200,
    "success": true,
    "message": "HOT 게시판 정보 성공",
   "data": [
        {
        "board_category": "비밀게시판",
        "board_id": "솝트대 19학번",
        "board_content": "하.. 종강 도대체 언제 하나요?? 얼른 종강해서 푹 쉬고 싶네요.",
        "board_like_count": 20,
        "board_comment_count": 45,
        "board_date": "11/11"
        },
        {
        "board_category": "비밀게시판",
        "board_id": "솝트대 19학번",
        "board_content": "하.. 종강 도대체 언제 하나요?? 얼른 종강해서 푹 쉬고 싶네요.",
        "board_like_count": 20,
        "board_comment_count": 45,
        "board_date": "11/11"
        },
        {
        "board_category": "비밀게시판",
        "board_id": "솝트대 19학번",
        "board_content": "하.. 종강 도대체 언제 하나요?? 얼른 종강해서 푹 쉬고 싶네요.",
        "board_like_count": 20,
        "board_comment_count": 45,
        "board_date": "11/11"
        }
    ]
}
```

#### FAIL : HOT게시판오류
```
{
    "status": 400,
    "success": false,
    "message": "잘못된 요청입니다."
}
```

#### FAIL : 서버내부오류
```
{
    "status": 500,
    "success": false,
    "message": "HOT 게시판 실패"
}
```