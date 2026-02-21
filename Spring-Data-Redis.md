# Persistence w/ Redis

### Using @Cacheable
```
@Cacheable(value = "users", key = "#userId")
public UserRedis getUser(String userId) {
     return userRepository.findById(userId).orElse(null);
}
```

### Using @CachePut
```
@CachePut(value="users")
public UserRedis getUser2(String userId) {
     return userRepository.findById(userId).orElse(null);
}
```
