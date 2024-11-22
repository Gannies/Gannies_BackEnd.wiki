# MySQL Workbench
- Reverse Engineer ERD 다이어그램 생성 
- export로 이미지 추출이 불가능

![image](https://github.com/user-attachments/assets/b32cd766-ba86-4401-b74f-d6a304bb61b8)

# dbdiagram 사이트

#### https://dbdiagram.io/home
- export로 이미지, pdf 추출 가능
- 이미지가 굉장히 흐릿하게 나옴. 그래서 링크로 접속할 수 있도록 할 수 있음.

![image](https://github.com/user-attachments/assets/2420f559-0900-41c4-b93b-8c05636a48ef)

<description>
<summary>SQL 텍스트로 변환</summary>


```
Table users {
  userId integer [primary key]
  username varchar(8) [null, default: null]
  nickname varchar(8) [not null]
  email varchar(255) [not null]
  membershipStatus enum('non_member', 'pending_verification', 'email_verified', 'approved_member') [default: 'non_member']
  studentStatus enum('current_student', 'graduated_student') [default: 'current_student']
  certificationDocumentUrl varchar(255) [not null]
  createdAt datetime 
  isAdmin tinyint [default: 0]
  password varchar(255) [not null]
  phoneNumber varchar(255) [not null]
  rejected tinyint [default: 0]
  deletedAt datetime [null]
  tempPasswordIssuedDate date [null]
  suspensionEndDate datetime [null]
}

Table posts {
  postId integer [primary key]
  boardType enum('employment', 'event', 'exam', 'job', 'notice', 'practice', 'theory', 'all') [not null]
  userId integer [not null]
  title varchar(50) [not null]
  viewCounts integer [default: 0]
  createdAt datetime 
  deletedAt datetime [null]
  hospitalNames text [null]
  reportedAt timestamp [null]
  scrapCounts integer [default: 0]
  likeCounts integer [default: 0]
  updatedAt timestamp [null]
  content text [not null]
}

Table comments {
  commentId integer [primary key]
  content varchar(300) [not null]
  reportedAt timestamp [null]
  createdAt datetime 
  userId integer [not null]
  postId integer [not null]
  boardType enum('employment', 'event', 'exam', 'job', 'notice', 'practice', 'theory', 'all') [not null]
  updatedAt timestamp [null]
  deletedAt timestamp [null]
}

Table deleted_users {
  id integer [primary key]
  userId integer [not null]
  deletedAt datetime [null]
  deletionReason varchar(255) [null]
  createdAt datetime 
}

Table files {
  fileId integer [primary key]
  url varchar(255) [not null]
  postId integer [not null]
  createdAt datetime
  fileType varchar(255) [not null]
  deletedAt datetime [null]
  fileName varchar(255) [not null]
}

Table images {
  imageId integer [primary key]
  url varchar(255) [not null]
  postId integer [not null]
  createdAt datetime 
  deletedAt datetime [null]
  fileType varchar(255) [not null]
  postPostId integer [null]
}

Table likes {
  likeId integer [primary key]
  createdAt datetime
  userId integer [not null]
  postId integer [not null]
  deletedAt datetime [null]
}

Table logins {
  id integer [primary key]
  loginIp varchar(255) [not null]
  updatedAt timestamp 
  user_login_logs integer [null]
}

Table rejected_users {
  rejectedId integer [primary key]
  userId integer [not null]
  rejectedReason varchar(255) [null]
  createdAt datetime 
  deletedAt datetime [null]
}

Table replies {
  replyId integer [primary key]
  content varchar(300) [not null]
  createdAt datetime 
  userId integer [not null]
  commentId integer [not null]
  postId integer [not null]
  deletedAt datetime [null]
  reportedAt timestamp [null]
  updatedAt timestamp [null]
}

Table report_comments {
  reportCommentId integer [primary key]
  reportedReason enum('pornography', 'slander/profanity', 'spam', 'other') [null]
  otherReportedReason varchar(100) [null]
  userId integer [not null]
  reportedUserId integer [not null]
  commentId integer [not null]
  status enum('pending', 'completed', 'rejected') [default: 'pending']
  createdAt datetime 
  deletedAt datetime [null]
}

Table report_posts {
  reportPostId integer [primary key]
  reportedReason enum('pornography', 'slander/profanity', 'spam', 'other') [null]
  otherReportedReason varchar(100) [null]
  userId integer [not null]
  reportedUserId integer [not null]
  postId integer [not null]
  status enum('pending', 'completed', 'rejected') [default: 'pending']
  createdAt datetime
  deletedAt datetime [null]
}

Table report_replies {
  reportReplyId integer [primary key]
  userId integer [not null]
  reportedUserId integer [not null]
  replyId integer [not null]
  reportedReason enum('pornography', 'slander/profanity', 'spam', 'other') [null]
  otherReportedReason varchar(100) [null]
  status enum('pending', 'completed', 'rejected') [default: 'pending']
  createdAt datetime 
  deletedAt datetime [null]
}

Table scraps {
  scrapId integer [primary key]
  createdAt datetime 
  userId integer [not null]
  postId integer [not null]
  deletedAt datetime [null]
}

Table suspended_users {
  id integer [primary key]
  suspensionReason varchar(255) [not null]
  suspensionDuration enum('1w', '2w', '3w', '4w') [not null]
  createdAt datetime
  deletedAt datetime [null]
  suspensionEndDate datetime [null]
  userId integer [not null]
  suspensionCount integer [default: 1]
}

// Foreign key relationships
Ref: posts.userId > users.userId
Ref: comments.userId > users.userId
Ref: comments.postId > posts.postId
Ref: files.postId > posts.postId
Ref: images.postPostId > posts.postId
Ref: likes.userId > users.userId
Ref: likes.postId > posts.postId
Ref: logins.user_login_logs > users.userId
Ref: replies.commentId > comments.commentId
Ref: replies.userId > users.userId
Ref: replies.postId > posts.postId
Ref: report_comments.userId > users.userId
Ref: report_comments.reportedUserId > users.userId
Ref: report_comments.commentId > comments.commentId
Ref: report_posts.userId > users.userId
Ref: report_posts.reportedUserId > users.userId
Ref: report_posts.postId > posts.postId
Ref: report_replies.userId > users.userId
Ref: report_replies.reportedUserId > users.userId
Ref: report_replies.replyId > replies.replyId
Ref: scraps.userId > users.userId
Ref: scraps.postId > posts.postId
Ref: suspended_users.userId > users.userId
```

</description>