1. 更改内存限制，打开php.ini文件，memory_limit = 128M;//将128M改成了256M或者更大
2. 更改运行时间限制，打开php.ini文件，max_execution_time = 3000 //改为3000或者更大
3.IIS -> FastCGI 设置-> 双击"php-cgi.exe" ->"活动超时" ，根据需求将这个值提高。
原文出自：www.hangge.com  转载请保留原文链接：http://www.hangge.com/blog/cache/detail_1369.html