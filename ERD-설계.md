# ERD 설계
## ✔️ category
- 모임의 카테고리에 대한 정보를 가지고 있는 테이블
- 하나의 카테고리에는 여러개의 meeting이 등록될 수 있다.     

| Name | Description | Type | Constraints |
| --- | --- | --- | --- |
| category_id | 카테고리의 고유한 아이디 | BIGINT(20) | PK, AUTO INCREMENT |
| category_name | 카테고리의 이름 (중복 허용 X) | VARCHAR(20) | UNIQUE |
| created_by | 카테고리를 등록한 사용자 | VARCHAR(255)| NN |
| updated_by | 카테고리를 수정한 사용자 | VARCHAR(255)| NN |
| created_date | 카테고리를 등록한 시간 | DATETIME | NN |
| updated_date | 카테고리를 수정한 시간 | DATETIME | NN |

<br>

## ✔️ meeting
- 모임에 대한 정보를 나타내는 테이블
- 하나의 모임은 여러개의 member_meeting 을 가질 수있다.
        
| Name | Description | Type | Constraints |
| --- | --- | --- | --- |
| meeting_id | 모임의 고유한 아이디 | BIGINT(20) | PK, AUTO INCREMENT |
| category_id | 카테고리의 고유한 아이디  (category 테이블의 category_id) | BIGINT(20) | FK |
| meeting_name | 모임의 이름 | VARCHAR(45) | NN |
| meeting_description | 모임에 대한 설명 | VARCHAR(255) | NN |
| meeting_data | 모임 날짜 | DATETIME | NN |
| meeting_place | 모임 장소 | VARCHAR(45) | NN |
| current_people | 모임 등록 자 수 | INT(11) | NN |
| meeting_people | 모임 총 인원 | INT(11) | NN |
| meeting_image | 모임 이미지 | VARCHAR(40) |  |
| created_by | 모임을 등록한 사용자 | VARCHAR(255) | NN |
| created_date | 모임을 등록한 시간 | DATETIME | NN |
| updated_date | 모임을 수정한 시간 | DATETIME | NN |

<br>

## ✔️ member
- 멤버에 대한 정보를 가지고 있는 테이블
- 한명의 member는 여러 member_meeting에 등록될 수 있다.
        
| Name | Description | Type | Constraints |
| --- | --- | --- | --- |
| member_id | 멤버의 고유한 아이디 | BIGINT(20) | PK, AUTO INCREMENT |
| email | 멤버의 이메일 (종복 허용 X) | VARCHAR(255) | UNIQUE |
| password | 멤버의 비밀번호 | VARCHAR(100) | NN |
| nickname | 델리에서 사용할 이름 | VARCHAR(25) | NN |
| member_type | 멤버의 유형 (어드민인지, 사용자 구분) | ENUM('admin', 'user') | NN |
| created_date | 계정을 생성 시간 | DATETIME | NN |
| update_date | 계정 정보를 변경 시간 | DATETIME | NN |

<br>

## ✔️ member_meeting
- 모임과 모임에 참석할 멤버의 정보를 가지고 있는 테이블
- member_meeting은 여러 meeting과 여러 member를 가질 수 있다.
        
| Name | Description | Type | Constraints |
| --- | --- | --- | --- |
| group_id | 모임의 고유한 아이디 | BIGINT(20) | PK, AUTO INCREMENT |
| meeting_id | meeting 테이블 meeting_id | BIGINT(20) | FK |
| member_id | member 테이블  member_id | BIGINT(20) | FK |
| created_by | 사용자가 모임에 참석신청을 한 시간 | DATETIME | NN |