# 인덱스와 B+Tree

InnoDB 테이블은 PK 순서로 정렬된 B+Tree(클러스터드 인덱스) 자체이고, 보조 인덱스는 따로 정렬된 B+Tree입니다. 보조 인덱스의 리프에는 행 전체가 아니라 PK가 들어 있습니다.

- 관련: [[개념-InnoDB-락-종류]] · [[문제해결-03-거래-내역-커서와-인덱스-순서-불일치]] · [[실험-01-거래-내역-커서-실행-계획-비교]]
- 공식 문서: [MySQL 8.0: Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html) · [The Physical Structure of an InnoDB Index](https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html) · [Comparison of B-Tree and Hash Indexes](https://dev.mysql.com/doc/refman/8.0/en/index-btree-hash.html) · [MySQL Glossary: B-tree](https://dev.mysql.com/doc/refman/8.0/en/glossary.html) · [Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.0/en/multiple-column-indexes.html) · [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html) · [EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.0/en/explain-output.html)

---

## 1. 구조

![InnoDB 인덱스 구조](images/concept-btree.png)

| | 클러스터드 인덱스 (PK) | 보조 인덱스 |
|---|---|---|
| 정렬 기준 | PK | 인덱스 컬럼 → PK |
| 리프에 있는 것 | 행 전체 | 인덱스 컬럼 값 + PK |
| 보조 인덱스로 찾은 뒤 | - | 다른 컬럼이 필요하면 PK로 클러스터드 인덱스를 다시 찾음 |

같은 높이(level)의 인덱스 페이지는 앞뒤 페이지와 이중 연결 리스트로 이어져 있어, 범위 조회는 시작점을 찾은 뒤 리프를 따라 옆으로 읽습니다. MySQL 소스의 페이지 헤더 정의(`fil0types.h`)에 적혀 있습니다: B-tree index pages (FIL_PAGE_TYPE contains FIL_PAGE_INDEX) on the same PAGE_LEVEL are maintained as a doubly linked list via FIL_PAGE_PREV and FIL_PAGE_NEXT in the collation order of the smallest user record on each page ([mysql-server 8.0 `fil0types.h`](https://github.com/mysql/mysql-server/blob/8.0/storage/innobase/include/fil0types.h)).

필요한 컬럼이 모두 보조 인덱스에 있으면 PK로 다시 찾지 않습니다(커버링 인덱스).

## 2. 왜 B+Tree를 쓰나

MySQL 문서는 InnoDB 인덱스를 B-tree라고 부릅니다(With the exception of spatial indexes, InnoDB indexes are B-tree data structures). 레코드가 리프 페이지에 저장되는 구조라(Index records are stored in the leaf pages of their B-tree), 흔히 B+Tree라고 부릅니다.

### 이유 1. 항상 정렬되어 있어 같다 조건과 범위 조건 모두 빠르다

용어집의 설명입니다(MySQL Glossary: B-tree).

- The structure is kept sorted at all times, enabling fast lookup for exact matches (equals operator) and ranges (for example, greater than, less than, and BETWEEN operators).

정렬되어 있으므로 찾을 값이 들어갈 자리까지 루트에서 리프로 한 경로만 내려가면 됩니다. 유니크 인덱스의 중복 검사도 같습니다. 새 키가 들어갈 위치를 찾아가 그 자리에 같은 키가 있는지만 보면 되고, 테이블 전체를 볼 필요가 없습니다. 범위 조회는 시작점을 찾은 뒤 리프를 따라 옆으로 읽습니다.

### 이유 2. 노드 하나에 자식이 많아 트리가 낮다

- Because B-tree nodes can have many children, a B-tree is not the same as a binary tree, which is limited to 2 children per node.
- The default size of an index page is 16KB.

노드 하나가 16KB 페이지라 키를 많이 담고, 그만큼 자식이 많습니다. 탐색 비용은 O(log N)으로 이진 탐색 트리와 같은 차수지만, 로그의 밑이 2가 아니라 한 페이지에 담기는 자식 수라 높이가 훨씬 낮습니다. 높이가 곧 루트에서 리프까지 읽는 페이지 수이므로, 디스크나 버퍼 풀에서 읽는 페이지가 적습니다.

### 해시 인덱스와 비교

같은 문서(Comparison of B-Tree and Hash Indexes)의 설명입니다.

| | B-tree | 해시 |
|---|---|---|
| 같다 조건 | 가능 | 가능 (used only for equality comparisons that use the = or <=> operators, but are very fast) |
| 범위 조건 | 가능 (=, >, >=, <, <=, BETWEEN) | 불가 |
| ORDER BY | 인덱스 순서로 정렬 없이 읽을 수 있음 | 불가 (The optimizer cannot use a hash index to speed up ORDER BY operations) |
| 복합 인덱스의 앞부분만 | 가능 (왼쪽 접두사) | 불가 (Only whole keys can be used to search for a row) |

MiniPG는 주문 번호처럼 같다 조건으로 찾는 곳도 있지만, 거래 내역처럼 `(m_id, transacted_at)` 범위를 정렬된 순서로 읽는 곳이 많아([[API-05-거래-내역]]) 정렬과 범위를 지원하는 B-tree가 맞습니다. 용어집에 따르면 사용자가 만드는 해시 인덱스는 MEMORY 스토리지 엔진에서만 쓸 수 있습니다.

## 3. 복합 인덱스의 컬럼 순서

복합 인덱스 `(a, b, c)`는 a로 정렬하고, a가 같으면 b, b가 같으면 c로 정렬합니다. 그래서

- **같다(=) 조건 컬럼을 앞에, 범위 조건 컬럼을 뒤에** 둡니다. 범위 조건 뒤의 컬럼은 정렬 순서를 이용하지 못합니다.
- `ORDER BY`가 인덱스 순서와 같으면 정렬(Sort) 없이 읽습니다.
- **왼쪽 접두사만 찾는 데 쓸 수 있습니다.** 문서: any leftmost prefix of the index can be used by the optimizer to look up rows. 그리고 MySQL cannot use the index to perform lookups if the columns do not form a leftmost prefix of the index.

결제의 `uk_payment_mid_order_id (m_id, order_id)`에 대입하면 이렇습니다([Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.0/en/multiple-column-indexes.html)).

| 조건 | 이 인덱스로 찾을 수 있나 | 이유 |
|---|---|---|
| `m_id = ? AND order_id = ?` | 한 위치로 바로 찾아감 | 두 컬럼 모두 있음 |
| `m_id = ?` | 범위로 찾아감 | 왼쪽 접두사 |
| `order_id = ?` | 찾는 용도로 못 씀 | order_id는 m_id 안에서만 정렬되어 전체로는 흩어져 있음 |

주문 번호 조회를 항상 `m_id`와 함께 하는 것([[API-03-결제-조회]])은 다른 가맹점의 결제를 막는 이유와 함께, 이 인덱스를 그대로 타기 위해서이기도 합니다.

## 4. MiniPG에서 직접 확인한 것

거래 내역 커서 페이지네이션([[문제해결-03-거래-내역-커서와-인덱스-순서-불일치]], [[실험-01-거래-내역-커서-실행-계획-비교]]): 인덱스는 `(m_id, transacted_at)`인데 커서가 `id`였습니다.

| 경우 | 인덱스 | 읽은 행 | 정렬 |
|---|---|---|---|
| id 커서, 거래 많은 가맹점 첫 페이지 | PRIMARY | 200,198 | 없음 |
| id 커서, 거래 적은 가맹점 첫 페이지 | 보조 인덱스 | 1,000 | Sort |
| (transacted_at, id) 커서 | 보조 인덱스 | 100 | 없음 |

커서를 인덱스 순서와 같은 `(transacted_at, id)`로 바꾸자 가맹점과 페이지 위치에 상관없이 100행만 읽었습니다. id를 끝에 둔 것은 같은 시각의 거래를 구분하기 위해서입니다.

결제 만료의 `(status, requested_at)` 인덱스는 status가 같다 조건, requested_at이 범위 조건이라 순서가 맞고, `EXPLAIN`에서 두 컬럼을 모두 썼습니다(`type=range`, `key_len=90`). 다만 status가 VARCHAR라 알파벳 순서로 정렬되고, 이 정렬이 데드락의 위치를 정했습니다([[개념-데드락]]).
