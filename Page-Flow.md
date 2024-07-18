## 109Place : Page Flow

```mermaid
graph LR;
    시작([시작]):::blueStart --> 로그인([로그인]):::blueNode;
    로그인 --> 회원가입([회원가입]):::blueNode;
    로그인 --> 홈페이지([홈페이지]):::orangeNode;
    회원가입 --> 홈페이지:::orangeNode;
    홈페이지 --> 북마크([북마크]):::blueNode;
    홈페이지 --> 마이페이지([마이페이지]):::orangeNode;
    북마크 --> 마이페이지:::blueNode;
    북마크 --> 홈페이지:::orangeNode;
    마이페이지 --> 북마크:::blueNode;
    마이페이지 --> 홈페이지:::orangeNode;
    홈페이지 --> 장소검색([장소 검색]):::blueNode;
    장소검색 --> 홈페이지:::orangeNode;
    홈페이지 --> 장소상세([장소 상세]):::orangeNode;
    장소상세 --> 리뷰쓰기([리뷰 쓰기]):::orangeNode;
    리뷰쓰기 --> 리뷰장소검색([리뷰 장소 검색]):::blueNode;
    리뷰쓰기 --> 마이페이지:::orangeNode;
    리뷰장소검색 --> 리뷰날짜선택([리뷰 날짜 선택]):::blueNode;
    리뷰날짜선택 --> 리뷰태그선택([리뷰 태그 선택]):::blueNode;
    리뷰날짜선택 --> 장소검색:::blueNode;
    리뷰날짜선택 --> 리뷰쓰기:::orangeNode;
    리뷰태그선택 --> 리뷰이미지코멘트작성([리뷰 이미지/코멘트 작성]):::blueNode;
    리뷰태그선택 --> 리뷰날짜선택:::blueNode;
    리뷰이미지코멘트작성 --> 리뷰완료([리뷰 완료]):::blueEnd;
    리뷰이미지코멘트작성 --> 리뷰태그선택:::blueNode;
    리뷰이미지코멘트작성 --> 리뷰날짜선택:::blueNode;
    리뷰완료 --> 리뷰상세([리뷰 상세]):::blueEnd;
    리뷰완료 --> 마이페이지:::orangeNode;
    마이페이지 --> 리뷰상세:::blueNode;
    마이페이지 --> 리뷰쓰기:::orangeNode;
    마이페이지 --> 프로필설정([프로필 설정]):::blueNode;
    홈페이지 --> 시작([시작]):::blueStart; 

    classDef blueStart fill:#5389FF,stroke:#333,stroke-width:2px,font-size:14px,font-weight:bold,color:#fff;
    classDef blueNode fill:#5389FF,stroke:#333,stroke-width:2px,font-size:14px,font-weight:bold,color:#fff;
    classDef blueEnd fill:#5389FF,stroke:#333,stroke-width:2px,font-size:14px,font-weight:bold,color:#fff;
    classDef orangeNode fill:#FFAF53,stroke:#333,stroke-width:2px,font-size:14px,font-weight:bold,color:#333;
