前端服务迁移到容器，需要解决的核心问题是在不同的环境下指向不同的后端服务。前端的实现框架可能是Angular, React, Vue。迁移的方法稍有不同，总体的策略是一样的。
## 使用反向代理
## 每环境一镜像
## 配置剥离
类似于后端的服务架构，将配置项从JS中抽取出来，单独写入配置文件。然后在index.html的head中加入配置文件。改造前端应用，读取配置信息，做为全局变量。  

参考：  
Angular: https://jvandemo.com/how-to-use-environment-variables-to-configure-your-angular-application-without-a-rebuild/  
React: https://www.npmjs.com/package/react-runtime-config   
       https://github.com/contiamo/react-runtime-config  
Vue: https://dev.to/djdany01/how-to-use-dynamic-environment-variables-in-vuejs-4l3e