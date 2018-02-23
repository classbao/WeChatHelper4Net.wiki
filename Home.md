# 开始接入

欢迎使用本开源库。如果您是第一次使用，请按照以下步骤接入：

1，您在微信平台申请并且审核通过后，会拿到AppID，AppSecret。然后就可以在微信平台填写服务器配置（填写您的Web站点用来接收微信消息的URL，和您自定义的Token）。请确保您的URL外网可访问，并且符合微信的接入URL规范。

2，验证URL有效性，即验证消息的确来自微信服务器。开发者提交信息后，微信服务器将发送GET请求到填写的服务器地址URL上，GET请求携带4个参数`signature`，`timestamp`，`nonce`，`echostr`。 具体过程如下：

_在样例项目SampleWebApp（MVC）里面的 Controllers/WeChatController.cs 下面的Token需要和微信公众平台后台设置的Token同步，如果经常更换建议写入Web.config等配置文件（实际使用过程中两列建议使用数字+英文大小写改写Token，Token一旦被破解，微信请求将很容易被伪造！）：_

```C#
/// <summary>
/// 自定义Token
/// </summary>
private readonly string Token = "Token123ByClassbao"; // ConfigurationManager.AppSettings["WeChatToken"];
```

下面这个Action（Get）用于接收并返回微信后台Url的验证结果，无需改动。地址如：http://domain/Weixin 或 http://domain/Weixin/Index

```C#
/// <summary>
/// 微信后台验证地址（使用Get），微信后台的“接口配置信息”的Url填写如：http://weixin.classbao.com/WeChat
/// </summary>
/// <returns></returns>
[HttpGet]
public ActionResult Index()
{
    LogHelper.Save(nameof(Index) + "> 当前AbsoluteUri=" + Request.Url.AbsoluteUri + "，ContentEncoding=" + Request.ContentEncoding.ToString() + "，ContentType=" + Request.ContentType + "，RequestType=" + Request.RequestType + "，HttpMethod=" + Request.HttpMethod + "，UserHostAddress=" + Request.UserHostAddress + "，UserHostName=" + Request.UserHostName, nameof(WeChatController), LogType.Common, LogTime.day);
    var signature = Request["signature"];
    var timestamp = Request["timestamp"];
    var nonce = Request["nonce"];
    var echostr = Request["echostr"];

    var result = ValidationToken.Validation(signature, timestamp, nonce, echostr, Token);
    if(!string.IsNullOrWhiteSpace(result))
    {
        return Content(result);
    }
    else
    {
        return Content("如果你在浏览器中看到这句话，说明此地址可以被作为微信公众账号后台的Url，请注意保持Token一致。");
    }
}
```

以上2步帮您实现与微信平台的对接，马上去试试吧。

# 功能模块文档目录
> [访问令牌AccessToken](https://github.com/classbao/WeChatHelper4Net/wiki/AccessToken) <br>
> [自定义菜单](https://github.com/classbao/WeChatHelper4Net/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E8%8F%9C%E5%8D%95) <br>
> [JS-SDK](https://github.com/classbao/WeChatHelper4Net/wiki/JS-SDK) <br>

