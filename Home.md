[Protractor](http://www.protractortest.org/) 是 AngularJS 团队构建的一个端对端的测试运行工具，模拟用户交互，帮助你验证你的Angular应用的运行状况。

它本身是一个npm模块，内部构建在WebDriverJS之上，使用Jasmine测试框架来定义测试。

Protractor能够真正让你的测试用例运行在浏览器上，完全模拟用户的真实行为。

Protractor运行e2e测试所依赖的主要有以下几个东西:
* WebDriver APIs，就是上面提到的WebDriverJs，是由Selenium提供给前端测试用的相关js api
* Selenium Server，一个后端jar包，用来负责跟浏览器驱动进行通讯用的
* WebDriver browser drivers，用来显示真实网站内容并与Selenium Server通讯用，这里才是传递真实浏览器操作的地方

整个运行过程如下图:

![](http://7mnova.com1.z0.glb.clouddn.com/protractor.png)

全局安装Protractor：
```
npm install -g protractor
```
这会安装两个命令行工具：protractor和webdriver-manager。命令行输入`protractor --version`来确保安装成功。

安装Selenium Server和webdriver
```
webdriver-manager update
```
但是在天朝，此法行不通，就算翻墙也不行。

最简单的办法是手动翻墙下载好后拷贝到安装目录protractor包里的selenium文件夹。
***
下载地址如下：

- Chrome Driver    [http://chromedriver.storage.googleapis.com/index.html](http://chromedriver.storage.googleapis.com/index.html)
- selenium-server  [http://selenium-release.storage.googleapis.com/index.html](http://selenium-release.storage.googleapis.com/index.html)

***
启动一个服务器：
```
webdriver-manager start
```
就让他在后台运行着吧，默认端口是4444。

服务器状态信息可以访问http://localhost:4444/wd/hub。

git clone 下测试代码，运行测试：
```
protractor conf.js
```
ps: 建议在本机执行测试，如果有同学能够在虚拟机里配置成功测试环境，欢迎分享出来！