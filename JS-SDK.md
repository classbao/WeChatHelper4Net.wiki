## 基于微信JS-SDK的使用助手模块
微信JS-SDK是微信公众平台 面向网页开发者提供的基于微信内的网页开发工具包。

通过使用微信JS-SDK，网页开发者可借助微信高效地使用拍照、选图、语音、位置等手机系统的能力，同时可以直接使用微信分享、扫一扫、卡券、支付等微信特有的能力，为微信用户提供更优质的网页体验。

> 我们这个模块主要实现以下功能：
> * 对原始的微信JS-SDK进一步封装和集成，目的是简单易用；
> * 根据当前网页URL统一全局调用和刷新JS SDK Config；
> * 提供更好的交互效果（例如文件上传、下载），封装常见的功能（例如微信分享等），完善接口响应时间处理；
> * 提供更好的用户自定义扩展。

### 使用准备：
请根据微信官方文档设置JSSDK使用步骤。主要是设置`JS接口安全域名`，页面引入`引入JS文件`。
注意，引入微信的JS文件最好放在页面Head标签（不建议放到页面底部）。例如：
```html
<!doctype html>
<html>
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width,initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, user-scalable=no" />
    <title>@ViewBag.Title-WeChatHelper4Net-classbao</title>

    <!--微信基础JS放在上面-->
    <script type="text/javascript" src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
    <!--我们封装的JS助手放在下面-->
    <script type="text/javascript" src="/Content/js/jweixinHelper.js"></script>

</head>
```


然后，调用JS-SDK之前还需要配置授权参数：例如：
```javascript
wx.config({
    debug: true, // 开启调试模式,调用的所有api的返回值会在客户端alert出来，若要查看传入的参数，可以在pc端打开，参数信息会通过log打出，仅在pc端时才会打印。
    appId: '', // 必填，公众号的唯一标识
    timestamp: , // 必填，生成签名的时间戳
    nonceStr: '', // 必填，生成签名的随机串
    signature: '',// 必填，签名
    jsApiList: [] // 必填，需要使用的JS接口列表
});
```
通过config接口注入权限验证配置，这部分我们在特意拎出一个模块来实现，请点击查看：[JS-SDK-Config](../wiki/JS-SDK-Config "JS-SDK配置信息")

### 使用实例
我们用MVC项目来详细说明，由于授权和配置信息是公用的，我们可以放在模板页里面。根据页面“分享页面/不允许分享页面”我们可以创建两个部分试图（即：分部视图、 PartialView）。分享页面的部分试图：`WeChatShare.cshtml`，不允许分享的部分试图`NotWeChatShare.cshtml`。然后每个页面根据允许分享或者不允许分享来引用不同的部分试图。

#### 1，不允许分享的
部分试图`NotWeChatShare.cshtml`代码如下：
```html
@model WeChatHelper4Net.Models.JSSDK.WeiXinShareData

@{
    //微信JS-SDK授权配置
    var jsConfig = SampleWebApp.Models.TokenOrTicket.GetJSConfig(Request.Url.AbsoluteUri);
}

<!--微信窗口设置开始-->
<script type="text/javascript" src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
<script type="text/javascript">
	wx.config({
		//debug: true, // 开启调试模式,调用的所有api的返回值会在客户端alert出来，若要查看传入的参数，可以在pc端打开，参数信息会通过log打出，仅在pc端时才会打印。
		appId: "@jsConfig.appId",
		timestamp: parseInt("@jsConfig.timestamp"),
		nonceStr: "@jsConfig.nonceStr",
		signature: "@jsConfig.signature",
		jsApiList: [
		  // 所有要调用的 API 都要加到这个列表中
            'onMenuShareTimeline',
            'onMenuShareAppMessage',
            //'onMenuShareQQ',
            //'onMenuShareWeibo',
            //'onMenuShareQZone',
            'startRecord',
            'stopRecord',
            'onVoiceRecordEnd',
            'playVoice',
            'pauseVoice',
            'stopVoice',
            'onVoicePlayEnd',
            'uploadVoice',
            'downloadVoice',
            'chooseImage',
            'previewImage',
            'uploadImage',
            'downloadImage',
            'translateVoice',
            'getNetworkType',
            'openLocation',
            'getLocation',
            'hideOptionMenu',
            'showOptionMenu',
            'hideMenuItems',
            'showMenuItems',
            'hideAllNonBaseMenuItem',
            'showAllNonBaseMenuItem',
            'closeWindow',
            'scanQRCode',
            'chooseWXPay',
            'openProductSpecificView',
            'addCard',
            'chooseCard',
            'openCard'
		]
	});
	//微信分享信息设置
    var shareData = null;

	//初始化选项
	$(document).ready(function () {

	});
</script>
<script type="text/javascript" src="@Url.Content("~/Content/js/jweixinHelper.js")"></script>
<!--微信窗口设置结束-->
```
在不允许分享的页面引用该部分试图：
```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>不允许微信分享的页面</title>

    @{ Html.RenderPartial("~/Views/Shared/NotWeChatShare.cshtml", new WeChatHelper4Net.Models.JSSDK.WeiXinShareData() { title = "标题", desc = "内容描述", link = Request.Url.AbsoluteUri, imgUrl = "分享图标" }); }

</head>
<body>
    <div> 
    </div>
</body>
</html>
```

#### 2，允许分享的
部分试图`WeChatShare.cshtml`代码如下：
```html
@model WeChatHelper4Net.Models.JSSDK.WeiXinShareData

@{
    //微信JS-SDK授权配置
    var jsConfig = SampleWebApp.Models.TokenOrTicket.GetJSConfig(Request.Url.AbsoluteUri);
 }

<!--微信窗口设置开始-->
<script type="text/javascript" src="http://res.wx.qq.com/open/js/jweixin-1.0.0.js"></script>
<script type="text/javascript">
	wx.config({
		//debug: true, // 开启调试模式,调用的所有api的返回值会在客户端alert出来，若要查看传入的参数，可以在pc端打开，参数信息会通过log打出，仅在pc端时才会打印。
		appId: "@jsConfig.appId",
		timestamp: parseInt("@jsConfig.timestamp"),
		nonceStr: "@jsConfig.nonceStr",
		signature: "@jsConfig.signature",
		jsApiList: [
		  // 所有要调用的 API 都要加到这个列表中
            'onMenuShareTimeline',
            'onMenuShareAppMessage',
            //'onMenuShareQQ',
            //'onMenuShareWeibo',
            //'onMenuShareQZone',
            'startRecord',
            'stopRecord',
            'onVoiceRecordEnd',
            'playVoice',
            'pauseVoice',
            'stopVoice',
            'onVoicePlayEnd',
            'uploadVoice',
            'downloadVoice',
            'chooseImage',
            'previewImage',
            'uploadImage',
            'downloadImage',
            'translateVoice',
            'getNetworkType',
            'openLocation',
            'getLocation',
            'hideOptionMenu',
            'showOptionMenu',
            'hideMenuItems',
            'showMenuItems',
            'hideAllNonBaseMenuItem',
            'showAllNonBaseMenuItem',
            'closeWindow',
            'scanQRCode',
            'chooseWXPay',
            'openProductSpecificView',
            'addCard',
            'chooseCard',
            'openCard'
		]
	});
	//微信分享信息设置
	var shareData = {
		title: "@(Model.title)", // 分享标题
		desc: "@(Model.desc)", // 分享描述
		link: "@Model.link".replace(/(&amp;)/ig, "&"), // 分享链接
		imgUrl: "@Model.imgUrl", // 分享图标
		type: "@Model.type", // 分享类型,music、video或link，不填默认为link
		dataUrl: "@Model.dataUrl", // 如果type是music或video，则要提供数据链接，默认为空
		trigger: function (res) {
			// 监听Menu中的按钮点击时触发的方法，该方法仅支持Menu中的相关接口。
			//alert("trigger \n\r" + JSON.stringify(res) + "\n\r" + res.errMsg);
		},
		success: function (res) {
			// 接口调用成功时执行的回调函数。
			//alert("success---" + JSON.stringify(res) + "\n\r" + res.errMsg);
		    if (JWeixinHelper.isShareSuccess(res).success) {

				//分享成功
				//$.messager.alert("分享成功。" + res.errMsg, "", null, 30000);
		        @*share("@Model.CurrentUser.OpenID", "@Model.metaid", "@((int)Model.metatype)", shareData.title, shareData.link);*@

		        //特殊对待
		    	if ("@Model.link.Contains("TeacherActivityResult2015")".toLowerCase() == "true") {
		    		$("#returnButton").text("已寄出，去首页");
		    	};

		    }
		},
		fail: function (res) {
			// 接口调用失败时执行的回调函数。
			//alert("fail---" + JSON.stringify(res) + "\n\r" + res.errMsg);
			//alert("分享失败！\n\r" + res.errMsg);
			$.messager.alert("分享失败！<br />" + res.errMsg, "", null, 0);
		},
		cancel: function (res) {
			// 用户点击取消时的回调函数，仅部分有用户取消操作的api才会用到。
			//alert("cancel---" + JSON.stringify(res) + "\n\r" + res.errMsg);
		},
		complete: function (res) {
			// 接口调用完成时执行的回调函数，无论成功或失败都会执行。
			//alert("complete---" + JSON.stringify(res) + "\n\r" + res.errMsg);
		},
	};

	//初始化选项
	$(document).ready(function () {

	});
</script>
<script type="text/javascript" src="@Url.Content("~/Content/js/jweixinHelper.js")"></script>
<!--微信窗口设置结束-->
<!--记录微信分享开始-->
<script type="text/javascript">
    function share(openid, metaid, metatype, title, shareUrl) {
		//alert("openid=" + openid + "，" + metaid + "，" + metatype + "，\n\rshareUrl=" + shareUrl);
		if (!!openid && !!metaid && !!metatype && !!shareUrl) {
			$.ajax({
				url: "@Url.Action("share", "Academic", new { })",
				type: "post",
				dataType: "json",
				timeout: 30000,
				data: {
				    openid: openid,
					metaid: metaid,
					metatype: metatype,
					title: encodeURIComponent(title),
					url: encodeURIComponent(shareUrl),
					time: new Date().getTime()
				},
				success: function (result, textStatus) {
					if (textStatus == "success" && !!result) {
						//alert("分享（转发）成功");
						if (result.errno == 0) {
							//$.messager.alert("分享（转发）成功<br />" + result.errmsg, "", null, 2000);
						}
						else {
							$.messager.alert("分享（转发）失败！<br />" + result.errmsg, "", null, 0);
						}
					}
					else {
						alert("分享（转发）失败！");
					}
				},
				error: function (XMLHttpRequest, textStatus, errorThrown) {
					//alert(XMLHttpRequest.status);
					//alert(XMLHttpRequest.readyState);
					//alert(textStatus);
					//alert('网络请求失败或超时请重新尝试');
				},
				complete: function (XMLHttpRequest, textStatus) {
					//alert('执行完成了');
				}
			});
		}
		else {
			//alert("分享（转发）方法参数错误！");
		}
	}
</script>
<!--记录微信分享结束-->
```
在允许分享的页面引用该部分试图：
```html
@{
    Layout = null;
}

<!DOCTYPE html>

<html>
<head>
    <meta name="viewport" content="width=device-width" />
    <title>允许微信分享的页面</title>
    
    @{ Html.RenderPartial("~/Views/Shared/WeChatShare.cshtml", new WeChatHelper4Net.Models.JSSDK.WeiXinShareData() { title = "标题", desc = "内容描述", link = Request.Url.AbsoluteUri, imgUrl = "分享图标" }); }

</head>
<body>
    <div> 
    </div>
</body>
</html>
```

### 其他JS-SDK接口
当您引用以上部分试图之后，就是已经跟微信建立了网页js接口授权，可以继续调用其他接口了。我们在jweixinHelper.js中封装了`JWeixinHelper`库和其他必要的变量或对象，您可以直接使用。当然你也可以继续使用微信基础对象`wx`。

### 注意：
部分试图（允许分享/不允许分享的部分试图）里面顶部都有加入了
```C#
@model WeChatHelper4Net.Models.JSSDK.WeiXinShareData
```
这里只写了最基础的分享模型，实际项目中往往需要传入其他自定义参数或分享后ajax操作分享人ID等场景。您可以新创建一个类（继承WeChatHelper4Net.Models.JSSDK.WeiXinShareData）或者使用泛型来扩展自定义参数类型。
示例：
```C#
/// <summary>
/// 自定义的微信分享参数模型
/// </summary>
/// <typeparam name="T"></typeparam>
public class CustomWeChatShareData<T> where T : class
{
    /// <summary>
    /// 微信分享类容
    /// </summary>
    public WeChatHelper4Net.Models.JSSDK.WeiXinShareData ShareData { get; set; }

    /// <summary>
    /// 提供分享的站内用户信息
    /// </summary>
    public T CurrentUser { get; set; }
    /// <summary>
    /// 转发分享站内媒体ID
    /// </summary>
    public string metaid { get; set; }
    /// <summary>
    /// 转发分享站内媒体类型
    /// </summary>
    public int metatype { get; set; }

    public CustomWeChatShareData(T currentUser, string metaid, int metatype, string url, string title, string desc, string link = "", string imgUrl = "", string type = "", string dataUrl = "")
    {
        this.CurrentUser = currentUser;
        this.metaid = metaid;
        this.metatype = metatype;
        ShareData = new WeChatHelper4Net.Models.JSSDK.WeiXinShareData()
        {
            title = title,
            desc = desc,
            link = !string.IsNullOrWhiteSpace(link) ? link : url,
            imgUrl = imgUrl,
            type = type,
            dataUrl = dataUrl
        };
        ShareData.link = HttpUtility.UrlPathEncode(this.ShareData.link);
    }
}
```
于是，部分试图（允许分享/不允许分享的部分试图）里面顶部就变成了
```C#
@model SampleWebApp.Models.CustomWeChatShareData<MyWeb.Models.AccessAccount>
```

就这样了，赶快去试试吧。

### 相关文档：
> [访问令牌AccessToken](../wiki/AccessToken) <br>
> [JS-SDK-Config](../wiki/JS-SDK-Config "JS-SDK配置信息") <br>