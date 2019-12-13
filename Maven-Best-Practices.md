## Maven是什么
Maven是一个项目管理工具，它包含了一个项目对象模型 (Project Object Model)，一组标准集合，一个项目生命周期(Project Lifecycle)，一个依赖管理系统(Dependency Management System)，和用来运行定义在生命周期阶段(phase)中插件(plugin)目标(goal)的逻辑。Maven本身的东西比较简单，主要是解析XML，主要功能是通过插件来实现的。

* 项目对象模型  
Maven项目，依赖，构建配置，以及构件：所有这些都是要建模和表述的对象。这些对象通过pom.xml描述。
* 标准集合  
Maven的设计坚持“约定优于配置”的原则，提供了很多默认的配置和插件间默认的协同逻辑，使用者只需要很少的配置即可。有些人会觉得这不如Ant灵活，可是Maven的提供的标准化却是高效的，通用的，当然也可以修改默认配置，可是不建议这样做。
* 项目生命周期  
默认（default）的生命周期包括以下阶段：验证、编译、测试、打包、验证、安装、部署
* 依赖管理系统  
这个应该就是大家最熟知的部分了，你不再需要面对一大堆jar感到头大，依赖冲突，无用依赖等问题也能够得到有效的防止和解决。

## Maven最佳实践
### 管理依赖
* 把groupId相同，artifactId不同的依赖放到一起，并配置版本号变量，甚至是单独配置到1个pom.xml；
* 在父模块中使用dependencyManagement配置依赖，在子模块中配置dependency；
* 所有的依赖都要指定版本；
* 所有依赖放在parent的DependencyManagement中统一配置，但是不要指定scope。
* 最小化对snapshot版本的依赖；
* 发布的制品不可依赖任何的snapshot。
* 定义snapshot仓库的更新策略<updatePolicy>daily</updatePolicy>；
* 谨慎使用多模块项目；
* 多模块项目的划分应从业务角度来考虑；
* 指定plugin的版本；
### 构建
* 优先使用默认目录结构
```
src/main/java         源代码
src/main/resources    资源文件
src/test/java         测试代码
src/test/resources    测试资源
```
* 不要上传中间制品到gitlab
```
.project
.classpath
.settings
.wtpmodules
target
.iml
...
```
* 不必每次构建都要clean，强烈建议在push前一定要加上clean；
* 定义尽可能少的<repository>，并依优先级排列；
* 如果对构建使用的缓存jar包很敏感，指定项目的特别路径：Dmaven.repo.local=xxxx；
* 在settings.xml中定义<interactiveMode>false</interactiveMode>，或者在命令行中添加-B参数，可以有效减少日志输出。

## 其它项
* 变量定义可读性强，例如spring.version, jdk.version；
* 适当的注释让pom更可读；
* 利用profile降低命令的复杂度；
```
<profiles>
    <profile>
        <id>quick</id>
        <properties>
            <maven.test.skip>true</maven.test.skip>
        </properties>
    </profile>
    <profile>
        <id>debug</id>
        <!-- TODO: Include debug symbols in compilation -->
        <!-- TODO: Skip JavaScript and CSS minification -->
    </profile>
</profiles>
```
```
mvn install -Pquick -Pdebug
```
