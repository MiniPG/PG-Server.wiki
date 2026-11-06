# 인덱스와 B+Tree

InnoDB 테이블은 PK 순서로 정렬된 B+Tree(클러스터드 인덱스) 자체이고, 보조 인덱스는 따로 정렬된 B+Tree입니다. 보조 인덱스의 리프에는 행 전체가 아니라 PK가 들어 있습니다.

- 관련: [[개념-InnoDB-락-종류]] · [[문제해결-03-거래-내역-커서와-인덱스-순서-불일치]] · [[실험-01-거래-내역-커서-실행-계획-비교]]
- 공식 문서: [MySQL 8.0: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html) · [Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.0/en/multiple-column-indexes.html) · [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html) · [EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html)

---

## 1. 구조

| | 클러스터드 인덱스 (PK) | 보조 인덱스 |
|---|---|---|
| 정렬 기준 | PK | 인덱스 컬럼 → PK |
| 리프에 있는 것 | 행 전체 | 인덱스 컬럼 값 + PK |
| 보조 인덱스로 찾은 뒤 | - | 다른 컬럼이 필요하면 PK로 클러스터드 인덱스를 다시 찾음 |

리프 페이지는 옆 페이지와 연결되어 있어, 범위 조회는 시작점을 찾은 뒤 리프를 따라 옆으로 읽습니다.

필요한 컬럼이 모두 보조 인덱스에 있으면 PK로 다시 찾지 않습니다(커버링 인덱스).

## 2. 복합 인덱스의 컬럼 순서

복합 인덱스 `(a, b, c)`는 a로 정렬하고, a가 같으면 b, b가 같으면 c로 정렬합니다. 그래서

- **같다(=) 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에** 둡니다. 범위 조건 뒤의 컬럼은 정렬 순서를 이용하지 못합니다.
- `ORDER BY`가 인덱스 순서와 같으면 정렬(Sort) 없이 읽습니다.

## 3. MiniPG에서 직접 확인한 것

거래 내역 커서 페이지네이션([[문제해결-03-거래-내역-커서와-인덱스-순서-불일치]], [[실험-01-거래-내역-커서-실행-계획-비교]]): 인덱스는 `(m_id, transacted_at)`인데 커서가 `id`였습니다.

| 경우 | 인덱스 | 읽은 행 | 정렬 |
|---|---|---|---|
| id 커서, 거래 많은 가맹점 첫 페이지 | PRIMARY | 200,198 | 없음 |
| id 커서, 거래 적은 가맹점 첫 페이지 | 보조 인덱스 | 1,000 | Sort |
| (transacted_at, id) 커서 | 보조 인덱스 | 100 | 없음 |

커서를 인덱스 순서와 같은 `(transacted_at, id)`로 바꾸자 가맹점과 페이지 위치에 상관없이 100행만 읽었습니다. id를 끝에 둔 것은 같은 시각의 거래를 구분하기 위해서입니다.

결제 만료의 `(status, requested_at)` 인덱스는 status가 같다 조건, requested_at이 범위 조건이라 순서가 맞고, `EXPLAIN`에서 두 컬럼을 모두 썼습니다(`type=range`, `key_len=90`). 다만 status가 VARCHAR라 알파벳 순서로 정렬되고, 이 정렬이 데드락의 위치를 정했습니다([[개념-데드락]]).
