## 通过config接口注入权限验证配置
所有需要使用JS-SDK的页面必须先注入配置信息，否则将无法调用（同一个url仅需调用一次，对于变化url的SPA的web app可在每次url变化时进行调用）

> 我们这个模块主要实现以下功能：
> * 统一全局调用和刷新JS SDK Config；
> * 主需要一个参数（当前URL）即可根据授权算法获取配置信息；

### 使用实例
假设在您的项目里新建类`TokenOrTicket.cs`，并且添加引用：
```c#
using WeChatHelper4Net;
using WeChatHelper4Net.Models;
```
于是您就可以使用到`WeChatHelper4Net.JSSDK`，以下均用简写`JSSDK`标识。JSSDK中提供4个公开访问的方法或委托。下面代码展示使用方法：
```C#
/// <summary>
/// 用户自定义获取JSApiTicket
/// </summary>
/// <returns></returns>
private static JSApiTicketCacheModel GetJSApiTicket()
{
    JSSDK.GetJSApiTicketFromStorage get = delegate (DateTime Now, string AppId)
    {
        //根据AppId从自定义存储库(接入者的DB、Cache、仓储源)获取JSApiTicket
        /*
            * return GetJSApiTicketByCache(AppId);
            * return GetJSApiTicketByRedis(AppId);
            * return GetJSApiTicketByMemcache(AppId);
            * return GetJSApiTicketByMongodb(AppId);
            * return GetJSApiTicketByDB(AppId);
            * ……
            */

        return null;
    };
    JSSDK.UpdateJSApiTicketToStorage update = delegate (DateTime now, JSApiTicketCacheModel Ticket)
    {
        //根据Ticket.appid将JSApiTicket插入或更新到自定义存储库(接入者的DB、Cache、仓储源)
        /*
            * return UpdateJSApiTicketToCache(Ticket.appid, Ticket);
            * return UpdateJSApiTicketToRedis(Ticket.appid, Ticket);
            * return UpdateJSApiTicketToMemcache(Ticket.appid, Ticket);
            * return UpdateJSApiTicketToMongodb(Ticket.appid, Ticket);
            * return UpdateJSApiTicketToDB(Ticket.appid, Ticket);
            * ……
            */

        return true;
    };


    string appId = ConfigurationManager.AppSettings["WeChatAppId"].ToString(); //AppId为空时默认取配置文件appSettings节点key=WeChatAppId
    string access_token = TokenOrTicket.GetAccessToken().access_token;

    var ticket = JSSDK.GetJSApiTicket(DateTime.Now, appId, access_token, get, update);
    if(null != ticket)
    {
        return ticket;
    }
    else
    {
        return default(JSApiTicketCacheModel);
    }

}

/// <summary>
/// 获取JS-SDK配置信息
/// </summary>
/// <param name="url">url（当前网页的URL，不包含#及其后面部分，要用Request.Url.AbsoluteUri，否则会存在编码问题）</param>
/// <returns></returns>
public static WeChatHelper4Net.Models.JSSDK.JSSDKConfig GetJSConfig(string url)
{
    string appId = ConfigurationManager.AppSettings["WeChatAppId"].ToString(); //AppId为空时默认取配置文件appSettings节点key=WeChatAppId

    string jsapi_ticket = Models.TokenOrTicket.GetJSApiTicket().ticket;
    var JsConfig = JSSDK.GetConfig(appId, jsapi_ticket, url);
    return JsConfig;
}
```

然后，您就可以在页面调用JS-SDK的授权配置信息的时候用到它。例如：
```C#
var jsConfig = Models.TokenOrTicket.GetJSConfig(Request.Url.AbsoluteUri);
/*
    jsConfig.appId
    jsConfig.timestamp
    jsConfig.nonceStr
    jsConfig.signature
*/

// 或者调用AJAX返回json
JsonHelper.Serialize(Models.TokenOrTicket.GetJSConfig(Request.Url.AbsoluteUri))
```

### 注意：
在使用以上代码之前，您还要在配置文件中设置必要的appSettings：
```xml
<add key="WeChatAppId" value="您的AppId值"/>
<add key="WeChatAppSecret" value="您的AppSecret值"/>
```

### 其他：
> 1，还提供了`JSSDK.CheckTicket`方法用于公共的Ticket过期验证，由于我们在模块内部已经集成了该验证，所以不需要您再次调用该方法进行重复验证；<br>
> 2，委托中从用户自定义获取和自定义存储设置是非必需的，建议您按以上代码完善自己的代码。如果您不想写也没关系，我们在模块里已经集成了应用程序级缓存`HttpRuntime.Cache`。

就这样了，赶快去试试吧。

### 相关文档：
> [授权票据AccessToken](https://github.com/classbao/WeChatHelper4Net/wiki/AccessToken) <br>
> [JS-SDK](https://github.com/classbao/WeChatHelper4Net/wiki/JS-SDK) <br>