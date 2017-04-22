OutOfMemoryError
内存泄漏--->内存溢出
线程死锁
锁争用（Lock Contention）
java进程消耗cpu过高

重启服务器
调大内存


JDK(VisualVM、jConsole)
jps（JVM中运行的进程的状态信息）
jstack(JVM进程内线程堆栈信息)
jmap - jhat(分析堆内存使用情况)jmap导出dump文件，可以用jhat分析；也可以用MAT,VisualVM等工具查看
jstat（JVM统计监测工具）