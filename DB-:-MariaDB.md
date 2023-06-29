<html>
<body>
<!--StartFragment--><h1> ✔️ Maria DB 선택</h1>
<h2>Daily 프로젝트 DB에 대한 생각</h2>
<ul>
<li>다뤄야할 데이터 양이 예상된다.</li>
<li>테이블의 갯수가 많지 않고 여러 테이블을 결합하여 다룰 일이 없다.</li>
<li>요청에 따라 데이터가 사용되는 목적이 정해져 있으며 다양한 주제에 의해 데이터를 추출할 일이 없다.</li>
</ul>
<br>
MariaDB는 MySQL에서 파생된 DBMS이고 차이점은 MySQL의 유료 버전에서 제공하는 기능 및 추가적으로 제공하는 기능이 있다는 것외에는 크게 없는 것 같아 특징은 MySQL과 PostgreSQL로 비교하였습니다.

<h3> DBMS(Database Management System)란? </h3>
데이터베이스에 접근할 수 있게 하는 시스템을 말한다.
SQL로 작성된 쿼리를 통해 데이터를 관리할 수 있다.<br>
*SQL(Structured Query Language)은 데이터베이스에 접근하기위해 사용되는 언어이다.
<br> 
<hr>
<h2>MySQL vs PostgreSQL</h2>


MySQL | PostgreSQL
-- | --
멀티 스레드 | 멀티 프로세스
클러스트 구조 | 비 클러스트 구조
MVCC 방식 : Undo Segment | MVCC 방식 : MGA
REPEATABLE READ | READ COMMITED
구조화된 SQL문 | SQL문과 NOSQL문 지원
<br>

<h3>1. 멀티 스레드 vs 멀티 프로세스</h3>
<p>MySQL은 멀티 스레드 기반이기 때문에 여러 테이블을 조합하여 하나의 쿼리문으로 만들어주는 join식이 중첩 루프 조인 및 복잡한 쿼리들이 하나의 코어 안에서 이뤄진다.</p>
<p>반면 PostgreSQL은 멀티 프로세스 기반이기 때문에 복잡한 쿼리식들을 처리할 때 여러개의 CPU 안에서 이뤄진다.</p>
<p>⇒ 처리해야하는 데이터가 방대하고 여러 데이터들을 다룰 때는 여러 CPU를 사용하여 처리하는 것이 더 빠르고, 효율적일 수 있지만 여러 CPU를 사용하지 않아도 될 정도의 데이터를 다룬다면 CPU 낭비로 이어질 수 있다.</p>
<p><strong>⇒ 어느정도 예상 가능한 데이터를 다룰 예정이기 때문에 멀티 CPU를 요하는 PostgreSQL보다는 MySQL이 리소스 낭비를 막을 수 있을 것이다.</strong></p>
<br>
<h3>2. MVCC 방식</h3>
<p>MySQL의 UndoSegment 방식은 UPDATE 작업시 대상 데이터를 수정하고 기존 데이터는 Undo라는 영역에 저장해놓는 방식이다.</p>
<p>PostgreSQL은 MGA 방식으로 UPDATE 작업 시 수정된 데이터를 새로 생성하고 기존 데이터는 VACCUM이란 처리를 해줌으로써 삭제를 한다.</p>
<p><strong>⇒ UPDATE 작업이 이뤄질 시 PostgreSQL은 새로운 데이터를 생성하는 것과 마찬가지이기 때문에 매번 인덱스 수정작업이 이뤄진다.</strong></p>
<p><strong>UPDATE 작업이 많이 필요한 경우라면  MySQL보다 성능이 저하될 수 있다.</strong></p>
<br>
<h3>3. Transaction Isolation</h3>
<p>MySQL Isolation 단계는 REPEARABLE READ 단계로 여러 SELECT 작업이 한 트랜잭션안에서 수행될 때 다른 트랜잭션에 의해 UPDATE되어도 기존 데이터를 가져오게 함으로써 한 트랜잭션 내에서 다른 데이터를 가져올 일이 없다.</p>
<p>PostgreSQL은 READ COMMITED 단계로 한 트랜잭션 내에 SELECT문이 여러번 수행되는 과정에서 다른 트랜잭션에 의해 UPDATE 수행문이 commit된다면 UPDATE된 데이터를 가져올 수 있다. 그렇기 때문에 별도의 작업이 필요하다.</p>
<p><strong>⇒ 데이터를 수정할 일이 많고 SELECT문을 자주 사용되게 되는 경우라면 MySQL을 사용하는 것이 데이터 다룰 시에 편하다.</strong></p>
<br>
<h3>4. SQL</h3>
<p>MySQL은 구조화된, 정해진 SQL문 내에서 데이터를 가져오고 조회할 수 있다.</p>
<p>PostgreSQL은 구조화된 SQL문 뿐만 아니라 NOSQL문을 사용할 수 있음으로써 데이터에 접근 시 다양한 방식으로 데이터에 접근이 가능하다.</p>
<p><strong>⇒ 데이터들을 사용하는 목적이 정해져있기 때문에 NOSQL문을 사용할 필요가 없고 다양한 이유로 데이터들을 다룰 일이 없다.</strong></p>
<br>
<h2> ✔️ 결론</h2>

**⇒ Daily 취미 소모임 사이트에서는 데이터를 분석하여 여러 다양한 목적에 맞는 데이터를 추출해오는 것보다는 각 요청에 맞게 정해진 데이터들을 갖고오고 데이터의 UPDATE 작업을 통해 정확한 값을 가져오는 작업들이 수행될 사이트이기 때문에 OLTP가 더 적합한 것 같다.**
<!--EndFragment-->
</body>
</html>