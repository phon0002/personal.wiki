## Mongo Repository
```Java
public interface UserMongoRepository extends MongoRepository<UserMongo, String> {
    UserMongo findByUsername(String username);
}
```

### Full Mapping Document
```Java
@Document(collection = "users")
public class UserMongo {
    @Id
    private Long id;
    private String username;
    private String email;
    private UserDetailMongo detail;
}
```

### Partial Mapping
```Java
@Document(collection = "users-partial")
@Data
public class UserPartialMongo {
    @Id
    private Long id;
    private String username;
    private String email;

    @DBRef
    @JsonInclude(JsonInclude.Include.NON_NULL)
    private UserPartialDetailMongo detail;
}
```


## Helpful Links
https://spring.io/guides/gs/accessing-data-mongodb