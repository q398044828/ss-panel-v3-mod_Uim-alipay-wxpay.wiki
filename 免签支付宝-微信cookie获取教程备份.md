#### 4. 获取支付宝COOKIE
- 浏览器访问：https://mbillexprod.alipay.com/enterprise/tradeListQuery.htm
- 登录支付宝账号
- 浏览器按f12再刷新一下
- 可以看到tradeListQuery.json
- 点击header它找到Cookie: 后面就是cookie全部复制到后台配置框内

#### 5. 获取微信COOKIE
- 浏览器访问：https://wx.qq.com（登陆过后的地址必须设置到后台支付设置里，登录完成后会有所变更）
- 手机扫码登录微信账号
- 浏览器按f12再刷新一下
- 可以看到webwxinit?r=*******
- 点击header它找到Cookie: 后面有cookie了

#### 6. 获取微信&支付宝付款码
- 直接到支付点加号
- 找到收付款
- 点击二维码收款
- 设置金额（如果你想多金额）
- 保存收款码
- 访问：https://cli.im/deqr 上传付款码二维码
- 解析出来的地址复制到后台管理的二维码地址框