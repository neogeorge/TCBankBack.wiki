//加到類的定義部分
　　private static string[] cstr={"零","壹","貳","?","肆", "伍", "陸","柒","捌","玖"};
　　private static string[] wstr={"","","拾","佰","仟","萬","拾","佰","仟","億","拾","佰","仟"};
　　//數字必須在12位整數以內的字符串
　　//調用方式如：Label1.Text=ConvertInt("數字字符串");
　　public string ConvertInt(string str)
　　 {
　　 int len=str.Length;
　　 int i;
　　 string tmpstr,rstr;
　　 rstr="";
　　 for(i=1;i<=len;i++)
　　 {
　　 tmpstr=str.Substring(len-i,1);
　　 rstr=string.Concat(cstr[Int32.Parse(tmpstr)]+wstr[i],rstr);
　　 }
　　 rstr=rstr.Replace("拾零","拾");
　　 rstr=rstr.Replace("零拾","零");
　　 rstr=rstr.Replace("零佰","零");
　　 rstr=rstr.Replace("零仟","零");
　　 rstr=rstr.Replace("零萬","萬");
　　 for(i=1;i<=6;i++)
　　 rstr=rstr.Replace("零零","零");
　　 rstr=rstr.Replace("零萬","零");
　　 rstr=rstr.Replace("零億","億");
　　 rstr=rstr.Replace("零零","零"); 
　　 rstr+="圓整"; 
　　 return rstr;
　　 }




http://stackoverflow.com/questions/1134885/how-do-i-detect-via-javascript-in-safari-mobile-if-my-iphone-application-is-in
http://stackoverflow.com/questions/13044805/how-to-check-if-an-app-is-installed-from-a-web-page-on-an-iphone
http://stackoverflow.com/questions/11773958/open-android-application-from-a-web-page
http://android.stackexchange.com/questions/22189/link-to-app-will-not-open-in-google-play
http://tc.wangchao.net.cn/it/detail_77420.html
http://ithelp.ithome.com.tw/question/10095184
http://www.blueshop.com.tw/board/FUM20041006161839LRJ/BRD20130717152030T3F.html
http://sdlong.logdown.com/posts/176617
https://developer.appcelerator.com/question/149190/using-iframe-to-display-local-html-files-without-going-full-screen-via-webview-on-android



<html>
<head runat="server">
</head>
<body>
<a href="maps://" onclick="clickHandler()">Open an installed app</a>
<br/><br/>
<a href="xmapsx://" onclick="clickHandler()">App not installed</a>
<br/>

<script>

    var hideShowCount = 0;
    window.addEventListener("pagehide", function () {
        hideShowCount++;
        showEventTime('pagehide');
    });

    window.addEventListener("pageshow", function () {
        hideShowCount++;
        showEventTime('pageshow');
    });

    function clickHandler() {
        var hideShowCountAtClick = hideShowCount;
        showEventTime('click');
        setTimeout(function () {
            showEventTime('timeout function ' + (hideShowCount - hideShowCountAtClick) + ' hide/show events');
            if (hideShowCount == hideShowCountAtClick) {
                // app is not installed, go to App Store
                window.location = 'http://itunes.apple.com/app';
            }
        }, 1000);
    }

    function currentTime() {
        return Date.now() / 1000;
    }

    function showEventTime(event) {
        var time = currentTime();
        document.body.appendChild(document.createElement('br'));
        document.body.appendChild(document.createTextNode(time + ' ' + event));
    }
</script>
</body>
</html>



[ASP.NET] 判斷使用者是電腦還是手機瀏覽本網頁
http://www.dotblogs.com.tw/joysdw12/archive/2012/06/25/73029.aspx


網站手機連結
http://developer.android.com/distribute/tools/promote/linking.html

/// <summary> 
/// 根据 Agent 判?是否是智能手机 
/// </summary> 
/// <returns></returns> 
public static bool CheckAgent() 
{ 
bool flag = false; 
string agent = HttpContext.Current.Request.UserAgent; 
string[] keywords = { "Android", "iPhone", "iPod", "iPad", "Windows Phone", "MQQBrowser" }; 
//排除Window 桌面系? 和 苹果桌面系? 
if (!agent.Contains("Windows NT") && !agent.Contains("Macintosh")) 
{ 
foreach (string item in keywords) 
{ 
if (agent.Contains(item)) 
{ 
flag = true; 
break; 
} 
} 
} 
return flag; 
} 



下面搜集的一些Agent，話說找到這麼多的智能設備，好不容易啊：
Mozilla/5.0 (iPod; U; CPU iPhone OS 4_3_2 like Mac OS X; zh-cn) AppleWebKit/533.17.9 (KHTML, like Gecko) Version/5.0.2 Mobile/8H7 Safari/6533.18.5
Mozilla/5.0 (iPhone; U; CPU iPhone OS 4_3_2 like Mac OS X; zh-cn) AppleWebKit/533.17.9 (KHTML, like Gecko) Version/5.0.2 Mobile/8H7 Safari/6533.18.5
MQQBrowser/25 (Linux; U; 2.3.3; zh-cn; HTC Desire S Build/GRI40;480*800)
Mozilla/5.0 (Linux; U; Android 2.3.3; zh-cn; HTC_DesireS_S510e Build/GRI40) AppleWebKit/533.1 (KHTML, like Gecko) Version/4.0 Mobile Safari/533.1
Mozilla/5.0 (SymbianOS/9.3; U; Series60/3.2 NokiaE75-1 /110.48.125 Profile/MIDP-2.1 Configuration/CLDC-1.1 ) AppleWebKit/413 (KHTML, like Gecko) Safari/413
Mozilla/5.0 (iPad; U; CPU OS 4_3_3 like Mac OS X; zh-cn) AppleWebKit/533.17.9 (KHTML, like Gecko) Mobile/8J2
Mozilla/5.0 (Windows NT 5.2) AppleWebKit/534.30 (KHTML, like Gecko) Chrome/12.0.742.122 Safari/534.30
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_2) AppleWebKit/535.1 (KHTML, like Gecko) Chrome/14.0.835.202 Safari/535.1
Mozilla/5.0 (Macintosh; Intel Mac OS X 10_7_2) AppleWebKit/534.51.22 (KHTML, like Gecko) Version/5.1.1 Safari/534.51.22
Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A5313e Safari/7534.48.3
Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A5313e Safari/7534.48.3
Mozilla/5.0 (iPhone; CPU iPhone OS 5_0 like Mac OS X) AppleWebKit/534.46 (KHTML, like Gecko) Version/5.1 Mobile/9A5313e Safari/7534.48.3
Mozilla/5.0 (Windows NT 6.1) AppleWebKit/535.1 (KHTML, like Gecko) Chrome/14.0.835.202 Safari/535.1