##UserModel

###Error Code

|Name                       |Code| Description                                                                                       |
|:--------------------------|:---|:--------------------------------------------------------------------------------------------------|
|UsernameMissing            |200 |The username is missing or empty.                                                                  |
|PasswordMissing            |201 |The password is missing or empty.                                                                  |
|UsernameTaken              |202 |The username has already been taken.                                                               |
|UesrWithEmailNotFound      |205 |A user with the specified email was not found.                                                     |
|SessionMissing             |206 |A user object without a valid session could not be altered.                                        |
|MustCreateUserThroughSignup|207 |A user can only be created through signup.                                                         |
|InvalidSessionToken        |209 |The device's session token is no longer valid. The application should ask the user to log in again.|

###Interface
####1.注册
```swift
register(userName: String, userEmail: String, password: String, withCallbackFun callback: (Bool, NSError?) -> Void)
```

#####参数说明
* userName: 用户名
* userEmail: 用户邮箱，注册成功后Parse会给用户邮箱发送验证邮件
* password: 明文密码，Parse会在后台加密储存
* withCallbackFun: 注册后Parse有返回时的回调函数

####2.登录
```swift
login(userName: String, password: String, withCallbackFun callback: (PFUser?, NSError?) -> Void)
```

#####参数说明
* userName: 用户名
* password: 明文密码
* withCallbackFun: 登录后Parse有返回时的回调函数

####3.判断是否登录
```swift
hasLogin() -> Bool
```

#####返回值说明
* true:用户已登录，可以获取数据
* false: 用户未登录，无法获取数据


####4.登出
```swift
logout()
```