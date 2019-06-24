# 贷款大师
## (一). 目录 
### A. actions - - - - - - - - - - - - react-redux action 函数
1. [configActions.js](#configActions) app配置信息更新
2. [haveBorrowActions.js](#haveBorrowActions) 信用分
3. [loanActions.js](#loanActions) 贷款首页
4. [modalActions.js](#modalActions) 弹窗类型控制 显示与消失 
5. [myWalletActions.js](#myWalletActions) 我的钱包页
6. [pickerActions.js](#pickerActions) 选择器控制 显示与消失
7. [toastActions.js](#toastActions) 类型控制 显示与消失
8. [usersActions.js](#usersActions) 用户信息/手机设备信息
 
### B. assets  - - - - - - - - - - - - 项目图片资源及字体资源
1. fonts  字体目录
2. images    图片资源
3. areas.json   中国城市列表
4. cities.json  中国城市列表


### C. components  - - - - - - - - - - - - 公共组件
1. AlphaPicker.js 城市分类列表   暂无使用
2. [ApplicationStatus.js](#ApplicationStatus)  我的订单  
3. [BottomTabBarButton.js](#BottomTabBarButton) TabStackNavigator.js 定义使用
4. [BtnCountdown.js](#BtnCountdown) 验证码倒计时按钮
5. [BtnDepositAccount.js](#BtnDepositAccount) '存管账户提款'按钮
6. [BtnDoneForKeyboard.js](#BtnDoneForKeyboard) 键盘弹起时 键盘上自定义头部视图
7. [Carousel.js](#Carousel) 轮播图banner
8. [CircularProgress.js](#CircularProgress) 进度条
9. [DetailAddress.js ](#DetailAddress) 填写居住详细地址
10. [FormElements.js](#FormElements) 表单cell
11. [ListWithPage.js](#ListWithPage) KeyboardAwareFlatList 组件封装
12. [LoanAmountAndTerms.js](#LoanAmountAndTerms) 贷款金额及条款
13. [LoanModalToast.js](#LoanModalToast) 首页modal弹窗组件  未登录引导 新用户引导  拒就赔引导
14. [LoanPageCreditCard.js](#LoanPageCreditCard) 首页 信用分 账单 TopNavs下  '额度申请' 卡片
15. [LoanPageHotLoans.js](#LoanPageHotLoans)  产品推荐列表 
16. [LoanPageProfileModules.js](#LoanPageProfileModules) 按钮列表
17. [LoanPageRecommends.js](#LoanPageRecommends)  产品推荐列表
18. [ModalComponent.js](#ModalComponent) Modal 弹窗控制中心   loading 接口弹窗等
19. [NoticeIcon.js](#NoticeIcon)   消息 按钮
20. [ProvinceCityPicker.js](#ProvinceCityPicker)  城市区域选择组件
21. [Reminder.js](#Reminder)  提醒
22. [RootComponent.js](#RootComponent) 组件管理,路由定义 设备授权 上报数据 入口
23. [SecondaryHeader.js](#SecondaryHeader) 左边蓝色竖标签 右边文字描述   最右端按钮提示
24. [Spinner.js](#Spinner) loading 状态样式管理
25. [StatusBarComponent.js](#StatusBarComponent)  状态栏 管理
26. [Tabs.js](#Tabs)   TabContent 订单空模板提示 => 订单 列表空界面
27. [TitleBarComponent.js](#TitleBarComponent)  自定义导航栏  => 各个screen 文件中均有使用
28. [Toast.js](#Toast)  接口请求状态\自定义提示文案 等弹窗

### D. navigators  - - - - - - - - - - - - 导航定义 Tabbar 路由文件
1. [LoanStack.js](#LoanStack) tabbar "首页"配置
2. [OrdersStack.js](#OrdersStack) tabbar "订单"配置
3. [MeStack.js](#MeStack) tabbar "我的"配置
4. [WebTabStack.js](#WebTabStack) tabbar 导航路由定义页为"webView"时配置
5. [RootNavigator.js](#RootNavigator)  导航路由定义
6. [TabsData.js](#TabsData) tabbar 配置
7. [TabStackNavigator.js](#TabStackNavigator)  底部tabbar控制


### E. reducers  - - - - - - - - - - - - react-redux reducer 状态机管理
1. [configReducer.js](#configReducer) app配置信息更新
2. [deviceReducer.js](#deviceReducer) 项目配置信息
3. [haveBorrowReducer.js](#haveBorrowReducer) 信用分
4. [loanReducer.js](#loanReducer) 贷款首页
5. [modalReducer.js](#modalReducer) 弹窗类型控制 显示与消失 
6. [myWalletReducer.js](#myWalletReducer) 我的钱包页
7. [pickerReducer.js](#pickerReducer) 选择器控制 显示与消失
8. [toastReducer.js](#toastReducer) 类型控制 显示与消失
9. [usersReducer.js](#usersReducer) 用户信息/手机设备信息

### F. screens  - - - - - - - - - - - - 路由文件
1. [AboutScreen.js](#AboutScreen)  关于我们
2. [AccountScreen.js](#AccountScreen)  设置
3. [ActivateInitialBalance.js](#ActivateInitialBalance)  订单状态(提现失败\激活中等状态 中间页管理)
4. [ApplicationHistoryScreen.js](#ApplicationHistoryScreen)  借款记录
5. [ApplicationStatusScreen.js](#ApplicationStatusScreen)  我的订单(订单页)
6. [ChooseProductsScreen.js](#ChooseProductsScreen) 激活额度 (批量申请页)
7. [CityPicker.js](#CityPicker)  城市列表页(包含城市定位)
8. [DemandCashScreen.js](#DemandCashScreen)  极速提现页 
9. [DetailAddress.js](#DetailAddress)   填写居住详细地址
10. [HaveBorrowCreditScoreIntroduce.js](#HaveBorrowCreditScoreIntroduce)  信用分介绍
11. [HaveBorrowCreditScreen.js](#HaveBorrowCreditScreen) 信用分页
12. [IdentityVerifyScreen.js](#IdentityVerifyScreen)   身份证认证页
13. [LoanInvoiceScreen.js](#LoanInvoiceScreen)  账单详情(含 还款 分期)
14. [MemberProductsScreen.js](#MemberProductsScreen)  解锁特权
15. [MyContacts.js ](#MyContacts) 我的联系人(入口解锁特权\首页我的联系人等)
16. [MyProfileScreen.js](#MyProfileScreen)  我的资料 基本资料 认证资料 认证
17. [MyWalletHome.js](#MyWalletHome)  我的钱包
18. [NotificationCenter.js](#NotificationCenter)  消息中心
19. [OfflineRepayment.js](#OfflineRepayment)  线下贷款 线下还款 
20. [PersonalBasicInfo.js](#PersonalBasicInfo)  个人信息资料(PersonalInfo.js实现详细内容)
21. [PersonalJobInfo.js](#PersonalJobInfo)  工作信息资料(PersonalInfo.js实现详细内容)
22. [ProductDetailScreen.js](#ProductDetailScreen)  产品详情(入口:产品激活额度页)
23. [SubmitSingleProduct.js](#SubmitSingleProduct)  老的'我的资料'(实现在MyProfileAndSubmitProduct.js)
24. [TabStackNavigator.js](#TabStackNavigator)  底部tabBar 控制(点击事件等)
25. [UploadCredentials.js](#UploadCredentials)  证件上传
26. [ViewImageScreen.js](#ViewImageScreen)  查看图片(图片放大等)
27. [WebviewComponent.js](#WebviewComponent)  (react-native-webView 组件)
28. [WebTabScreen.js](#WebTabScreen) tabbar web控制

### G. screensComponents   - - - - - - - - - - - - 信用分及钱包子组件
### H. util   - - - - - - - - - - - - 工具函数
1. captureScreen.js   截图管理  使用   react-native-view-shot  实现
2. [codePush.js ](#codePush)  使用react-native-code-push  处理热更 
3. [ColorsConstant.js](ColorsConstant)  颜色管理文件
4. [connectivity.js](connectivity)   网络连接状态 管理  使用 react-native  NetInfo API 实现 
5. [DeviceStorage.js](DeviceStorage)    本地文件存储封装  使用 AsyncStorage API 实现
6. [errorHandler.js](errorHandler)  接口请求 报错提示管理  使用在各个 Reducer中
7. [GeneralConstant.js](GeneralConstant)  常数文案配置
8. [global.js](global)  全局变量配置
9. [iconSets.js](iconSets) svg icon   react-native-vector-icons 配合  IconFont.json 实现  
10. [installApk.js](installApk)  安卓下载 安装 apk 文件 处理 react-native-fs 实现读取文件  下载文件功能
11. [LinkRoutes.js](LinkRoutes)  跳转
12. [native.js](native)  与原生交互通信的函数定义  (ios 
NativeManager.m文件 )
13. [queue.js](queue)  
14. [transit.js](transit)  对请求回来的数据一种表现方式,加强数据的不可变性 
15. [underscore.js](underscore)  一套完善的函数式编程的接口，让我们更方便地在JavaScript中实现函数式编程
16. [utils.js](utils) 工具函数

### I. App.js - - - - - - - - - - - - 入口文件
### J. config.js - - - - - - - - - - - - App版本号 热更版本号 接口url 等配置信息控制  
### K. configureMiddleware.js - - - - - - - - - - - - redux 中间件 action reducer 控制
### L. configureReducer.js - - - - - - - - - - - - redux reducer 定义的使用
### M. createStore.js - - - - - - - - - - - - redux  store 定义
### N. initialState.js - - - - - - - - - - - - redux 初始值配置 
### O. package.json - - - - - - - - - - - - 三方包管理


 
## (二). 描述       
### components - - - - - - - - - - - - 公共组件
#### ApplicationStatus 
 &nbsp; (1). OrdersScreen.js 使用 入口为 tabbar  
 &nbsp; (2). ApplicationStatusScreen.js 入口在'我的'页面
 
#### BottomTabBarButton
 &nbsp; (1). TabStackNavigator.js 定义使用
 
#### BtnCountdown 
 &nbsp; (1). SmsCaptchaModal.js 短信发送  
 &nbsp; (2). DemandCashScreen.js 极速提现 
#### BtnDepositAccount 
 &nbsp; (1). ApplicationHistoryScreen.js 借款记录列表viewl中 
 &nbsp; (2). LoanPageLoanApplies.js 我的贷款 列表 view 中 
#### BtnDoneForKeyboard 
 &nbsp; (1). ApplicationStatus.js 我的订单  
 &nbsp; (2). [ModalComponent.js](#ModalComponent)  Modal 弹窗  
 &nbsp; (3). MyProfileAndSubmitProduct.js 资料认证(我的资料) 额度激活 "产品详情"入口 
#### Carousel 
 &nbsp; (1). LoanScreen.js  轮播图banner   
#### CircularProgress  
 &nbsp; (1). CircularProgressAnimatable.js = >  MyProfileAndSubmitProduct.js 我的资料页 信用分进度条
#### DetailAddress 
#### FormElements  
 &nbsp; (1). LoanScreen.js 首页-> LoanPageMemberPromotion.js 贷款总被拒 查一查是否上黑名单 底部身份证姓名等个人信息  
 &nbsp; (2). DetailAddress.js  
 &nbsp; (3). MyContacts.js 我的联系人  
 &nbsp; (4). PersonalInfo.js 个人信息\工作信息列表view   
 &nbsp; (5). [ProductElements.js](#ProductElements) 产品所需资料view   
 &nbsp; (6). SmsCaptchaModal.js  还款短信验证   
 &nbsp; (7). DemandCashScreen.js 极速提现页     
 &nbsp; (8). UploadCredentials.js  证件上传  
 
#### LoanPageLoanApplies 
 &nbsp; (1). LoanScreen.js 首页->   我的贷款 列表   
 &nbsp; (2). ApplicationStatus.js   我的订单->   列表

#### ListWithPage  
 &nbsp; (1). LoanPageLoanApplies.js 订单列表   
 &nbsp; (2). ApplicationHistoryScreen.js 借款记录列表  
 &nbsp; (3). NotificationCenter.js 消息中心列表
 
#### LoanAmountAndTerms 
 &nbsp; (1). ProductList.js 产品列表  表单中 -> 借多少借多久栏 
 &nbsp; (2). MyProfileAndSubmitProduct.js   资料认证(我的资料)  顶部 '激活额度' -> 借多少借多久栏  

#### LoanModalToast 
 &nbsp; (1). [ModalComponent.js](#ModalComponent) 使用定义在 
####  LoanPageCreditCard   
 &nbsp; (1). 首页 信用分 账单 TopNavs下  '额度申请' 卡片

####  LoanPageHotLoans  
&nbsp; (1). LoanScreen.js  热门贷款 列表  
&nbsp; (2). MyProfileAndSubmitProduct.js  专属特权产品  列表    
&nbsp; (3). ActivateInitialBalance.js 订单状态  产品推荐 列表  

####  LoanPageProfileModules
&nbsp; (1). LoanScreen.js  个人资料  按钮列表  
&nbsp; (2). MyProfileAndSubmitProduct.js 基本资料 认证资料 按钮列表  
  
####  LoanPageRecommends  
&nbsp; (1). LoanScreen.js   个人资料 上的产品推荐列表 
&nbsp; (2). MyProfileAndSubmitProduct.js 基本资料 认证资料 底部 专属特权产品 推荐 列表 

####  ModalComponent 
&nbsp; (1). 引用在 RootComponent.js   详细使用请参考 README.md 文档说明 
 
####  NoticeIcon 
&nbsp; (1). LoanScreen.js   TitleBar    extraTextOnRight 自定义右边按钮  
&nbsp; (2). MeScreen.js   renderStickyComponent () 中右边自定义按钮

####  ProvinceCityPicker
 &nbsp; (1). 使用在DetailAddress.js 
 
#### PureInformation
 &nbsp; (1). 使用在 OfflineRepayment.js
   
#### ProductElements  
 &nbsp; (1). [ProductList.js](#ProductList) 产品列表  
 &nbsp; (2). [LoanPageLoanApplies.js](#LoanPageLoanApplies) 我的贷款 列表  
 
#### ProductList 
 &nbsp; (1). ChooseProductsScreen.js 激活额度列表 (首页'批量申请' 入口)    
 &nbsp; (2). MemberProductsScreen.js 解锁特权列表 

#### Reminder 
&nbsp; (1). 使用在 OfflineRepayment.js

#### RootComponent  
&nbsp; (1). getProps  function  获取当前props  
&nbsp; (2). stateChanged   StateChanged对象 用来检测路由变化  添加监听 发送监听  删除   
&nbsp; (3). handleQueuedActions  function  队列权限操作   
&nbsp; (4). handleForceUpdate function 强制更新

#### SecondaryHeader  
&nbsp; (1). 首页中 个人资料\我的贷款\热门贷款 标题提示    
&nbsp; (2). 我的  我的订单\我的服务 标题提示等   
 
#### Spinner  
 使用 react-native-spinkit 实现  存在的问题 是 在 ios 中 loding 不居中  安卓正常 

#### StatusBarComponent

#### Tabs  TabContent 
&nbsp; (1). 订单空模板提示   => 订单 列表空界面
#### TitleBarComponent 

#### Toast

###  util   - - - - - - - - - - - - 工具函数

#### GeneralConstant 
&nbsp; (1). newOrderTabs   订单 顶部tab 配置   
&nbsp; (2). PERMISSIONS_PAIRS  权限信息配置     
&nbsp; (3). PERMISSIONS 权限信息配置   
&nbsp; (4). failedOrdersIds 失败的订单 状态code 码   
&nbsp; (5). allOrderStatusIds 全部订单 的状态码  使用在 订单 -> 全部 项         unusedStatusIds 未使用的状态   
&nbsp; (6). CUSTOMERSERVICE_URL 贷款大师客服 h5 链接地址  
&nbsp; (7). COOKIE_DOMAIN_JDQ 域名 配置地址   
&nbsp; (8). IMAGE_TYPES 图片类型配置 

#### LinkRoutes 
&nbsp; (1). handleOpenURL   function  链接参数判断 过滤 指向路由跳转 ; Linking.getInitialURL 本应用被其注册过的外部url调起时  
&nbsp; (2). handleMsgData   function  处理 推送跳转  链接处理通过 id 请求getMsgStatus接口 处理路由跳转  reqMsgStatus    function 配合使用  
&nbsp; (3). handleMsgStatus   function 监听 getMsgStatus 状态变化 并将其置空

#### native
&nbsp; (1). 获取通讯录\联系人信息 getContact   
&nbsp; (2). 获取定位 getLocation       
&nbsp; (3). 打开原生webView openWebview  
&nbsp; (4). 原生登录 login  登录后 SessionId 的获取   
&nbsp; (5). 应用发布渠道   
&nbsp; (6). installAPK 安卓平台的包下载安装通信  
&nbsp; (7). 短信 等获取 

#### queue 
&nbsp; (1). generateId   function     生成一个随机的id ,1-9的随机数+随机的字符串+当前的日期+随机的字符串 ; 用在给底部tabbar 按钮定义一个id(实际中并没有真正使用)  
&nbsp; (2). uniqueId   function    生成一个唯一的id       
&nbsp; (3). queuedActions    function    设置权限管理 添加 add 删除dele 推迟授权 pend  

#### underscore 
[ 介绍使用](https://www.liaoxuefeng.com/wiki/1022910821149312/1056305537410240 )    
[ 官网](https://underscorejs.org/)

#### utils 
&nbsp; (1). postCollectedDataTypes  Object  收集的数据类型配置  
&nbsp; (2). collectedDataModified 未使用    
&nbsp; (3). lastCollectedDataTypeModified 未使用  
&nbsp; (4). regHttp  func   url  http | https 正则匹配  
&nbsp; (5). validJson function   判断 传入的 字符串是否是 json 格式   
&nbsp; (6). deepClone function 深拷贝  
&nbsp; (7). isItValid function 返回传入的数值是否是有效的类型  
&nbsp; (8). getValue func 根据key值取到对象中的值  
&nbsp; (9). validateColorFormat func 过滤16进制颜色色值  
&nbsp; (10). validate  Object   校验 配置  
```
 username  func 用户名校验  | email  func 邮箱校验  |  password   repassword   func密码校验  |  phoneR  func 手机号校验 | identity  func 身份证校验 | imgUrl  func   图片链接校验
```   
&nbsp; (11). onModal   func    
```
ModalComponent 实际运用  具体参照项目README.md 文档描述使用用法 
```  
&nbsp; (12). handleRequesting func 接口请求的状态提示    
&nbsp; (13). mapObjToStr  func 未使用   将对象转换成json字符串  
&nbsp; (14). handleUserData func 使用  AsyncStorage Api 操作数据存储读取移除等操作  
&nbsp; (15). handleProps func   action 触发的 props 改变后 获取prop的新值,通过callBack 在告知相关页面 处理  
&nbsp; (16). transformOrigin func transform 动画 未使用  
&nbsp; (17). handleAndroidBackBtn func 控制安卓平台下 底部物理返回键操作及提示  
&nbsp; (18). generateNumbers func 生成一个随机的数并放在数组中返回  
&nbsp; (19). getCurrentRouteName func 获取当前路由名称  
&nbsp; (20). clipPhone func 将手机号中间数字替换成 *  
&nbsp; (21). compareJson 两个 json 对象比较 暂未使用    
&nbsp; (22). transformAmountPeriod func 将 product 中的时间转换并返回  
&nbsp; (23). sendToast  func toast 使用   
&nbsp; (24). requestPermission func 权限获取 设置  
&nbsp; (25). reqPermissionsModal func 权限设置失败后,需要提醒重新设置的弹窗配置  
&nbsp; (26). reqPermissionIntegrated func 权限设置获取配合  requestPermission func 使用  
&nbsp; (27). transformToPermApiNames func 将请求回来的权限名称转大写并过滤本地配置取交集操作,在将新值返回  
&nbsp; (28). handlePermissionsWithSpecificTypes func  处理具有特定类型的权限 暂未使用   
&nbsp; (29). handlePermissions func 处理权限   待填写  
&nbsp; (30). checkContactValue func 检查传入所要填写的信息是否符合条件,不符合的依据特定条件进行筛选赋值并返回符合要求的数据   主要用在用户信息输入  
&nbsp; (31). handleAmountPeriodChange func 输入框输入的数值金额进行判断是否符合当前的要求不符合要求的toast 弹窗提示 并执行回调   
&nbsp; (32). evaluatePayback func 未使用  根据 所传进来的贷款金额及日期,在里面添加更多的相关信息并返回    
&nbsp; (33). resetNavToIndex func 重新设置 路由 跳转为指定的路由内  
&nbsp; (34). resetUserCredential func 重置用户信息并删除本地存储的sessionId    用在用户退出时的操作    
&nbsp; (35). sendToLogin func 调用原生登录 登录成功后 执行回调,刷新状态栏,请求获取相关配置信息  以及跳转到指定点击的路由内  goNextRouteAction   
&nbsp; (36). handlePropSubmitProducts func  文件提交处理  状态提示,提交结果状态提示  submitProducts   并根据相对应的状态跳转到指定页面  
&nbsp; (37). handleSubmitRecommendsResult func 未使用  app 跳转下载   
&nbsp; (38). handleDlAndInstallApk  func 安卓环境下 处理url 下载安装   
&nbsp; (39). verifyIdModule func 校验 id        
      

