## Brew
```
brew install mysql
brew install mysqlclient
```

## Docker 
### Start Redis
```bash
docker run -d --name redis-server -p 6379:6379 redis
```
### Start Localstack
```
docker run -d -p 4566:4566 -p 4571:4571 localstack/localstack
```
