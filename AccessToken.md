## 全局访问令牌
access_token是公众号的全局唯一接口调用凭据，公众号调用各接口时都需使用access_token。开发者需要进行妥善保存。access_token的存储至少要保留512个字符空间。access_token的有效期目前为2个小时，需定时刷新，重复获取将导致上次获取的access_token失效。

> 我们这个模块主要实现以下功能：
> * 统一全局调用和刷新access_token，避免覆盖冲突；
> * 自动过期验证，如果过期将自动走刷新流程，保证平滑过渡；
> * 提供统一的客户端存储方式，在委托中您可以自定义存储方式和存储源；
> * 通过委托提供更好的用户自定义扩展。

### 使用实例
假设在您的项目里新建类`TokenOrTicket.cs`，并且添加引用：
```c#
using WeChatHelper4Net;
using WeChatHelper4Net.Models;
```
于是您就可以使用到`WeChatHelper4Net.AccessToken`，以下均用简写`AccessToken`标识。AccessToken中提供4个公开访问的方法或委托。下面代码展示使用方法：
```C#
/// <summary>
/// 用户自定义获取AccessToken
/// </summary>
/// <returns></returns>
public static AccessTokenCacheModel GetAccessToken()
{
    AccessToken.GetAccessTokenFromStorage get = delegate (DateTime Now, string AppId)
    {
        //根据AppId从自定义存储库(接入者的DB、Cache、仓储源)获取AccessToken
        /*
            * return GetAccessTokenByCache(AppId);
            * return GetAccessTokenByRedis(AppId);
            * return GetAccessTokenByMemcache(AppId);
            * return GetAccessTokenByMongodb(AppId);
            * return GetAccessTokenByDB(AppId);
            * ……
            */

        return null;
    };
    AccessToken.UpdateAccessTokenToStorage update = delegate (DateTime now, AccessTokenCacheModel Token)
    {
        //根据Token.appid将AccessToken插入或更新到自定义存储库(接入者的DB、Cache、仓储源)
        /*
            * return UpdateAccessTokenToCache(Token.appid, Token);
            * return UpdateAccessTokenToRedis(Token.appid, Token);
            * return UpdateAccessTokenToMemcache(Token.appid, Token);
            * return UpdateAccessTokenToMongodb(Token.appid, Token);
            * return UpdateAccessTokenToDB(Token.appid, Token);
            * ……
            */

        return true;
    };


    string appId = ConfigurationManager.AppSettings["WeChatAppId"].ToString(); //AppId为空时默认取配置文件appSettings节点key=WeChatAppId
    string appSecret = ConfigurationManager.AppSettings["WeChatAppSecret"].ToString(); //AppSecret为空时默认取配置文件appSettings节点key=WeChatAppSecret

    var token = AccessToken.GetAccessToken(DateTime.Now, appId, appSecret, get, update);
    if(null != token)
    {
        return token;
    }
    else
    {
        return default(AccessTokenCacheModel);
    }

}
```

然后，您就可以在项目其它任何需要用到access_token的地方调用这个方法。例如：
```C#
string access_token = Models.TokenOrTicket.GetAccessToken().access_token;
//或者直接在调用接口的地方使用
Menu.CreateMenu(button, Models.TokenOrTicket.GetAccessToken().access_token)
```

### 注意：
在使用以上代码之前，您还要在配置文件中设置必要的appSettings：
```xml
<add key="WeChatAppId" value="您的AppId值"/>
<add key="WeChatAppSecret" value="您的AppSecret值"/>
```

### 其他：
> 1，还提供了`AccessToken.CheckAccessToken`方法用于公共的AccessToken过期验证，由于我们在模块内部已经集成了该验证，所以不需要您再次调用该方法进行重复验证；<br>
> 2，委托中从用户自定义获取和自定义存储设置是非必需的，建议您按以上代码完善自己的代码。如果您不想写也没关系，我们在模块里已经集成了应用程序级缓存`HttpRuntime.Cache`。

就这样了，赶快去试试吧。