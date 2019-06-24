##贷款大师
### (一). 项目目录 
#### A. actions - - - - - - - - - - - - react-redux action 函数
1. [configActions.js](#configActions)
2. [haveBorrowActions.js](#haveBorrowActions)
3. [loanActions.js](#loanActions)
4. [loanSupplyActions.js](#loanSupplyActions)
5. [modalActions.js](#modalActions)
6. [myWalletActions.js](#myWalletActions)
7. [pickerActions.js](#pickerActions)
8. [toastActions.js](#toastActions)
9. [usersActions.js](#usersActions)
 
#### B. assets  - - - - - - - - - - - - 项目图片资源及字体资源
1. fonts  字体目录
2. images    图片资源
3. areas.json   中国城市列表
4. cities.json  中国城市列表


#### C. components  - - - - - - - - - - - - 公共组件
1. [AlphaPicker.js](#AlphaPicker) 城市分类列表   暂无使用
2. [ApplicationStatus.js](#ApplicationStatus)  我的订单  
4. [BottomTabBarButton.js](#BottomTabBarButton) TabStackNavigator.js 定义使用
5. [BtnCountdown.js](#BtnCountdown) 验证码倒计时按钮
6. [BtnDepositAccount.js](#BtnDepositAccount) '存管账户提款'按钮
7. [BtnDoneForKeyboard.js](#BtnDoneForKeyboard) 键盘弹起时 键盘上自定义头部视图
8. [Carousel.js](#Carousel) 轮播图banner
9. [CircularProgress.js](#CircularProgress) 进度条
10. [DetailAddress.js ](#DetailAddress) 填写居住详细地址
11. [FormElements.js](#FormElements) 表单cell
12. [ListWithPage.js](#ListWithPage) KeyboardAwareFlatList 组件封装
13. [LoanAmountAndTerms.js](#LoanAmountAndTerms) 贷款金额及条款
14. [LoanModalToast.js](#LoanModalToast) 城市分类列表   暂无使用
15. [LoanPageCreditCard.js](#LoanPageCreditCard) 首页 信用分 账单 TopNavs下  '额度申请' 卡片
16. [LoanPageHotLoans.js](#LoanPageHotLoans)  产品推荐列表 
17. [LoanPageProfileModules.js](#LoanPageProfileModules) 按钮列表
18. [LoanPageRecommends.js](#LoanPageRecommends)  产品推荐列表
19. [ModalComponent.js](#ModalComponent) Modal 弹窗控制中心   loading 接口弹窗等
20. [NoticeIcon.js](#NoticeIcon)   消息 按钮
21. [ProvinceCityPicker.js](#ProvinceCityPicker)  城市区域选择组件
22. [Reminder.js](#Reminder)  提醒
23. [RootComponent.js](#RootComponent) 组件管理,路由定义 设备授权 上报数据 入口
24. [SecondaryHeader.js](#SecondaryHeader) 左边蓝色竖标签 右边文字描述   最右端按钮提示
25. [Spinner.js](#Spinner) loading 状态样式管理
26. [StatusBarComponent.js](#StatusBarComponent)  状态栏 管理
27. [Tabs.js](#Tabs)   TabContent 订单空模板提示 => 订单 列表空界面
28. [TitleBarComponent.js](#TitleBarComponent)  自定义导航栏  => 各个screen 文件中均有使用
29. [Toast.js](#Toast)  接口请求状态\自定义提示文案 等弹窗

#### D. navigators  - - - - - - - - - - - - 导航定义 Tabbar 路由文件
1. [LoanStack.js](#LoanStack) tabbar "首页"配置
2. [OrdersStack.js](#OrdersStack) tabbar "订单"配置
3. [MeStack.js](#MeStack) tabbar "我的"配置
4. [WebTabStack.js](#WebTabStack) tabbar 导航路由定义页为"webView"时配置
5. [RootNavigator.js](#RootNavigator)  导航路由定义
6. [TabsData.js](#TabsData) tabbar 配置
7. [TabStackNavigator.js](#TabStackNavigator)  底部tabbar控制


#### E. reducers  - - - - - - - - - - - - react-redux reducer 状态机管理

#### E. screens  - - - - - - - - - - - - 路由文件
#### F. screensComponents   - - - - - - - - - - - - 信用分及钱包子组件
#### H. App.js - - - - - - - - - - - - 工具文件
#### I. config.js - - - - - - - - - - - - 工具文件
#### J. configureMiddleware.js - - - - - - - - - - - - redux 中间件 action reducer 控制
#### K. configureReducer.js - - - - - - - - - - - - redux reducer 定义的使用
#### L. createStore.js - - - - - - - - - - - - redux  store 定义
#### M. initialState.js - - - - - - - - - - - - redux 初始值配置 
#### N. package.json - - - - - - - - - - - - 三方包管理

##### loanActions