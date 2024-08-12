# 현재 상황 요약

- 기존 방식: DTO 하나당 파일 하나를 생성하여 모듈별 DTO 폴더에 관리
- 문제점: 파일 개수 증가에 따른 관리의 어려움
- 개선 목표: 모듈별 DTO를 하나의 파일에 통합하여 관리

# 해결 방안 

1. 단일 파일로 통합:
- 각 모듈의 모든 DTO를 하나의 TypeScript 파일 (.ts)에 정의함.
- 예시: user.dtos.ts 파일 안에 PostUserInfoDto, ResetPasswordDto 등을 함께 선언함.

2. 모듈 내부에서 관리:
- 각 DTO 파일은 해당 모듈의 dtos 디렉토리에 위치시킴.
- 이렇게 하면 모듈별로 DTO를 명확하게 구분하고 관리할 수 있음.

3. 명명 규칙
- DTO 파일의 이름은 모듈 이름과 dtos를 결합
- 예시: user.module.ts에 속하는 DTO 파일은 user.dtos.ts로 명명
