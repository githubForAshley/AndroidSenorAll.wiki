# 安全认证
目前关于apikey申请和修改，请在“账户->API管理”页面进行相关操作。其中AccessKey为API 访问密钥，SecretKey为用户对请求进行签名的密钥（仅申请时可见）。
** * 重要提示：这两个密钥与账号安全紧密相关，无论何时都请勿向其它人透露。**

# 合法请求结构
基于安全考虑，除行情API 外的 API 请求都必须进行签名运算。一个合法的请求由以下几部分组成：
* 方法请求地址 即访问服务器地址：api.bitget.com后面跟上方法名，比如api.bitget.com/api/v1/account/accounts。
* API 访问密钥（accesskey） 您申请的 APIKEY 中的AccessKey。
* 签名方法（sign） 用户计算签名的基于哈希的协议，此处使用SHA1的SecretKey和请求参数进行MD5加密的结果作为取值。
* 时间戳（req_time） 您发出请求的时间(13位时间戳，取整数)
* 每个方法都有一组用于定义 API 调用的参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：对于GET请求，每个方法自带的参数都需要进行签名运算。
* 签名 签名计算得出的值，用于确保签名有效和未被篡改。
**例：**
 https://api.bitget.com/api/v1/account/accounts?
method=accounts&accesskey=akxxxxxxxxx&sign=c60xxxxxxxxxa9a&
req_time=1528438786362

# 签名运算
API 请求在通过 Internet 发送的过程中极有可能被篡改。为了确保请求未被更改，我们会要求用户在每个请求中带上签名（行情 API 除外），来校验参数或参数值在传输途中是否发生了更改。

**计算签名所需的步骤：**
1. 规范要计算签名的请求
因为使用 HMAC 进行签名计算时，使用不同内容计算得到的结果会完全不同。所以在进行签名计算前，请先对请求进行规范化处理。下面以查询个人资产详情请求为例进行说明


```
https://api.bitget.com/api/v1/account/accounts?
method= accounts&accesskey=ak4****d4
&sign=7c8*****f1c&req_time=1529137093705
```

2. 按照ASCII码的顺序对参数名进行排序(使用 UTF-8 编码)。
例如，下面是请求参数的原始顺序，进行过编码后。


```
method=accounts
```

3.  计算签名，将以下两个参数传入加密哈希函数：

- 要进行签名及选的字符串


```
method=accounts
```

- 进行签名的密钥(SecretKey)


```
2a72********a5c6a6dafc2
```

使用SecretKey之前先进行encode(UTF-8)再进行SHA1实例化，以16进制输出字符串，创建两个64位字节数组(keyInput,keyOutput)，以SecretKey实例化的结果的长度为分界点，前面为0，keyInput后面的数据填充字节54，keyOutput后面的数据填充字节92；循环SecretKey实例化的结果的长度，SecretKey的结果每个数与上0x36的结果填入到keyInput的当前位置，与上0x5c的结果填入到keyOutput得到当前位置；创建MD5对象，先update keyInput，在update请求参数的encode(UTF-8)字节数组，进行digest()，再reset()，再update keyOutput，再update第一次digest的结果，并进行update(dg, 0, 16)，在进行digest()，最后输出十六进制的字符串。如下：



```
SecretKey SHA1实例化结果：
a9174edfbcc35aa151121bc41c86c0fd22c84b00
MD5加密结果
d1bb22263844b4b6e05f16307bb6ae7a
```

4. 将上述值作为参数sign的取值添加到 API 请求中，并且取该时间的时间戳(13位时间戳,整数)，作为参数req_time的取值添加到API请求中，并且将AccessKey作为参数accesskey的取值添加到API的请求中。


5. 最终，发送到服务器的API请求应该为：


```
http://api.bitget.com/api/v1/account/accounts?method= accounts&accesskey=ak4****d4&sign=7c8*****f1c&req_time=1529137093705
```






