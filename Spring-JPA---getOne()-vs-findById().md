오늘 기본에 구현해놓은 Repository를 인터페이스를 사용하는 Repository로 변경하는 작업중에 `findOne`이라는 메소드가 당연히 있는 줄 알았지만 아무리 찾아봐도 없어서 공식문서 + 블로그를 탐색하던 중 PK(Id)를 사용하여 검색하는 메소드를 찾아보았는데, 다음과 같이 2가지가 나옴

**getOne(ID id)**  |  **findById(ID id)**

둘 다 ID를 param으로 받음

처음 봤을 때 '둘 다 같은 의미 아님?' 이라 생각했으나 나눠놓은 이유가 있겠다 싶어 공식문서와 블로그를 다시 들여다 보았다.

---
**T getOne(ID id)**

Returns a reference to the entity with the given identifier. Depending on how the JPA persistence provider is implemented this is very likely to always return an instance and throw an EntityNotFoundException on first access. Some of them will reject invalid identifiers immediately.

Parameters:<br>
id - must not be null.

Returns:<br>
a reference to the entity with the given identifier.

See Also:<br>
[EntityManager#getReference(Class, Object)](https://docs.oracle.com/javaee/7/api/javax/persistence/EntityManager.html#getReference-java.lang.Class-java.lang.Object-) for details on when an exception is thrown.

---

**<T> T getReference(Class<T> entityClass, Object primaryKey)**

Get an instance, whose state may be lazily fetched. If the requested instance does not exist in the database, the EntityNotFoundException is thrown when the instance state is first accessed. (The persistence provider runtime is permitted to throw the EntityNotFoundException when getReference is called.) The application should not expect that the instance state will be available upon detachment, unless it was accessed by the application while the entity manager was open.

Parameters:<br>
entityClass - entity class<br>
primaryKey - primary key<br>

Returns:<br>
the found entity instance<br>

Throws:<br>
IllegalArgumentException - if the first argument does not denote an entity type or the second argument is not a valid type for that entity's primary key or is null<br>
EntityNotFoundException - if the entity state cannot be accessed

---

**Optional<T> findById(ID id)**

Retrieves an entity by its id.

Parameters:<br>
id - must not be null.

Returns:<br>
the entity with the given id or Optional#empty() if none found.

Throws:<br>
IllegalArgumentException - if id is null.

---

### 요약

|구분|getOne()|findById()|
|:---:|:---:|:---:|
|Loading 방식|Lazy-loading|Eager-loading|
|Returns or Throws|`Entity Reference` or `EntityNotFoundException`|`Entity` or `null`|
|Performance|△|▽|

**언제 뭘 써야함?**
- `getOne()` - 객체의 속성에 접근할 필요가 없을 때(User에서 User가 가지고 있는 Category에 접근할 필요가 없을 때)
- `findById()` - 객체의 모든 속성에 접근할 필요가 있을 때(User에서 Category에 접근할 필요가 있을 때)

- 문득 궁금해서 찾아본 것 [**em.getReference** vs **em.find**](https://stackoverflow.com/questions/1607532/when-to-use-entitymanager-find-vs-entitymanager-getreference-with-jpa)

---

[JpaRepository Reference](https://docs.spring.io/spring-data/jpa/docs/current/api/org/springframework/data/jpa/repository/JpaRepository.html)

[CrudRepository Reference](https://docs.spring.io/spring-data/commons/docs/current/api/org/springframework/data/repository/CrudRepository.html)

[Blog Reference 1](https://medium.com/@circlee7/jpa-getone-id-findone-id-aa9676dc666d)

[Blog Reference 2](https://www.javacodemonk.com/difference-between-getone-and-findbyid-in-spring-data-jpa-3a96c3ff)