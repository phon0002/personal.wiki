# Building Basic REST API

## Rest API
### RestController
```
@RestController
@RequestMapping("/users")
public class UserRedisController
```

### Get Mapping
```
@GetMapping("/{userId}")
public UserRedis getUser(@PathVariable String userId) {
     return userService.getUser(userId);
}
```

### Post Mapping
```
@PostMapping
public void saveUser(@RequestBody UserRedis user) {
     userService.saveUser(user);
}
```

### Put Mapping
```
@PutMapping("/{userId}")
public void updateUser(@PathVariable String userId, @RequestBody UserRedis updatedUser) {
      // Logic to update the user
}
```
### Delete Mapping
```
@DeleteMapping("/{userId}")
public void deleteUser(@PathVariable String userId) {
   // Logic to delete the user
}
```
## Advanced REST API
### API w/ Path Variable
```
@DeleteMapping("/{userId}")
public void deleteUser(@PathVariable String userId) {
   // Logic to delete the user
}
```

### API w/ Request Body
```
@PutMapping("/{userId}")
public void updateUser(@PathVariable String userId, @RequestBody UserRedis updatedUser) {
      // Logic to update the user
}
```
