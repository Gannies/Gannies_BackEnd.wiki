# 코딩 컨벤션
| 명칭       | 컨벤션    | 예시                                             |
|--------------------|----------|-----------------|
| **테이블명** | snake_case (Entity 생성시) | ex. user_profiles, order_details    |
| **변수명** | camelCase | ex. user_profiles, order_details |
| **인터페이스** | IPascalCase (I와 대문자로 시작) | ex. IUserProfile, IOrderDetails |
| **enum 타입** | EPascalCase (E와 대문자로 시작) | ex. EUserStatus, EOrderType |
| **파일명** | kebab-case (단어 사이에 하이픈) | ex. user-profile.ts, order-details.js |
| **entity 파일명** | kebab-case (단어 사이에 하이픈)와 .entity 추가 | ex. users.entity.ts, orders.entity.js |
| **모듈, 파일명** | 복수명사 | ex. users, orders |

# TypeScript 파일
- 타입은 모듈 안에 타입 이름이랑 같은 폴더를 만들고, 타입 1개마다 파일 1개씩 넣고 index.ts로 묶어두었음.
- 이는 각 type을 파일별로 별도 생성하여 오류 발생시 찾기 쉽도록 하고, import할 때 enums 폴더에서 한번에 불러오도록 하기 위함임.

ex.
```
src/
│
└─── enums/
     │   index.ts
     │
     └─── suspension-duration-enum.ts
     └─── suspension-reason.ts
```

< suspension-reason.ts >
```
export enum ESuspensionReason {
  PORNOGRAPHY = 'pornography', // 음란물
  SLANDER_PROFANITY = 'slander/profanity', // 비방/욕설
  SPAM = 'spam', // 스팸/도배
  OTHER = 'other', // 기타 (100자 이내)
}
```
< index.ts >
```
export * from './suspension-duration-enum';
export * from './suspension-reason';
```

import할 때 
```import { ESuspensionDuration, ESuspensionReason } from '../enums'; ```