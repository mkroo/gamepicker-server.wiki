# [회원](/ansrl0107/GamePickerAPI/wiki/회원)
# 커뮤니티
## 글 작성
<pre><code>PUT /talk (not tested)</code></pre>
* Request
<pre><code>
header {
    x-access-token: USER_TOKEN
}
body {
    title: TITLE,
    content: CONTENT,
    game_id: GAME_ID(CATEGORY)
}
</code></pre>
* Response
<pre><code>
SUCCESS { success: true, message: 'post create'}
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 글 가져오기
<pre><code>GET /talk</code></pre>
* Request
<pre><code>
query {
    post_id: index of posts         #optional, default = NaN -> search all posts
    game_id: categories of posts    #optional, default = NaN -> search all posts
}
</code></pre>
* Response
<pre><code>
SUCCESS JSON
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 카테고리 글 가져오기
<pre><code>GET /talk</code></pre>
* Request
<pre><code>
query {
    game_id: GAME_ID
}
</code></pre>
* Response
<pre><code>
SUCCESS JSON
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 인기 글 가져오기
<pre><code>GET /talk/popular</code></pre>
* Request
<pre><code>
query {
    posts: number of posts to show on one page  #optional, default = 10
    pages: posts of the nth page                #optional, default = 1
    game_id: categories of posts                #optional, default = NaN -> search all posts
}
</code></pre>
* Response
<pre><code>
SUCCESS JSON
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 추천 글 가져오기
<pre><code>GET /talk/recommend</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 최신 글 가져오기
<pre><code>GET /talk/recent</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 글 수정
<pre><code>POST /talk (not tested)</code></pre>
* Request
<pre><code>
header {
    x-access-token: USER_TOKEN
}
body {
    id: POST_ID,
    title: FIXED_TITLE,
    content: FIXED_CONTENT
}
</code></pre>
* Response
<pre><code>
SUCCESS { success: true, message: 'post update'}
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 글 삭제
<pre><code>DELETE /talk (not tested)</code></pre>
* Request
<pre><code>
header {
    x-access-token: USER_TOKEN
}
body {
    id = POST_ID
}
</code></pre>
* Response
<pre><code>
SUCCESS { success: true, message: 'post delete'}
FAIL    { success: false, message: ERR_MESSAGE }
</code></pre>
## 글 추천
<pre><code>POST /talk/recommend (not tested)</code></pre>
* Request
<pre><code>
header {
    x-access-token: USER_TOKEN
}
body {
    id: POST_ID
}
</code></pre>
* Response
<pre><code>
SUCCESS { success: true, message: 'recommend success'}
FAIL    { success: false, message: 'already recommend this post'}
</code></pre>
## 글 비추천
<pre><code>POST /talk/disrecommend (not tested)</code></pre>
* Request
<pre><code>
header {
    x-access-token: USER_TOKEN
}
body {
    id: POST_ID
}
</code></pre>
* Response
<pre><code>
SUCCESS { success: true, message: 'disrecommend success'}
FAIL    { success: false, message: 'already disrecommend this post'}
</code></pre>

# 게임
## 게임 추가
<pre><code>PUT /games</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 검색어로 게임 가져오기
<pre><code>GET /games/search/:query</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## ID로 게임 가져오기
<pre><code>GET /games/:id</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 추천 게임 가져오기
<pre><code>GET /games/recommend</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 수정
<pre><code>POST /games/:id</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 삭제
<pre><code>DELETE /games/:id</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
# 댓글
## 게시판 댓글 달기
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게시판 댓글 가져오기
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게시판 댓글 수정
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게시판 댓글 삭제
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 댓글 달기
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 댓글 가져오기
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 댓글 수정
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 게임 댓글 삭제
<pre><code></code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
# 태그
## 태그 가져오기
<pre><code>GET /tags</code></pre>
* Request
<pre><code></code></pre>
* Response
<pre><code></code></pre>
## 검색한 태그 가져오기
<pre><code>GET /tags?search=:STRING</code></pre>
* Request
<pre><code>none</code></pre>
* Response
<pre><code>[
    {"id":ID1, "value":VALUE1 },
    {"id":ID2, "value":VALUE2 },
    {"id":ID3, "value":VALUE3 },
    ...
]</code></pre>
## 게임 태그 가져오기(보류)
<pre><code>GET /tags?gameID=:ID</code></pre>
* Request
<pre><code>none</code></pre>
* Response
<pre><code>[
    {"id":ID1, "value":VALUE1 },
    {"id":ID2, "value":VALUE2 },
    {"id":ID3, "value":VALUE3 },
    ...
]</code></pre>


# 플랫폼
## 플랫폼 가져오기
<pre><code>GET /platforms</code></pre>
* Request
<pre><code>none</code></pre>
* Response
<pre><code>[
    {"id":ID1, "value":VALUE1 },
    {"id":ID2, "value":VALUE2 },
    {"id":ID3, "value":VALUE3 },
    ...
]</code></pre>