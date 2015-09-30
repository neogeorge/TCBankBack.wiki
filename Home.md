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



GirdView呈現的表頭，我想要調整有多個表頭
 
要在RowCreated事件中進行
 
01
protected void GridView1_RowCreated(object sender, GridViewRowEventArgs e)
02
    {
03
        if (e.Row.RowType == DataControlRowType.Header)
04
        {
05
            //將原有的表頭移除
06
            TableCellCollection oldCell = e.Row.Cells;
07
            oldCell.Clear();
08
 
09
            #region 第一列
10
            //多重表頭的第一列
11
            GridViewRow gvRow = new GridViewRow(0, 0, DataControlRowType.Header, DataControlRowState.Insert);
12
             
13
            //第一欄
14
            TableCell tc = new TableCell();
15
            tc.Text = "大大大標題";
16
            tc.BackColor = System.Drawing.Color.AliceBlue; //背景色彩
17
            tc.HorizontalAlign = HorizontalAlign.Center;
18
            tc.VerticalAlign = VerticalAlign.Middle;
19
            tc.Width = 160;
20
            tc.RowSpan = 1; //所跨的row數
21
            tc.ColumnSpan = 2; //所跨的column數
22
            gvRow.Cells.Add(tc); //新增
23
 
24
            //第二欄
25
            tc = new TableCell();
26
            tc.Text = "貨物資料";
27
            tc.BackColor = System.Drawing.Color.AliceBlue;
28
            tc.Width = 160;
29
            tc.RowSpan = 2;
30
            tc.ColumnSpan = 2;
31
            tc.HorizontalAlign = HorizontalAlign.Center;
32
            gvRow.Cells.Add(tc);
33
 
34
            //新增至GridView
35
            GridView1.Controls[0].Controls.Add(gvRow);
36
             
37
            #endregion
38
 
39
            #region 第二列
40
 
41
            //多重表頭的第二列
42
            gvRow = new GridViewRow(0, 0, DataControlRowType.Header, DataControlRowState.Insert);
43
 
44
            tc = new TableCell();
45
            tc.HorizontalAlign = HorizontalAlign.Center;
46
            tc.Text = "編號";
47
            tc.Width = 80;
48
            tc.BackColor = System.Drawing.Color.FromName("red");
49
            gvRow.Cells.Add(tc);
50
 
51
            tc = new TableCell();
52
            tc.HorizontalAlign = HorizontalAlign.Center;
53
            tc.Text = "客戶";
54
            tc.Width = 80;
55
            tc.BackColor = System.Drawing.Color.BlueViolet;
56
            gvRow.Cells.Add(tc);
57
 
58
            GridView1.Controls[0].Controls.Add(gvRow);
59
             
60
            #endregion
61
        }
62
    }
 



System.Drawing.Image imgFile = 
System.Drawing.Image.FromStream(fupDeviceImage.PostedFile.InputStream);
  if (imgFile.PhysicalDimension.Width > 500 || imgFile.PhysicalDimension.Height > 500)
  {
      cvDeviceImage.IsValid = false;
      fupDeviceImage.Focus();
      return;
  }


<img src="pic_small.jpg" onclick="view('pic_big.jpg')" />

<script type="text/javascript">
   function view(imgsrc) {
      viewwin = window.open(imgsrc,'viewwin', 'width=600,height=300'); 
   }
</script>


(1).
select *
from openquery(ORACLERPT211,'SELECT * FROM UDF_TASK_LINKAGE_DETAILS WHERE cod_task = ''CIM09'' order by ctr_order_no')

(2). 
select  *
from openquery(ORACLERPT211,'select * from udf_cust_log_details  where flg_mnt_status = ''A''
  and cod_cust_id=1125734')

Gateway :
GetUDFInfo
ModifyUDFInfo

Web CoreHelper:
GetUDFTaskLinkageDetails = (1) //依UDF TaskCod所有相關欄位
GetUDFInfo = (2) //依UDF TaskCode&客戶編號取得 此客戶在UDF TaskCode已存在的欄位資料值



https://tw.answers.yahoo.com/question/index?qid=20100520000016KK05591

https://tw.answers.yahoo.com/question/index?qid=20110520000015KK00850

https://tw.answers.yahoo.com/question/index?qid=20110309000010KK20550

http://www.baike.com/wiki/%E3%80%8A%E7%9B%B2%E4%BA%BA%E5%BF%AB%E9%80%9F%E6%9F%A5%E6%9B%B0%E6%B3%95%E7%A7%98%E5%86%B3%E3%80%8B

http://www.jiancool.com/article/64922216741/




<form name="AppropriateForm" id="AppropriateForm" action="http://www.tcbank.com.tw/tw/Loan/Appropriate" method="post" target="_blank">
        <input name="LoanPurposeId" id="LoanPurposeId" type="hidden" value="30d05243-b8d3-4c6f-bfa9-ecf22cc68ff4" />
    </form>


<script type="text/javascript">
        //適合我的貸款查詢
        function DoAppropriateLoanQuery(loanPurposeId) {
            $("#LoanPurposeId").val(loanPurposeId);
            $("#AppropriateForm").submit();
        }
    </script>

http://blog.miniasp.com/post/2007/11/12/Using-C-calculate-Chinese-Lunar-Calendar.aspx
http://www.codeproject.com/Articles/2927/Creating-a-Watermarked-Photograph-with-GDI-for-NET
http://www.httputility.net/xsd-to-csharp-vb-class.aspx

.tiff圖片上傳格式問題解決方法
http://www.soaspx.com/dotnet/asp.net/tech/tech_20100904_5557.html