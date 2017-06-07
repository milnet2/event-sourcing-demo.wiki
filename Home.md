# My opinion regarding the implementation

I've written it, so my opinion can't be that bad. Here is stuff I like:

##Stuff I like
###The replay-functionality in the tests with in-memory storage

A situation is described by a sequence of events. *"Replay"* will return
a *"state"* that captures this situation. the behavior can be checked
on the state. I think this is easy to read and understand even by
non-developers and may be mapped directly to business requirements.

Example:
```java
    private final Instant onceUponATime = Instant.now().minus(10, ChronoUnit.DAYS);
    private final Instant aDayLater = onceUponATime.plus(1, ChronoUnit.DAYS);
    private final Instant twoDaysLater = onceUponATime.plus(2, ChronoUnit.DAYS);

    private final User john = new User(1, "John", "Doe", "jd@example.com");
    private final Product coach = new Product(12, "Coach", 50);

    @Test
    public void shouldNotBePossibleToDeleteAUserAfterItBoughtSomething() throws Exception {
        final State state = replay(
                new UserCreated(john, onceUponATime),
                new ProductAdded(coach, onceUponATime),
                new Bought(john, coach, aDayLater),
                new UserDeleted(john, twoDaysLater));
        final EventSourceService<Integer, User> users = new EventSourceService<>(state.getUsers());

        assertEquals(Optional.of(john), users.get(john.getUserId()));
    }
```

##Stuff that could be better
Some points are already mentioned in the "Open questions / issues"-section 
of the README.md. Here are some additional points:

*