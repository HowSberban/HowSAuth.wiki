# 开发者 API

给其它插件的接口。普通服主不需要看这一页。

## 引入

插件提供 `HSAuthApi` 单例和 5 个事件。你的插件需要把 HowSAuth 声明为依赖（`depend` 或 `softdepend`）。

```java
HSAuthApi api = HSAuthApi.getInstance();
if (api == null) {
    // HowSAuth 没有加载
    return;
}
```

`getInstance()` 在插件没加载时返回 `null`，每次用之前都要判空，不要缓存到字段里长期使用。

## 查询状态

```java
boolean loggedIn = api.isAuthenticated(player);
boolean loggedInById = api.isAuthenticated(uuid);
boolean registered = api.isRegistered(uuid);
boolean premium = api.isPremium(uuid);
```

| 方法 | 说明 |
| --- | --- |
| `isAuthenticated(Player)` / `isAuthenticated(UUID)` | 是否已完成登录 |
| `isRegistered(UUID)` / `isRegistered(Player)` | 是否有账号 |
| `isPremium(UUID)` | 是否登记为正版账号 |

注意 `isAuthenticated` 和 `isRegistered` 是两件事：注册过的玩家进服后仍然是未登录状态，直到他完成登录。

## 账号操作

```java
boolean ok = api.forceLogin(player);
boolean ok = api.forceLogout(uuid);
boolean ok = api.forceRegister(player, "password");
boolean ok = api.forceRegister(uuid, "password");
boolean ok = api.unregister(uuid);
```

| 方法 | 说明 | 线程要求 |
| --- | --- | --- |
| `forceLogin(Player)` | 跳过验证直接登录，会触发登录事件。玩家离线或已登录返回 false | 主线程 |
| `forceLogout(UUID)` | 让玩家回到未登录状态。未登录返回 false | 主线程 |
| `forceRegister(Player, String)` | 建号并自动登录。已有账号或同名账号存在返回 false | **必须异步** |
| `forceRegister(UUID, String)` | 给离线玩家建号，不自动登录 | **必须异步** |
| `unregister(UUID)` | 删除账号 | 主线程 |

`forceRegister(UUID, ...)` 需要从 UUID 反推玩家名，如果这个 UUID 从来没有进过服务器，名字可能是 `null`，建号会失败。用带 `Player` 参数的重载可以避免这个问题。

## 读写密码

```java
boolean correct = api.checkPassword(uuid, "password");
boolean ok = api.changePassword(uuid, "newpassword");
```

**这两个方法必须在异步线程调用。** bcrypt 校验一次会阻塞几百毫秒，在主线程或区域线程上调用会直接卡服。

在 Paper 的异步调度器里这样写：

```java
Bukkit.getAsyncScheduler().runNow(plugin, task -> {
    boolean correct = api.checkPassword(uuid, password);
    // 回到玩家所在线程再操作玩家
});
```

## 读取玩家信息

```java
Location last = api.getLastLocation(uuid);   // 可能为 null
String ip = api.getLastIp(uuid);             // 可能为 null
long time = api.getLastLoginTime(uuid);      // epoch 秒，0 表示从未登录或已失效
Set<UUID> all = api.getRegisteredUuids();    // 不可变副本
```

`getLastLoginTime` 返回 0 有两种情况：从来没登录过，或者登录状态已经被清掉（比如改过密码）。

`getRegisteredUuids()` 返回的是副本，随便遍历，不会影响插件内部数据。

## 事件

5 个事件，都在 `org.howsauth.plugin.api.event` 包下。

| 事件 | 触发时机 | 可空字段 |
| --- | --- | --- |
| `HSAuthLoginEvent` | 密码登录、会话免密、正版免密、强制登录成功后 | 无，`getPlayer()` 非空 |
| `HSAuthLoginFailEvent` | 登录失败 | `getPlayer()` 可能为 null |
| `HSAuthLogoutEvent` | `/logout` 或强制登出后 | 离线时 `getPlayer()` 为 null |
| `HSAuthRegisterEvent` | 注册或强制注册成功后 | 强制注册离线玩家时 `getPlayer()` 为 null |
| `HSAuthUnregisterEvent` | 注销成功后 | 离线时 `getPlayer()` 为 null |

`HSAuthLoginFailEvent` 有一个 `Reason` 枚举，目前只有 `WRONG_PASSWORD`。

可空字段都要判空。比如 `HSAuthLoginFailEvent.getPlayer()` 在登录窗口的配置阶段失败时返回 `null`，因为那时玩家还没进世界。

监听示例：

```java
@EventHandler
public void onLogin(HSAuthLoginEvent event) {
    Player player = event.getPlayer();
    // ...
}
```

事件由插件统一分发。管理命令在异步线程执行时，插件会自动切到全局区域线程再触发事件，你的监听器不会在错误的线程上被调用。

## PlaceholderAPI

装了 PlaceholderAPI 后可以使用这些变量：

| 变量 | 返回值 |
| --- | --- |
| `%hsauth_is_logged_in%` | `yes` / `no` |
| `%hsauth_is_registered%` | `yes` / `no` |
| `%hsauth_has_account%` | `yes` / `no` |

玩家为 `null` 时返回空字符串。不认识的变量返回 `null`，交给 PlaceholderAPI 处理。

## 限流

所有会改状态的方法都带限流：每个玩家每秒最多 10 次调用。超过的调用直接返回 `false`，不会抛异常。

只读查询（`isAuthenticated`、`isRegistered`、`isPremium`、`getLastLocation` 等）不受限流影响。

## 版本号

```java
String version = api.getPluginVersion();
```

返回当前插件版本，可以用来做兼容判断。