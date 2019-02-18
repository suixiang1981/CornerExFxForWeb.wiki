注意：相关产品正在完善，文档内容可能随时被修改。
# 简述
Corner ExFx(Corner Express Formework 凯纳敏捷框架)是基于Java Script的前后端统一的敏捷开发框架体系。
Corner ExFx for Web(适用于Web的版本)面向Web及跨平台技术体系，提供基于组件的前端快速开发体验。

* 免费：Corner ExFx for Web及基本组件集是免费的（一些商业组件除外）；
* 支持面向大型应用的开发：Corner ExFx 全面支持TypeScript；
* 前后端完全分离：允许在HTML中基于标签布局Corner ExFx容器、组件及您的自定义组件；
* 模块化：Corner ExFx for Web基于AMD标准构建。
* 快速绑定：可实现从HTML/XML到组件的快速数据绑定。
* 符合标准的界面：组件配色、样式、外观及转场动画完全符合Material Design（材料设计语言）规范。
* MVC及MVVM支持：结合Corner ExFx for Node.js或其它符合标准的Web服务，可实现MVC及MVVM架构应用程序。

您可以在任何Web项目中使用Corner ExFx for Web。对于新建的Web项目，我们推荐使用完全免费的Visual Studio Code作为开发工具。此文档介绍如何在Microsoft Windows 10(微软视窗10操作系统)中使用Visual Studio Code及Corner ExFx for Web进行开发。

# 安装开发工具
1. 安装Visual Studio Code
2. 安装npm（Node.js）
3. 安装TypeScript
4. 安装Chinese (Simplified) Language Pack for Visual Studio Code扩展（可选）
5. 安装Debugger for Chrome扩展
6. 安装Live Server扩展（可选）
7. 安装Chrome（谷歌浏览器）

## 1.安装Visual Studio Code
Visual Studio Code是我们推荐的开发工具。它完全免费。
访问[https://visualstudio.microsoft.com/zh-hans/downloads/](https://visualstudio.microsoft.com/zh-hans/downloads/)，下载安装程序安装。

## 2.安装npm
npm是安装TypeScript及其它扩展包所需要的包管理器。它包含在Node.js中。
访问[https://nodejs.org/en/](https://nodejs.org/en/)，下载安装程序安装。

## 3.安装TypeScript
在Windows中，点击“开始菜单”->“Windows系统”->“命令提示符”，启动命令行工具，输入以下指令使用npm安装TypeScript。  
`npm install -g typescript`  

![安装TypeScript](https://github.com/suixiang1981/WikiImages/blob/master/%E5%AE%89%E8%A3%85TypeScript.png?raw=true)

## 4.安装Chinese (Simplified) Language Pack for Visual Studio Code扩展（可选）
点击“开始菜单”->“Visual Studio Code”->“Visual Studio Code”启动Visual Studio Code。通过安装Chinese (Simplified) Language Pack for Visual Studio Code扩展实现Visual Studio Code的简体中文界面显示。  
在Visual Studio Code中使用快捷键“Ctrl+Shift+X”访问“Extensions(扩展)”，在搜索框中输入“chinese”访问“Marketplace(商店)”，搜索并找到“Chinese (Simplified) Language Pack for Visual Studio Code”，点击“Install（安装）”按钮安装。安装完成后，需要重新启动Visual Studio Code。
![安装Chinese (Simplified) Language Pack for Visual Studio Code扩展](https://github.com/suixiang1981/WikiImages/blob/master/%E5%AE%89%E8%A3%85Chinese%20(Simplified)%20Language%20Pack%20for%20Visual%20Studio%20Code%E6%89%A9%E5%B1%95.png?raw=true)

## 5.安装Debugger for Chrome扩展
Debugger for Chrome是能够在Chrome（谷歌浏览器）中使用的调试器。在调试模式时，通过Chrome访问服务运行前端应用程序时，可在Visual Studio Code中设置断点。  
在Visual Studio Code中使用快捷键“Ctrl+Shift+X”访问“扩展”，在搜索框中输入“chrome”访问“商店”，搜索并找到“Debugger for Chrome”，点击“安装”按钮安装。  
![安装Debugger for Chrome扩展](https://github.com/suixiang1981/WikiImages/blob/master/%E5%AE%89%E8%A3%85Debugger%20for%20Chrome%E6%89%A9%E5%B1%95.png?raw=true)

## 6.安装Live Server扩展（可选）
实际上，您可以在IIS(Internet Information Services 互联网信息服务)、Apache Tomcat等任何标准Web服务中间件中部署包含Corner ExFx的应用程序。在进行纯前端开发时，我们还可以通过Visual Studio的Live Server扩展进行快速部署和调试。  
在Visual Studio Code中使用快捷键“Ctrl+Shift+X”访问“扩展”，在搜索框中输入“Live Server”访问“商店”，搜索并找到“Live Server”，点击“安装”按钮安装。安装完成后，需要重新启动Visual Studio Code。
![安装Live Server扩展](https://github.com/suixiang1981/WikiImages/blob/master/%E5%AE%89%E8%A3%85Live%20Server%E6%89%A9%E5%B1%95.png?raw=true)

## 7.安装Chrome（谷歌浏览器）
Chrome(谷歌浏览器)是运行、调试现代Web程序的最佳工具。  
访问[https://www.google.cn/chrome/](https://www.google.cn/chrome/)，下载安装程序安装。

# 开发基于Corner ExFx的Web应用程序
1. 从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）
2. 组织项目文件夹
3. 使用Visual Studio Code打开项目
4. 运行“tsc:监视 - tsconfig.json”任务
5. 启动Live Server服务部署示例应用程序
6. 调试并修改代码

## 1.从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）
使用浏览器访问Corner ExFx for Web在GitHub上的托管地址[https://github.com/suixiang1981/CornerExFxForWeb](https://github.com/suixiang1981/CornerExFxForWeb)，点击“Code（代码）”选项卡，点击“Clone or download（克隆或下载）”按钮，在弹出的菜单中选择“download ZIP（下载ZIP压缩文件夹）”按钮下载包含最新Corner ExFx for Web的示例应用程序。
![从GitHub获取Corner ExFx for Web及基本示例应用程序（Hello World）](https://github.com/suixiang1981/WikiImages/blob/master/%E8%8E%B7%E5%8F%96CornerExFxForWeb.png?raw=true)

## 2.组织项目文件夹
在心仪的位置创建项目文件夹。文件夹名即项目名。将下载的压缩文件夹中“CornerExFxForWeb-master”文件夹的内容全部复制到项目文件夹中。  
示例应用程序中已经包含面向TypeScript的声明文件（.d.ts）、编译配置文件（tsconfig.json），面向Visual Studio Code及Debugger for Chrome扩展的调试配置文件（launch.json）。

## 3.使用Visual Studio Code打开项目
在Visual Studio Code中，使用“文件->打开文件夹”菜单打开刚刚创建的项目文件夹。

## 4.运行“tsc:监视 - tsconfig.json”任务
在Visual Studio Code中，使用“终端->运行任务”菜单打开任务对话框，选择“tsc:监视 - tsconfig.json”任务实现对项目修改内容的实时编译。
![运行“tsc:监视 - tsconfig.json”任务](https://github.com/suixiang1981/WikiImages/blob/master/%E8%BF%90%E8%A1%8Ctsc%E7%9B%91%E8%A7%86%E4%BB%BB%E5%8A%A1.png?raw=true)

## 5.启动Live Server服务部署示例应用程序
在Visual Studio Code中，点击状态栏右侧的“Go Live”按钮启动Live Server服务。默认情况下，Live Server服务会将项目文件夹作为主目录发布到localhost的5500端口上。
![启动Live Server服务](https://github.com/suixiang1981/WikiImages/blob/master/%E5%90%AF%E5%8A%A8LiveServer.png?raw=true)

## 6.调试并修改代码
在Visual Studio Code中浏览/修改代码，并按F5启动Chrome（谷歌浏览器）进入调试模式。
![调试并修改代码](https://github.com/suixiang1981/WikiImages/blob/master/%E8%B0%83%E8%AF%95CornerExFxWeb%E5%BA%94%E7%94%A8%E7%A8%8B%E5%BA%8F.png?raw=true)

