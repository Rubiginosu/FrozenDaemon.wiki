## 核心配置文件介绍
与其他配置文件不同的是，FrozenGo采用Json格式来作为我们的配置文件格式。<br />
一个标准的配置文件应该像这样，这里以Nukkit核心为例
json本没有注释，但为了表示方便，请把#当成注释
```
{
	"Name": "ping",
	"Command": "/exec/jre64/bin/java -jar /exec/nukkit.jar", #开服指令
	"StartServerRegexp": "Done \\(.+s\\)!",                  #开服正则
	"NewPlayerJoinRegexp": "(\\w+)\\[.+\\] logged in",       #新成员加入正则
	"PlayExitRegexp": "(\\w+) left the game",                #成员退出正则
	"StoppedServerCommand": "stop",                          #服务器停止正则
	"Link": [                                                #需要Link/Mount的目录
		"/bin",
		"/lib",
		"/lib64"
	],
}
```
Name:名称,没啥用
Command 运行的指令，Daemon会为每个MC服务器准备一个虚拟环境，其环境目录结构可能如下
```
drwxr-xr-x  11    100000 root       1024 Aug 18 21:32 ./
drwxrwxr-x   3 axoford12 axoford12  4096 Aug 18 21:32 ../
drwxr-xr-x   2 root      root       4096 Aug 11 19:50 bin/
drwxr-xr-x  20    100000    100000  4180 Aug 18 18:32 dev/
drwxrwxr-x   3    100000    100000  4096 Aug 17 21:54 exec/
drwxr-xr-x  23 root      root       4096 Aug 10 22:34 lib/
drwxr-xr-x   2 root      root       4096 Aug 11 19:51 lib64/
drwx------   2 root      root      12288 Aug 18 21:32 lost+found/
dr-xr-xr-x 232    100000    100000     0 Aug 17 22:32 proc/
drwxrwxrwt   2 root      root         40 Aug 18 21:32 run/
dr-xr-xr-x  13    100000    100000     0 Aug 17 22:44 sys/
```
Daemon会检测并自动准备run/sys/dec/proc等特殊目录.<br />
请不要自行在配置文件中写上这些目录（出现Bug请自负）<br /
上述目录结构将会是服务器的运行根目录(嘿嘿，删到其他数据算我输～）<br />
服务器启动时，在此根目录下创建文件夹serverData.服务器的pwd将处于该文件夹中，运行身份是fg.json中指定的Uid