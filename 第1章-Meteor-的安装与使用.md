目前最新的 Meteor 版本为 0.6.6.3 ，官方支持 Mac 和 Linux 平台，要求：

- Mac： OS X 10.6 and above
- Linux： x86 and x86_64 systems 

目前官方并不支持 Windows 平台（将来会支持），但有 Meteor 爱好者提供了一个非官方的 Windows 下的 Meteor 安装包可供下载使用。下载地址为：[http://win.meteor.com](http://win.meteor.com) 。

### 安装 Meteor ###

Windows 下我们下载安装包安装即可，在 Mac 或 Linux 下我们需要使用以下命令安装 Meteor ：

    $ curl https://install.meteor.com | /bin/sh

### 创建一个项目 ###

    $ meteor create myapp

这里我们创建了一个 Meteor 项目，一个名为 myapp 的文件夹，里面有 myapp.js 、myapp.html 、myapp.css 三个文件和一个 .meteor 文件夹。

**注意**：假如在 Windows 下出现不识别 Meteor 命令的情况，只需将 Meteor 安装目录下的 meteor.bat 加入环境变量即可。

### 运行 Meteor ###

我们先不去管这几个文件有什么内容或有什么作用，运行以下命令启动我们的 Meteor 应用。

    $ cd myapp
    $ meteor

然后终端会显示：

    => Meteor server running on: http://localhost:3000/

打开浏览器访问 localhost:3000 ，显示如下：

![](https://github.com/nswbmw/N-weibo/blob/master/public/1.1.jpg?raw=true)

这说明我们的 Meteor 应用成功运行了。

### Meteor 命令 ###

在 Meteor 应用内运行 `meteor help` 可以查看 Meteor 有哪些命令：

    $ meteor help
    Usage: meteor [--version] [--release <release>] [--help] <command> [<args>]
    
    With no arguments, 'meteor' runs the project in the current
    directory in local development mode. You can run it from the root
    directory of the project or from any subdirectory.
    
    Use 'meteor create <name>' to create a new Meteor project.

    Commands:
       run             [default] Run this project in local development mode
       create          Create a new project
       update          Upgrade this project to the latest version of Meteor
       add             Add a package to this project
       remove          Remove a package from this project
       list            List available packages
       bundle          Pack this project up into a tarball
       mongo           Connect to the Mongo database for the specified site
       deploy          Deploy this project to Meteor
       logs            Show logs for specified site
       reset           Reset the project state. Erases the local database.
       test-packages   Test one or more packages

    See 'meteor help <command>' for details on a command.

### Meteor 包 ###

Meteor 也有包的概念，虽然 Meteor 是基于 Node.js 的，但 Node.js 的包并不能直接在 Meteor 应用中使用。Meteor 自建了一套包的系统，考虑到在 1.0 版本之前 Meteor 的 API 有可能有较大变化，官方并没有给出包的具体制作方法，而只提供了一些常用的包。在一个 Meteor 应用目录下运行 `meteor list` 查看有哪些当前可用的包。

    $ meteor list

    accounts-base          A user account system
    accounts-facebook      Login service for Facebook accounts
    accounts-github        Login service for Github accounts
    accounts-google        Login service for Google accounts
    accounts-meetup        Login service for Meetup accounts
    accounts-password      Password support for accounts.
    accounts-twitter       Login service for Twitter accounts
    accounts-ui            Simple templates to add login widgets to an app.
    accounts-ui-unstyled   Unstyled version of login widgets
    accounts-weibo         Login service for Sina Weibo accounts
    amplify                API for Persistant Storage, PubSub and Request
    appcache               enable the application cache in the browser
    audit-argument-checks  Try to detect inadequate input sanitization
    autopublish            Automatically publish the entire database to all clients
    backbone               A minimalist client-side MVC framework
    bootstrap              Front-end framework from Twitter
    code-prettify          Syntax highlighting of code, from Google
    coffeescript           Javascript dialect with fewer braces and semicolons
    d3                     Library for manipulating documents based on data.
    ejson                  Extended and Extensable JSON library
    email                  Send email messages
    force-ssl              Require this application to use secure transport (HTTPS)
    handlebars             Simple semantic templating language
    htmljs                 Easy macros for generating DOM elements in Javascript
    http                   Make HTTP calls to remote servers
    insecure               Allow all database writes by default
    jquery                 Manipulate the DOM using CSS selectors
    jquery-history         pushState module from the jQuery project
    jquery-layout          Easily create arbitrary multicolumn layouts
    jquery-waypoints       Execute a function when the user scrolls past an element
    less                   The dynamic stylesheet language.
    madewith               Made With Meteor badge
    preserve-inputs        Automatically preserve all form fields with a unique id
    showdown               Markdown-to-HTML processor
    spiderable             Makes the application crawlable to web spiders.
    stylus                 Expressive, dynamic, robust CSS.
    underscore             Collection of small helper functions: _.map, _.each, ...