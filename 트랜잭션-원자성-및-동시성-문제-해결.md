# 🌏 분명 돈이 있었는데요 없었습니다 

[노션링크](https://adaptive-hen-d10.notion.site/b55427775d16438db0181662cad02bd6)

## 1. 동시성 문제 해결

### 1.1 문제 상황

<img width="1023" alt="스크린샷 2023-02-26 오후 2 43 42" src="https://user-images.githubusercontent.com/78461009/221401441-d2b70bca-7c9a-4451-92aa-c5d092f39914.png">

1. 고객 A와 차 수리 업체 B에서 동시에 계좌를 조회한다. 
    1. 고객 A가 조회한 금액 - 20000원
    2. 고객 B가 조회한 금액 - 20000원
2. 고객 A가 먼저 10000원을 계산하여 계좌 잔액이 10000원이 되었다.
3. 고객 A의 수정 사항을 DB에 반영한다.
4. 차 수리 업체 B가 뒤늦게 15000원을 계산하여 계좌 잔액을 5000원으로 변경한다.

동시성 문제를 처리하지 않으면 위와 같이 고객 A의 계좌 잔액은 5000원이 된다. 정상적으로 계좌 이체가 되었다면 차 수리 업체 B에서 결제가 실패하고 최종 계좌 잔액은 10000원이 되어야 한다.

### 1.2 해결

→ `**@Transaction`과 낙관적 락을 활용하여 해결**

```java
@Override
@Transactional
public TransferResponseDTO transfer(String from, String to, String password, int money) {
    Account fromAccount = getAccount(from);
    fromAccount.checkAccountPassword(password);
    Account toAccount = getAccount(to);
    toAccount.isFriend(friendshipRepository.findAllByOwnerId(fromAccount.getOwner().getUserId()));
    fromAccount.withdrawal(money);
    toAccount.deposit(money);
    return new TransferResponseDTO(toAccount.getOwner().getUsername() + "님 에게 " + money + " 원을 이체하였습니다.");
}
```

문제상황을 인지하고, 내 코드에도 저런 동시성 문제가 발생할지 생각해봤지만 동시성 문제가 발생할 가능성은 없어보였다.

<img width="911" alt="스크린샷 2023-02-26 오후 4 25 34" src="https://user-images.githubusercontent.com/78461009/221401462-dcccd77a-ea5e-4d73-93f8-bbb70ff27fd9.png">

일단 동시성 문제가 발생하는 원인은 **한번 조회했을 때의 값을 기억하고 있다는 것**이다.

차 수리 업체 B가 계산을 할 시점의 계좌 잔액이 10000원이라는 걸 안다면 출금 실패 오류가 발생하기 때문에 계좌 잔액을 업데이트할 수 없을테니 말이다. 근데 영속성 컨텍스트를 사용하면 어쨌든 같은 객체를 참조하게 된다. 고객 A가 먼저 계좌 잔액을 불러왔다면, 해당 계좌 엔티티는 영속성 컨텍스트에 저장되게 된다. 차수리 업체 B가 먼저 계좌 잔액을 불러온다 하더라도 똑같은 결과다.

<img width="911" alt="스크린샷 2023-02-26 오후 4 46 05" src="https://user-images.githubusercontent.com/78461009/221401489-62b8a9bb-66d9-45a6-a783-cfff23cc0d19.png">

위처럼 고객 A가 먼저 출금을 했다면 영속성 컨텍스트에 있는 계좌 엔티티의 계좌 잔액은 5000원이 된다. 

<img width="911" alt="스크린샷 2023-02-26 오후 4 48 04" src="https://user-images.githubusercontent.com/78461009/221401504-0cda043c-3364-4cba-b13e-edf2edf2eb76.png">

그래서 차 수리 업체 B가 결제를 진행할 때, 계좌 잔액이 부족하다는 에러가 뜰 것이다.

<img width="1488" alt="스크린샷 2023-02-26 오후 4 55 43" src="https://user-images.githubusercontent.com/78461009/221401512-30bf7a03-f6fa-41ad-93b7-c8c94ed5c8a7.png">

DB에서 직접 쿼리문도 던져봤다. 고객 A가 10000원을 출금하고 아직 커밋하지 않은 상태에서 차 수리업체 B가 15000원을 출금하려 시도했다. 그럼 innoDB 트랜잭션 격리 수준은 READ COMMITTED이기 때문에 차 수리 업체 B 쪽 업데이트를 미룬다. 

<img width="932" alt="스크린샷 2023-02-26 오후 4 59 19" src="https://user-images.githubusercontent.com/78461009/221401526-c40c54bb-d9d3-40c6-96a7-8216af81f678.png">

고객 A 쪽에서 commit을 하면, 차 수리 업체 B 쪽에서 보낸 update 쿼리가 실행된다. MySQL 서버 자체에는 영속성 컨텍스트가 관리하지 않으니 5000원으로 수정되어버렸다.

```java
@Override
@Transactional
public TransferResponseDTO transfer(String from, String to, String password, int money) {
    Account fromAccount = getAccount(from);
    fromAccount.checkAccountPassword(password);
    Account toAccount = getAccount(to);
    toAccount.isFriend(friendshipRepository.findAllByOwnerId(fromAccount.getOwner().getUserId()));
    fromAccount.withdrawal(money);
    toAccount.deposit(money);
    return new TransferResponseDTO(toAccount.getOwner().getUsername() + "님 에게 " + money + " 원을 이체하였습니다.");
}
```

코드를 다시 살펴보자. 

`@Transactional` 어노테이션을 사용하여 수동커밋 모드로 실행하여 트랜잭션 원자성이 보장되도록 하였다. 고객 A와 차 수리 업체 B가 동시에 A의 계좌를 조회 했다고 해도 똑같은 인덱스의 값이 조회될테니 둘 다 똑같은 엔티티 객체를 참조할 것이다. 그럼 A쪽에서 먼저 출금하여 계좌 엔티티의 값이 10000원이 되었고, 뒤늦게 차 수리 업체 B가 출금을 시도하려고 하면 에러가 발생한다.

```java
/* 비즈니스 로직 */
public void deposit(int money){
    this.amount += money;
}

public void withdrawal(int money){
    isPossible(money);
    this.amount -= money;
}
```

차 수리 업체 B 가 `withdrawl(int money)` 메서드를 호출하면 `isPossible`에 걸려서 잔액부족 에러가 터지게 된다. 그럼 차 수리 업체 B가 보낸 트랜잭션은 롤백이 되고, 고객 A의 트랜잭션만 정상 수행되어 커밋된다.

동시성 문제가 발생할 가능성이 없어보이는데 그래도 예상치 못한 동시성 문제가 있을까 싶어 낙관적 락을 적용하였다.

<img width="719" alt="스크린샷 2023-02-26 오후 5 13 59" src="https://user-images.githubusercontent.com/78461009/221401543-04bf8d1e-f3df-4233-a8c0-6cedf04a0c18.png">

낙관적 락은 엔티티가 수정될 때마다 버전을 달리한다. 그래서 처음 조회했던 엔티티와 버전이 달라졌을 때 예외를 발생시킨다.

처음 동시성 문제가 발생했던 상황을 생각해보자. 고객 A와 차 수리 업체 B가 동시에 계좌를 조회하고 고객 A쪽에서 먼저 결제를 했다. 그럼 엔티티의 버전이 2로 바뀐다. 차 수리 업체 B가 결제 시도를 하면 버전이 달라졌기 때문에 엔티티를 수정할 수 없다. 뒤늦게 재시도 하여 고객 A의 계좌를 조회하고 15000원을 출금하려고 하면, 이미 엔티티의 계좌 잔액은 10000원이기 때문에 잔액 부족이라는 예외가 떠서 트랜잭션이 커밋되지 않는다.

## 1.3 테스트

```java
@Test
void 계좌_이체_동시성() throws InterruptedException {
    // given
    String clientA = testData.createMember("owner111");
    String accountA = accountService.create(clientA, TestData.ACCOUNT_PASSWORD).getResource();
    testData.settingMoney(accountA); // clientA 계좌 잔액 : 20000원

    ExecutorService executorService = Executors.newFixedThreadPool(2);

    // when : 같은 스레드 내에서 동시에 출금
    Account target = testData.findAccountByNumber(accountA);
    executorService.submit(() -> {
        target.withdrawal(10000);
    });
    executorService.submit(() -> {
        target.withdrawal(15000);
    });

    executorService.shutdown();;
    executorService.awaitTermination(10, TimeUnit.SECONDS);

    int fromResult = testData.findAccountByNumber(accountA).getAmount();

    // when & then
    log.info("afterFromAccount = {}", fromResult);
    assertThat(fromResult).isEqualTo(10000);
}
```

테스트 코드는 `ExecutorService`를 이용하여 같은 스레드 내에서 동시에 출금되는 상황이 발생했을 때를 가정하여 짰다. 최종적으로 고객 A의 요청만 정상적으로 처리하여 커밋되어야 하기 때문에 고객 A의 계좌를 select 하여 잔액이 10000원인지 확인했다.

```java
@Test
void 계좌_이체_동시성_입금() throws InterruptedException {
    // given
    String clientA = testData.createMember("owner111");
    String accountA = accountService.create(clientA, TestData.ACCOUNT_PASSWORD).getResource();
    testData.settingMoney(accountA); // clientA 계좌 잔액 : 20000원

    ExecutorService executorService = Executors.newFixedThreadPool(2);

    // when : 같은 스레드 내에서 동시에 입금
    Account target = testData.findAccountByNumber(accountA);
    executorService.submit(() -> {
        target.deposit(10000);
    });
    executorService.submit(() -> {
        target.deposit(10000);
    });

    executorService.shutdown();;
    executorService.awaitTermination(10, TimeUnit.SECONDS);

    int fromResult = testData.findAccountByNumber(accountA).getAmount();

    // when & then
    log.info("afterFromAccount = {}", fromResult);
    assertThat(fromResult).isEqualTo(40000);
}
```

입금의 경우에도 테스트 코드가 통과했다.

# 2. 트랜잭션 원자성 보장

## 2.1 해결

```java
@Override
@Transactional
public TransferResponseDTO transfer(String from, String to, String password, int money) {
    Account fromAccount = getAccount(from);
    fromAccount.checkAccountPassword(password);
    Account toAccount = getAccount(to);
    toAccount.isFriend(friendshipRepository.findAllByOwnerId(fromAccount.getOwner().getUserId()));
    fromAccount.withdrawal(money);
    toAccount.deposit(money);
    return new TransferResponseDTO(toAccount.getOwner().getUsername() + "님 에게 " + money + " 원을 이체하였습니다.");
}
```

트랜잭션 원자성은 `@Transaction` 어노테이션을 활용했다. 

`@Transaction`어노테이션은 MySQL에서 수동 커밋모드를 시작하는 기능을 대신 수행한다. 따라서 트랜잭션을 실행하다가 중간에 런타임 오류가 발생하면 커밋하지 않고 바로 롤백한다. 

계좌 이체를 요청했는데

1. 친구가 아님
2. 잔액이 부족함
3. 계좌가 없는 계좌

와 같은 예외가 발생하면 계좌 이체를 종료해야한다. 따라서 위와 같은 예외 상황이 발생했을 때, 런타임 오류가 발생되도록 코드를 짰다.

## 2.2 에러 처리

```java
public enum AccountExceptionType implements BasicExceptionType {
    NOT_FRIEND("NOT_FRIEND", "해당 사용자와 거래할 수 없습니다.", HttpStatus.BAD_REQUEST),
    LACK_MONEY("LACK_MONEY", "잔액이 부족합니다.", HttpStatus.BAD_REQUEST),
    NOT_FOUND_ACCOUNT("NOT_FOUND_ACCOUNT", "계좌를 찾을 수 없습니다.", HttpStatus.BAD_REQUEST),
    FAIL_NOTIFY("FAIL_NOTIFY", "알람을 보내지 못했습니다.", HttpStatus.INTERNAL_SERVER_ERROR),
    NOT_EQUAL_PASSWORD("NOT_EQUAL_PASSWORD", "비밀번호가 일치하지 않습니다.", HttpStatus.BAD_REQUEST)
    ;

    private final String errorCode;
    private final String message;
    private final HttpStatus httpStatus;

    @Override
    public String getErrorCode() {
        return errorCode;
    }

    @Override
    public String getMessage() {
        return message;
    }

    @Override
    public HttpStatus getHttpStatus() {
        return httpStatus;
    }
}
```

예외 처리는 Enum 클래스를 활용했다.

스프링을 처음 배웠을 땐, 책에서 시키는 대로 혹은 강의에서 시키는대로 대충 RuntimeException을 상속받은 예외 클래스를 상속하여 throw new로 예외 객체를 생성하여 예외를 던졌다. 하지만 그렇게 계속 클래스를 생성하다보니 예외가 많아졌을 때 관리하기 힘들고, 중복된 코드가 많아졌다.

```java
@Getter
public class BusinessException extends RuntimeException{

    private final BasicExceptionType basicExceptionType;

    public BusinessException(BasicExceptionType basicExceptionType) {
        super(basicExceptionType.getMessage());
        this.basicExceptionType = basicExceptionType;
    }
}
```

그래서 RuntimeException을 상속받는 클래스는 딱 하나만 만들어두고 예외를 터트릴 메시지와 상태코드만 달리해줄 타입만 따로 만들어줬다. 

```java
public interface BasicExceptionType {
    String getErrorCode();
    String getMessage();
    HttpStatus getHttpStatus();
}
```

타입 또한 클래스가 아닌 인터페이스로 만들어 기능 추가가 유연하도록 만들었다. 각 도메인 별로 enum 클래스만 만들어 타입만 지정해서 보내주면 되니까 한결 편해졌다.

## 2.3 테스트

### 2.3.1 계좌이체를 보낼 상대방이 친구인가?

```java
@Test
    void 계좌_이체_정상_실패_not_friend(){     /* 친구가 아닌 사람과 거래할 때 */
        // given
        String fromID = testData.createMember("owner111");
        String toID = testData.createMember("friend111");

        String from = accountService.create(fromID, TestData.ACCOUNT_PASSWORD).getResource();
        String to = accountService.create(toID, TestData.ACCOUNT_PASSWORD).getResource();

        testData.settingMoney(from);

        int before = testData.findAccountByNumber(from).getAmount();

        // when & then
        assertThrows(BusinessException.class,
                () -> {
                    try{
                        accountService.transfer(from, to, TestData.ACCOUNT_PASSWORD, TestData.MONEY);
                    }catch (BusinessException e){
                        log.info(e.getMessage()); // 해당 사용자와 거래할 수 없습니다.
                        throw e;
                    }
                });
        // 트랜잭션 원자성이 보장되었는지 확인, 보장되었다면 돈이 그대로 있어야 함
        int after = testData.findAccountByNumber(from).getAmount();
        assertThat(before).isEqualTo(after);
    }
```

### 2.3.2 계좌 이체할 만큼의 돈의 이상을 가지고 있는가?

```java
@Test
void 계좌_이체_정상_실패_lack_money(){     /* 통장에 잔고가 부족할 때 */
    // given
    String fromID = testData.createMember("owner111");
    String toID = testData.createMember("friend111");
    friendshipService.addFriend(fromID, toID);

    String from = accountService.create(fromID, TestData.ACCOUNT_PASSWORD).getResource();
    String to = accountService.create(toID, TestData.ACCOUNT_PASSWORD).getResource();

    int before = testData.findAccountByNumber(from).getAmount();

    // when & then
    assertThrows(BusinessException.class,
            () -> {
                try{
                    accountService.transfer(from, to, TestData.ACCOUNT_PASSWORD, TestData.MONEY);
                }catch (BusinessException e){
                    log.info(e.getMessage()); // 잔액이 부족합니다.
                    throw e;
                }
            });
    // 트랜잭션 원자성이 보장되었는지 확인, 보장되었다면 돈이 그대로 있어야 함
    int after = testData.findAccountByNumber(from).getAmount();
    assertThat(before).isEqualTo(after);
}
```

<img width="279" alt="스크린샷 2023-02-26 오후 5 45 33" src="https://user-images.githubusercontent.com/78461009/221401557-bd485d8f-1150-41b4-86b9-108945f5c77d.png">

트랜잭션 원자성 보장과 동시성 문제 해결 테스트는 모두 통과했다.

# 고민

이번 챌린지를 수행하며 MySQL 8.0 책을 읽었다. 그런데 책에선 트랜잭션의 범위는 최소의 코드에만 적용하는 것이 좋다고 한다. 

```java
@Override
@Transactional
public TransferResponseDTO transfer(String from, String to, String password, int money) {
    Account fromAccount = getAccount(from);
    fromAccount.checkAccountPassword(password);
    Account toAccount = getAccount(to);
    toAccount.isFriend(friendshipRepository.findAllByOwnerId(fromAccount.getOwner().getUserId()));
    fromAccount.withdrawal(money);
    toAccount.deposit(money);
    return new TransferResponseDTO(toAccount.getOwner().getUsername() + "님 에게 " + money + " 원을 이체하였습니다.");
}
```

내 코드를 다시 보면 `@Transaction` 어노테이션이 메서드 전체를 관리하고 있다. 즉, transfer 메서드 내용 전체가 하나의 트랜잭션인 셈이다. 

MySQL의 innoDB 엔진의 락은 레코드를 잠그는 것이 아니라 인덱스를 잠그는 방식으로 처리된다. 이 말은 곧 변경해야 할 레코드를 찍기 위해 검색할 레코드에 모두 락을 건다는 뜻이다. 그래서 트랜잭션의 범위가 넓어지면 한 트랜잭션을 수행하는 동안 다른 레코드는 잠금이 걸리기 때문에 성능이 저하되지 않을까 우려됐다. 

그래서 따로 트랜잭션 핸들러를 만들고 계좌를 가져오는 부분과 입금/출금을 진행하는 부분 따로 트랜잭션을 걸었다.

```java
@Component
public class TransactionHandler {
    @Transactional(propagation = Propagation.REQUIRED)
    public void runInTransaction(Action action){
        action.act();
    }
    
    public interface Action{
        void act();
    }
}
```

```java
@Override
public TransferResponseDTO transfer(String from, String to, String password, int money) {
    Account fromAccount = getAccount(from);
    fromAccount.checkAccountPassword(password);
    Account toAccount = getAccount(to);
    toAccount.isFriend(friendshipRepository.findAllByOwnerId(fromAccount.getOwner().getUserId()));
    transactionHandler.runInTransaction(() -> {
        fromAccount.withdrawal(money);
        toAccount.deposit(money);
    });
    return new TransferResponseDTO(toAccount.getOwner().getUsername() + "님 에게 " + money + " 원을 이체하였습니다.");
}
```

```java
@Transactional(readOnly = true)
private Account getAccount(String userAccount) {
    return accountRepository.findAccountByNumber(userAccount)
            .orElseThrow(() -> new BusinessException(AccountExceptionType.NOT_FOUND_ACCOUNT));
}
```

계좌를 select 하여 가져오는 `getAccount` 메서드에는 읽기 모드의 `@Transactional` 어노테이션을 붙이고, 입금/출금 로직엔 따로 `runInTransaction` 핸들러 메서드를 넣어서 구현했다. 

테스트는 잘 돌아가지만 어딘가 미심쩍다. 제대로 트랜잭션 범위가 분리되어 적용되는지도 의문이다. 비밀번호 확인하는 로직과 친구가 맞는지 확인하는 로직은 트랜잭션을 안 걸어도 되는건지 왠지 모르게 불안하다. 이번 기회에 트랜잭션 범위는 어떻게 정하는 게 좋을지 공부해봐야겠다.