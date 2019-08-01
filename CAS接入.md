### 这里提供一些说明：
项目是支持cas登陆的,默认禁用了，可以通过如下方式开启:  
* 1,Main类里面去掉exclude = org.springframework.boot.autoconfigure.security.SecurityAutoConfiguration.class
* 2,WebSecurityConfig的头部注释去掉
* 3,application.properties里面的cas.url.prefix属性指定为正确的公司内部cas地址
* 4,重新部署服务
