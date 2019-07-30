### Log into Redis Cli.

exec into Redis Container
```bash
docker exec -it <container_id> bash
# or with the vagrant development environment
docked shell redis
```

From the command prompt, enter the redis-cli
```bash
redis-cli
```

### Redis Commands
```bash
# Get all keys
keys *

# Get value of key
get <key>

# Set value of key
set <key> <new_value>
```

