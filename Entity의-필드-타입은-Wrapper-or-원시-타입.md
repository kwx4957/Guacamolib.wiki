먼저 Wrapper 과 primitive 중 어떤 타입으로 가져가는 것이 맞을까?

wrapper의 경우
- 인스턴스화 되어 성능상에서 영향을 끼칠수 있다.
- 멀티스레드에서 사용이 가능하다.
- id가 0 과 null를 구분할 수 있다.

primitive의 경우 
- 성능상 이점을 가진다

JPA는 원시타입도 허용한다 
hinbernate는 non- primitive type 사용을 권장한다.

이러한 이유로 wrapper을 선택하고 id가 아닌 다른 필드 타입 또한 일관되게 Wapper로 가져갈 것이다.

https://docs.jboss.org/hibernate/orm/5.3/userguide/html_single/Hibernate_User_Guide.html#entity-pojo-identifier
https://docs.oracle.com/javaee/6/tutorial/doc/bnbqa.html#bnbqf
