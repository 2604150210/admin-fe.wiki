 app.js:2801 Warning: Please use `require("history").createBrowserHistory` instead of `require("history/createBrowserHistory")`. Support for the latter will be removed in the next major release.
app.js:2801 Warning: Please use `require("history").createHashHistory` instead of `require("history/createHashHistory")`. Support for the latter will be removed in the next major release.

解决方法：这个报错的含义是不要再使用require("history/createBrowserHistory")这种写法了，后期版本可能会淘汰这种写法，推荐换成require("history").createBrowserHistory这种写法。那我们要怎么替换呢，嘿嘿，直接使用编辑器里面自带的replace就好啦，我用的是sublime，在项目的根目录右击，点击Find&Replace，然后填入需要替换的串和目标串，可以发现这个代码的位置是在node_modules/react-router-dom/BrowserRouter.js。同理替换掉require("history/createHashHistory")为require("history").createHashHistory。
注意：搜索的时候注意引号，浏览器中控制台报错可能是用的双引号写法，而代码中用的是单引号，这会导致搜索不到，所以搜索时两种引号都尝试一下。

此外还要修改的地方有：
1. 在node_modules/react-router-dom/es/BrowserRouter.js文件中
```
查找1： -> import createHistory from 'history/createBrowserHistory';
替换1： -> import { createBrowserHistory } from 'history';

查找2： -> createHistory(_this.props)
替换2： -> createBrowserHistory(_this.props)
```

2. 在node_modules/react-router-dom/es/HashRouter.js文件中
```
查找1： -> import createHistory from 'history/createHashHistory';
替换1： -> import { createHashHistory } from 'history';

查找2： -> createHistory(_this.props)
替换2： -> createHashHistory(_this.props)
```