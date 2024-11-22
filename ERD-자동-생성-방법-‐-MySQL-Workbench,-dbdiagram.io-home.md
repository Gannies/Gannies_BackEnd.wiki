# MySQL Workbench
- Reverse Engineer ERD 다이어그램 생성 
- export로 이미지 추출이 불가능

![image](https://github.com/user-attachments/assets/b32cd766-ba86-4401-b74f-d6a304bb61b8)

<details>
<summary>추출한 SQL문</summary>

```
-- MySQL Workbench Forward Engineering

SET @OLD_UNIQUE_CHECKS=@@UNIQUE_CHECKS, UNIQUE_CHECKS=0;
SET @OLD_FOREIGN_KEY_CHECKS=@@FOREIGN_KEY_CHECKS, FOREIGN_KEY_CHECKS=0;
SET @OLD_SQL_MODE=@@SQL_MODE, SQL_MODE='ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION';

-- -----------------------------------------------------
-- Schema mydb
-- -----------------------------------------------------
-- -----------------------------------------------------
-- Schema gannies
-- -----------------------------------------------------

-- -----------------------------------------------------
-- Schema gannies
-- -----------------------------------------------------
CREATE SCHEMA IF NOT EXISTS `gannies` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci ;
USE `gannies` ;

-- -----------------------------------------------------
-- Table `gannies`.`users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`users` (
  `username` VARCHAR(8) NULL DEFAULT NULL,
  `nickname` VARCHAR(8) NOT NULL,
  `email` VARCHAR(255) NOT NULL,
  `membershipStatus` ENUM('non_member', 'pending_verification', 'email_verified', 'approved_member') NOT NULL DEFAULT 'non_member',
  `studentStatus` ENUM('current_student', 'graduated_student') NOT NULL DEFAULT 'current_student',
  `certificationDocumentUrl` VARCHAR(255) NOT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `isAdmin` TINYINT NOT NULL DEFAULT '0',
  `password` VARCHAR(255) NOT NULL,
  `phoneNumber` VARCHAR(255) NOT NULL,
  `userId` INT NOT NULL AUTO_INCREMENT,
  `rejected` TINYINT NOT NULL DEFAULT '0',
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `tempPasswordIssuedDate` DATE NULL DEFAULT NULL,
  `suspensionEndDate` DATETIME NULL DEFAULT NULL,
  PRIMARY KEY (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 10041005
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`posts`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`posts` (
  `postId` INT NOT NULL AUTO_INCREMENT,
  `boardType` ENUM('employment', 'event', 'exam', 'job', 'notice', 'practice', 'theory', 'all') NOT NULL,
  `userId` INT NOT NULL,
  `title` VARCHAR(50) NOT NULL,
  `viewCounts` INT NOT NULL DEFAULT '0',
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `hospitalNames` TEXT NULL DEFAULT NULL,
  `reportedAt` TIMESTAMP NULL DEFAULT NULL,
  `scrapCounts` INT NOT NULL DEFAULT '0',
  `likeCounts` INT NOT NULL DEFAULT '0',
  `updatedAt` TIMESTAMP NULL DEFAULT NULL,
  `content` TEXT NOT NULL,
  PRIMARY KEY (`postId`),
  INDEX `FK_ae05faaa55c866130abef6e1fee` (`userId` ASC) VISIBLE,
  INDEX `IDX_POST_ID_BOARD_TYPE` (`postId` ASC, `boardType` ASC) VISIBLE,
  CONSTRAINT `FK_ae05faaa55c866130abef6e1fee`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 93
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`comments`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`comments` (
  `commentId` INT NOT NULL AUTO_INCREMENT,
  `content` VARCHAR(300) NOT NULL,
  `reportedAt` TIMESTAMP NULL DEFAULT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `userId` INT NOT NULL,
  `postId` INT NOT NULL,
  `boardType` ENUM('employment', 'event', 'exam', 'job', 'notice', 'practice', 'theory', 'all') NOT NULL,
  `updatedAt` TIMESTAMP NULL DEFAULT NULL,
  `deletedAt` TIMESTAMP NULL DEFAULT NULL,
  PRIMARY KEY (`commentId`),
  INDEX `FK_7e8d7c49f218ebb14314fdb3749` (`userId` ASC) VISIBLE,
  INDEX `FK_918d01e962dc782bc2fbe89c94c` (`postId` ASC, `boardType` ASC) VISIBLE,
  CONSTRAINT `FK_7e8d7c49f218ebb14314fdb3749`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_918d01e962dc782bc2fbe89c94c`
    FOREIGN KEY (`postId` , `boardType`)
    REFERENCES `gannies`.`posts` (`postId` , `boardType`))
ENGINE = InnoDB
AUTO_INCREMENT = 96
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`deleted_users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`deleted_users` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `userId` INT NOT NULL,
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `deletionReason` VARCHAR(255) NULL DEFAULT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 6
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`files`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`files` (
  `fileId` INT NOT NULL AUTO_INCREMENT,
  `url` VARCHAR(255) NOT NULL,
  `postId` INT NOT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `fileType` VARCHAR(255) NOT NULL,
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `fileName` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`fileId`),
  INDEX `FK_3d97c727c9f600ceff4ab57cd6d` (`postId` ASC) VISIBLE,
  CONSTRAINT `FK_3d97c727c9f600ceff4ab57cd6d`
    FOREIGN KEY (`postId`)
    REFERENCES `gannies`.`posts` (`postId`))
ENGINE = InnoDB
AUTO_INCREMENT = 23
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`images`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`images` (
  `url` VARCHAR(255) NOT NULL,
  `postId` INT NOT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `imageId` INT NOT NULL AUTO_INCREMENT,
  `deletedAt` DATETIME NULL DEFAULT NULL,
  `postPostId` INT NULL DEFAULT NULL,
  `fileType` VARCHAR(255) NOT NULL,
  PRIMARY KEY (`imageId`),
  INDEX `FK_cd4bca5deb9899ddc024a0750a9` (`postPostId` ASC) VISIBLE,
  CONSTRAINT `FK_cd4bca5deb9899ddc024a0750a9`
    FOREIGN KEY (`postPostId`)
    REFERENCES `gannies`.`posts` (`postId`))
ENGINE = InnoDB
AUTO_INCREMENT = 10
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`likes`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`likes` (
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `likeId` INT NOT NULL AUTO_INCREMENT,
  `userId` INT NOT NULL,
  `postId` INT NOT NULL,
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`likeId`),
  UNIQUE INDEX `IDX_74b9b8cd79a1014e50135f266f` (`userId` ASC, `postId` ASC) VISIBLE,
  INDEX `FK_e2fe567ad8d305fefc918d44f50` (`postId` ASC) VISIBLE,
  CONSTRAINT `FK_cfd8e81fac09d7339a32e57d904`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_e2fe567ad8d305fefc918d44f50`
    FOREIGN KEY (`postId`)
    REFERENCES `gannies`.`posts` (`postId`))
ENGINE = InnoDB
AUTO_INCREMENT = 44
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`logins`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`logins` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `loginIp` VARCHAR(255) NOT NULL,
  `updatedAt` TIMESTAMP(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6) ON UPDATE CURRENT_TIMESTAMP(6),
  `user_login_logs` INT NULL DEFAULT NULL,
  PRIMARY KEY (`id`),
  INDEX `FK_0c0d4732f97c053a31995f25341` (`user_login_logs` ASC) VISIBLE,
  CONSTRAINT `FK_0c0d4732f97c053a31995f25341`
    FOREIGN KEY (`user_login_logs`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 532
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`rejected_users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`rejected_users` (
  `rejectedId` INT NOT NULL AUTO_INCREMENT,
  `userId` INT NOT NULL,
  `rejectedReason` VARCHAR(255) NULL DEFAULT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`rejectedId`))
ENGINE = InnoDB
AUTO_INCREMENT = 6
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`replies`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`replies` (
  `content` VARCHAR(300) NOT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `replyId` INT NOT NULL AUTO_INCREMENT,
  `userId` INT NOT NULL,
  `commentId` INT NOT NULL,
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `postId` INT NOT NULL,
  `reportedAt` TIMESTAMP NULL DEFAULT NULL,
  `updatedAt` TIMESTAMP NULL DEFAULT NULL,
  PRIMARY KEY (`replyId`),
  INDEX `FK_3f3aaa45827962b1988ba2cf29f` (`commentId` ASC) VISIBLE,
  INDEX `FK_e2877ab282e45ccfd2b2d0fd20e` (`userId` ASC) VISIBLE,
  INDEX `FK_a7a9891ac3f29b375a2ec544d97` (`postId` ASC) VISIBLE,
  CONSTRAINT `FK_3f3aaa45827962b1988ba2cf29f`
    FOREIGN KEY (`commentId`)
    REFERENCES `gannies`.`comments` (`commentId`),
  CONSTRAINT `FK_a7a9891ac3f29b375a2ec544d97`
    FOREIGN KEY (`postId`)
    REFERENCES `gannies`.`posts` (`postId`),
  CONSTRAINT `FK_e2877ab282e45ccfd2b2d0fd20e`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 72
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`report_comments`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`report_comments` (
  `reportCommentId` INT NOT NULL AUTO_INCREMENT,
  `reportedReason` ENUM('pornography', 'slander/profanity', 'spam', 'other') NULL DEFAULT NULL,
  `otherReportedReason` VARCHAR(100) NULL DEFAULT NULL,
  `userId` INT NOT NULL,
  `reportedUserId` INT NOT NULL,
  `commentId` INT NOT NULL,
  `status` ENUM('pending', 'completed', 'rejected') NOT NULL DEFAULT 'pending',
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`reportCommentId`),
  INDEX `FK_a4d36217b64bfd17b327325230b` (`userId` ASC) VISIBLE,
  INDEX `FK_ff5118cd07c7599cbe36da6ada7` (`reportedUserId` ASC) VISIBLE,
  INDEX `FK_799d3702b13af4231d609197af1` (`commentId` ASC) VISIBLE,
  CONSTRAINT `FK_799d3702b13af4231d609197af1`
    FOREIGN KEY (`commentId`)
    REFERENCES `gannies`.`comments` (`commentId`),
  CONSTRAINT `FK_a4d36217b64bfd17b327325230b`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_ff5118cd07c7599cbe36da6ada7`
    FOREIGN KEY (`reportedUserId`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 38
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`report_posts`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`report_posts` (
  `reportPostId` INT NOT NULL AUTO_INCREMENT,
  `reportedReason` ENUM('pornography', 'slander/profanity', 'spam', 'other') NULL DEFAULT NULL,
  `otherReportedReason` VARCHAR(100) NULL DEFAULT NULL,
  `userId` INT NOT NULL,
  `reportedUserId` INT NOT NULL,
  `postId` INT NOT NULL,
  `status` ENUM('pending', 'completed', 'rejected') NOT NULL DEFAULT 'pending',
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`reportPostId`),
  INDEX `FK_592410829e36e7bf965a79aad48` (`userId` ASC) VISIBLE,
  INDEX `FK_5327dd6988e74e350500214510a` (`postId` ASC) VISIBLE,
  INDEX `FK_ce258fe04d141043a93549091f3` (`reportedUserId` ASC) VISIBLE,
  CONSTRAINT `FK_5327dd6988e74e350500214510a`
    FOREIGN KEY (`postId`)
    REFERENCES `gannies`.`posts` (`postId`),
  CONSTRAINT `FK_592410829e36e7bf965a79aad48`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_ce258fe04d141043a93549091f3`
    FOREIGN KEY (`reportedUserId`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 76
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`report_replies`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`report_replies` (
  `reportReplyId` INT NOT NULL AUTO_INCREMENT,
  `userId` INT NOT NULL,
  `reportedUserId` INT NOT NULL,
  `replyId` INT NOT NULL,
  `reportedReason` ENUM('pornography', 'slander/profanity', 'spam', 'other') NULL DEFAULT NULL,
  `otherReportedReason` VARCHAR(100) NULL DEFAULT NULL,
  `status` ENUM('pending', 'completed', 'rejected') NOT NULL DEFAULT 'pending',
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`reportReplyId`),
  INDEX `FK_a4bd198c014e67c7d3436dfecce` (`userId` ASC) VISIBLE,
  INDEX `FK_91dbf16c01da074e2c1338ea2ba` (`replyId` ASC) VISIBLE,
  INDEX `FK_9f2ee7f2aa8abfb0393080b8457` (`reportedUserId` ASC) VISIBLE,
  CONSTRAINT `FK_91dbf16c01da074e2c1338ea2ba`
    FOREIGN KEY (`replyId`)
    REFERENCES `gannies`.`replies` (`replyId`),
  CONSTRAINT `FK_9f2ee7f2aa8abfb0393080b8457`
    FOREIGN KEY (`reportedUserId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_a4bd198c014e67c7d3436dfecce`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`))
ENGINE = InnoDB
AUTO_INCREMENT = 25
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`scraps`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`scraps` (
  `scrapId` INT NOT NULL AUTO_INCREMENT,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `userId` INT NOT NULL,
  `postId` INT NOT NULL,
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  PRIMARY KEY (`scrapId`),
  UNIQUE INDEX `IDX_5e0baa3b2a453f0db27de78d62` (`postId` ASC, `userId` ASC) VISIBLE,
  INDEX `FK_8a56e35afc9ae986d2323d1e33a` (`userId` ASC) VISIBLE,
  CONSTRAINT `FK_8a56e35afc9ae986d2323d1e33a`
    FOREIGN KEY (`userId`)
    REFERENCES `gannies`.`users` (`userId`),
  CONSTRAINT `FK_e60ba9329a52fac549e2fc5f207`
    FOREIGN KEY (`postId`)
    REFERENCES `gannies`.`posts` (`postId`))
ENGINE = InnoDB
AUTO_INCREMENT = 72
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


-- -----------------------------------------------------
-- Table `gannies`.`suspended_users`
-- -----------------------------------------------------
CREATE TABLE IF NOT EXISTS `gannies`.`suspended_users` (
  `id` INT NOT NULL AUTO_INCREMENT,
  `suspensionReason` VARCHAR(255) NOT NULL,
  `suspensionDuration` ENUM('1w', '2w', '3w', '4w') NOT NULL,
  `createdAt` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `deletedAt` DATETIME(6) NULL DEFAULT NULL,
  `suspensionEndDate` DATETIME NULL DEFAULT NULL,
  `userId` INT NOT NULL,
  `suspensionCount` INT NOT NULL DEFAULT '1',
  PRIMARY KEY (`id`))
ENGINE = InnoDB
AUTO_INCREMENT = 31
DEFAULT CHARACTER SET = utf8mb4
COLLATE = utf8mb4_0900_ai_ci;


SET SQL_MODE=@OLD_SQL_MODE;
SET FOREIGN_KEY_CHECKS=@OLD_FOREIGN_KEY_CHECKS;
SET UNIQUE_CHECKS=@OLD_UNIQUE_CHECKS;
```

</details>

***

# dbdiagram 사이트

#### https://dbdiagram.io/home
- export로 이미지, pdf 추출 가능
- 이미지가 굉장히 흐릿하게 나와서 pdf 추출후 이미지로 변환하는게 나음.
- 링크 공유해서 온라인으로 접속하여 볼 수 있도록 하는 방법도 있음.

![image](https://github.com/user-attachments/assets/2420f559-0900-41c4-b93b-8c05636a48ef)

<details>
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

</details>