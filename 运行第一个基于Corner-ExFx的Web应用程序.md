# 步骤列表
1. 从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）
2. 组织项目文件夹
3. 使用Visual Studio Code打开项目
4. 运行“tsc:监视 - tsconfig.json”任务
5. 启动Live Server服务部署示例应用程序
6. 运行并调试

# 1.从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）
使用浏览器访问Corner ExFx for Web在GitHub上的托管地址[https://github.com/suixiang1981/CornerExFxForWeb](https://github.com/suixiang1981/CornerExFxForWeb)，点击“Code（代码）”选项卡，点击“Clone or download（克隆或下载）”按钮，在弹出的菜单中选择“download ZIP（下载ZIP压缩文件夹）”按钮下载包含最新Corner ExFx for Web的示例应用程序。
![从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）](https://github.com/suixiang1981/WikiImages/blob/master/%E8%8E%B7%E5%8F%96CornerExFxForWeb.png?raw=true)

# 2.组织项目文件夹
在心仪的位置创建项目文件夹。文件夹名即项目名。将下载的压缩文件夹中“CornerExFxForWeb-master”文件夹的内容全部复制到项目文件夹中。  
示例应用程序中已经包含面向TypeScript的声明文件（.d.ts）、编译配置文件（tsconfig.json），面向Visual Studio Code及Debugger for Chrome扩展的调试配置文件（launch.json）。

# 3.使用Visual Studio Code打开项目
在Visual Studio Code中，使用“文件->打开文件夹”菜单打开刚刚创建的项目文件夹。

# 4.运行“tsc:监视 - tsconfig.json”任务
在Visual Studio Code中，使用“终端->运行任务”菜单打开任务对话框，选择“tsc:监视 - tsconfig.json”任务实现对项目修改内容的实时编译。
![运行“tsc:监视 - tsconfig.json”任务](https://github.com/suixiang1981/WikiImages/blob/master/%E8%BF%90%E8%A1%8Ctsc%E7%9B%91%E8%A7%86%E4%BB%BB%E5%8A%A1.png?raw=true)

# 5.启动Live Server服务部署示例应用程序
在Visual Studio Code中，点击状态栏右侧的“Go Live”按钮启动Live Server服务。默认情况下，Live Server服务会将项目文件夹作为主目录发布到localhost的5500端口上。
![启动Live Server服务](https://github.com/suixiang1981/WikiImages/blob/master/%E5%90%AF%E5%8A%A8LiveServer.png?raw=true)

# 6.运行并调试
在Visual Studio Code中浏览/修改代码，并按F5启动Chrome（谷歌浏览器）进入调试模式。
![调试并修改代码](https://github.com/suixiang1981/WikiImages/blob/master/%E8%B0%83%E8%AF%95CornerExFxWeb%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F.png?raw=true)
