# 类加载器
  3种类加载器：启动类加载器-->扩展类加载器-->系统（应用）类加载器。
  启动类加载器：BootStrap ClassLoader，顶层加载器，负责加载核心类库，即环境变量下%JRE_HOME%\lib的类。
  扩展类加载器：Extention ClassLoader,负责加载环境变量下%JRE_HOME%\lib\ext的类。
  应用类加载器：负责加载系统类路径java -classpath或-D java.class.path 指定路径下的类，也就是我们常用的classpath路径。一般情况下该类加载是程序中默认的类加载器，通过ClassLoader.getSystemClassLoader()方法可以获取到该类加载。
# 双亲委派