# BaiduCloudPanLinkCatcher

一个用 PHP 写的命令行小工具。输入关键词，从搜索结果和后续页面里找百度网盘分享链接，最后把匹配到的内容打印出来。

它只处理页面里的文字，不会下载网盘文件。后来用 Go 又写了一版并发的，见 [KaedeCrawler](https://github.com/YxMingY/KaedeCrawler)。

## 先试试解析器

如果只想知道程序能认出什么样的链接，可以在仓库根目录跑下面的例子。它把一段虚构的页面文字直接交给解析器，不发网络请求。

```sh
php -r '
require "URLManager.php";
require "Parser.php";
$queue = new yxmingy\crawler\URLManager();
$parser = new yxmingy\crawler\Parser($queue);
$parser->parse("示例 pan.baidu.com/s/demo123 ");
$parser->print();
'
```

输出的数组中应当能看到包含 `pan.baidu.com/s/demo123` 的条目。匹配由正则表达式完成，结果可能带着附近的标点、空白或说明文字。

## 从关键词到结果

| 环节 | 代码里做了什么 |
| --- | --- |
| [init.php](init.php) | 读入一行关键词，空行直接结束 |
| [Scheduler.php](Scheduler.php) | 给关键词加上「百度云」，请求搜索页，然后逐个处理待访问地址 |
| [Parser.php](Parser.php) | 把普通链接交给队列，另存匹配到的网盘链接 |
| [URLManager.php](URLManager.php) | 记录待访问和已访问的 URL，优先取出最近加入的地址 |

原来的联网入口是 `php init.php`，需要 PHP CLI、HTTPS 支持和启用 URL 读取。代码使用了 PHP 7.1 引入的可空类型。

这个版本依赖当时的网页结构，页面变化后可能没有结果。程序会跟随页面里的链接，未设置总页数上限。建议优先用上面的离线示例，只在获准的范围内做联网实验。

[GPL-3.0 许可文本](LICENSE)
