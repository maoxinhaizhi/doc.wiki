App API


序号	日期	版本号	修订说明	修订人
1	2017-06-26	1.0	新建	

测试环境
domain：51kjdata.com:18080

说明：
1)	sign参数生成方法
第一步，设所有发送或者接收到的数据为集合M，将集合M内非空参数值的参数按照参数名ASCII码从小到大排序（字典序），使用URL键值对的格式（即key1=value1&key2=value2…）拼接成字符串stringA。 
特别注意以下重要规则： 
1.	◆ 参数名ASCII码从小到大排序（字典序）； 
2.	◆ 如果参数的值为空不参与签名； 
3.	◆ 参数名区分大小写； 
第二步，在stringA最后拼接上key得到stringSignTemp字符串，并对stringSignTemp进行MD5运算，再将得到的字符串所有字符转换为大写，得到sign值signValue。
举例： 
假设传送的参数如下： 
appid： wxd930ea5d5a258f4f 
mch_id： 10000100 
device_info： 1000 
body： test 
nonce_str： ibuaiVcKdpRxkhJA 
第一步：对参数按照key=value的格式，并按照参数名ASCII字典序排序如下： 
stringA="appid=wxd930ea5d5a258f4f&body=test&device_info=1000&mch_id=10000100&nonce_str=ibuaiVcKdpRxkhJA"; 
第二步：拼接API密钥： 
stringSignTemp=stringA+"&key=192006250b4c09247ec02edce69f6a2d" //注：key为平台提供的密钥key 
sign=MD5(stringSignTemp).toUpperCase()="9A0A8659F005D6984697E2CA0A9CF3B7" //注：MD5签名方式

1.	登陆接口
请求参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
请求地址：https://domain/app/login/login
基本参数
账号	account	是		phone或email或者login_name
密码	password	是	varchar(16)	字母（大小写），数字
来源ID	appId	是	varchar(16)	系统分配
签名	sign	是	varchar	签名
随机字符串	nonceStr	是	varchar(32)	32位随机字符串
发起时间	timestamp	是	Long	自1970年1月1日 0点0分0秒以来的秒数

返回参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
基本参数
是否成功	success	是	1	1成功，0失败
状态码	errorCode	是	4	
信息	message	是		
数据	obj	是		登陆成功用户数据
请求：
https://domain/app/login/login?account=kjj&password=123456&nonceStr=9IwWhkuwn1NNwKIkD3sYPt7emdnlnEbr&timestamp=1497776341&appId=wxjg60SRAYs4NsNg&sign=AD028832E95AA45B15573D5F9C98CA6A
响应：
{"code":"0000","message":"成功","obj":{"com_id":"","customerId":"","department_key":"科技局","email":"","last_logintime":1497603840000,"login_name":"kjj","phone":"","sex":-1,"space_id":"","uid":"54707622b939d9e615","user_name":"科技局"}}
2.	更换手机号接口
请求参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
请求地址：https://domain/app/sysUser/updatePhone
基本参数
手机号	phone	是		phone
当前用户ID	userId	是	varchar	当前登录用户ID
来源ID	appId	是	varchar(16)	系统分配
签名	sign	是	varchar	签名
随机字符串	nonceStr	是	varchar(32)	32位随机字符串
发起时间	timestamp	是	Long	自1970年1月1日 0点0分0秒以来的秒数

返回参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
基本参数
是否成功	success	是	1	1成功，0失败
状态码	errorCode	是	4	
信息	message	是		
数据	obj	是		登陆成功用户数据
请求：
https://51kjdata.com:18080/app/sysUser/updatePhone?userId=1&phone=15900001111&nonceStr=jkLmTzvAR1ss40fvKMDVrdXmw58rfOOl&timestamp=1498289174&appId=wxjg60SRAYs4NsNg&sign=1A8FB4ACCC60DB15A46BB9BAAE7616A2 
响应：
{"code":"0000","message":"成功"}
3.	修改密码接口
请求参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
请求地址：https://domain/app/sysUser/updatePwd
基本参数
旧密码	oldPwd	是	6-20	数字或者字母
新密码	newPwd	是	6-20	数字或者字母
当前用户ID	userId	是	varchar	当前登录用户ID
来源ID	appId	是	varchar(16)	系统分配
签名	sign	是	varchar	签名
随机字符串	nonceStr	是	varchar(32)	32位随机字符串
发起时间	timestamp	是	Long	自1970年1月1日 0点0分0秒以来的秒数

返回参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
基本参数
是否成功	success	是	1	1成功，0失败
状态码	errorCode	是	4	
信息	message	是		
数据	obj	是		登陆成功用户数据
请求：
https://51kjdata.com:18080/app/sysUser/updatePhone?userId=1&phone=15900001111&nonceStr=jkLmTzvAR1ss40fvKMDVrdXmw58rfOOl&timestamp=1498289174&appId=wxjg60SRAYs4NsNg&sign=1A8FB4ACCC60DB15A46BB9BAAE7616A2 
响应：
{"code":"0000","message":"成功"}
4.	字典接口
请求参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
请求地址：https://domain/app/dict/query
基本参数
字典key	dictKey	是	varchar	qyzzChat:资质企业
rcqyChat:人才企业
rygm:人员规模
xssr:销售收入
来源ID	appId	是	varchar(16)	系统分配
签名	sign	是	varchar	签名
随机字符串	nonceStr	是	varchar(32)	32位随机字符串
发起时间	timestamp	是	Long	自1970年1月1日 0点0分0秒以来的秒数

返回参数列表
参数名称	参数编码	是否必须	字段长度	描述和样例
基本参数
是否成功	success	是	1	1成功，0失败
状态码	errorCode	是	4	
信息	message	是		
数据	obj	是		登陆成功用户数据
请求：
https://51kjdata.com:18080/app/dict/query?dictKey=qyzz&nonceStr=LJII2JL5AWk3RH9vjaaa7XItm3jsllA8&timestamp=1497776268&appId=wxjg60SRAYs4NsNg&sign=1F082A29BC85810BEFE79DBDD51DFDD3
响应：
{"code":"0000","message":"成功","obj":[{"dict_key":"gxjsqy","dict_value":"高新技术企业"},{"dict_key":"rjqy","dict_value":"软件企业"},{"dict_key":"sjmykjqy","dict_value":"省级民营科技企业"},{"dict_key":"lxryqy","dict_value":"留学人员企业"},{"dict_key":"dxsqy","dict_value":"大学生企业"}]}


