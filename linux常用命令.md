useradd 命令来创建一个新用户{
-d<登入目录>：指定用户登入时的启始目录；
-D：查看或变更预设值；
-g<群组>：指定用户所属的群组；
-m：自动建立用户的登入目录；
-M：不要自动建立用户的登入目录；
-s：指定用户登入后所使用的shell。
}
su 参数 用户名{
-c\<指令\> 或 --command=\<指令\>：执行完指定的指令后，即恢复原来的身份；
-l 或 --login：改变身份时，也同时变更工作目录，以及 HOME,SHELL,USER,logname。此外，也会变更 PATH 变量；
 -m,-p 或 --preserve-environment：变更身份时，不要变更环境变量；
-s\<shell\> 或 --shell=\<shell\>：指定要执行的 shell。
}
