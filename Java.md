# 1. 动态代理
```
package service;

public class CarService {
    public void save(String car){
        System.out.println("save car "+car);
    }
}
```

```
package app;

import java.lang.reflect.Method;

import net.sf.cglib.proxy.Enhancer;
import net.sf.cglib.proxy.InvocationHandler;
import service.CarService;

public class TestCarService {
    public static void main(String[] args) {
        //1创建目标对象
        final CarService carService=new CarService();
        //2创建代理对象
        //2.1创建增强器对象
        Enhancer e=new Enhancer();
        //2.2设置增强器的类加载器
        e.setClassLoader(carService.getClass().getClassLoader());
        //2.3设置代理对象父类类型
        e.setSuperclass(carService.getClass());
        //2.4设置回调函数
        e.setCallback(new InvocationHandler() {
            
            @Override
            public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
                System.out.println("开始事务。。。");
                Object obj = method.invoke(carService, args);
                System.out.println("结束事务。。。");
                return obj;
            }
        });
        //2.5创建代理对象
        CarService proxy =(CarService) e.create();
        //3.执行代理对象业务
        proxy.save("保时捷");
        
    }
}

```
### 参考
- [java动态代理实现与原理详细分析](https://www.cnblogs.com/gonjan-blog/p/6685611.html)
- [JAVA动态代理和方法拦截（使用CGLib实现AOP、方法拦截、委托）](https://www.cnblogs.com/starcrm/p/5885181.html)
- [CGLib动态代理](https://www.cnblogs.com/wyq1995/p/10945034.html)