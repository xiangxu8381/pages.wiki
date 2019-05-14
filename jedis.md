edis（Redis）的使用
作者：蔡永干 时间：2019-04-08

1.先注入封装好的redis工具类

@Autowired private RedisHelper redisHelper;

2.保存值

保存值有四种方式：opsForString opsForLong opsForInteger opsForObject； 从字面就能理解，如果保存的是String

redisHelper.opsForString().set(key, value, genkey);

key : 要保存的key

value ：具体的值

genkey ： 这个枚举里面的是 key的前缀和要保存的时长；例如

 public enum UserInfoKey implements ICacheKey {
    LOCK_USER_KEY_PREFIX("lock.user.", 10, TimeUnit.SECONDS),
    LOCK_INVOICE_KEY_PREFIX("lock.invoice.", 10, TimeUnit.SECONDS);
    private String key;
    private int timeout;
    private TimeUnit unit;
    UserInfoKey(String key, int timeout, TimeUnit unit) {
        this.key = key;
        this.timeout = timeout;
        this.unit = unit;
    }
    @Override
    public String getKey() {
        return SystemConstant.cachekey_prefix + SEPARATE + key + SEPARATE;
    }
    @Override
    public int getTimeout() {
        return timeout;
    }
    @Override
    public TimeUnit getUnit() {
        return unit;
    }
 }
如果里面是保存对象 例如 UserInfo

redisHelper.opsForObject().set(key, object, genkey);
例：
    redisHelper.opsForObject().set("userId", userInfo, UserInfoKey.User_Info);

redisHelper.opsForObject().get(key, genkey,
                    object.class);
例:
    redisHelper.opsForObject().get("userId", UserInfoKey.User_Info, UserInfo.class);
如果保存的是List

redisHelper.opsForObject().setHash(key, field, List<Object> list, genkey);
例：
    redisHelper.opsForObject().setHash("userList", "communityId", userInfoList, UserInfoKey.USER_LIST);

redisHelper.opsForObject().getHash(key, field, genkey,List.class, Object.class);
例：
    redisHelper.opsForObject().getHash("userList", "communityId", UserInfoKey.USER_LIST, List.class, UserInfo.class);
3.删除值

redisHelper.delHash(key, field, genKey);
redisHelper.del(key, genKey);