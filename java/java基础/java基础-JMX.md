# JMX
{docsify-updated}
> https://docs.oracle.com/en/java/javase/23/jmx/introduction-jmx-technology.html#GUID-594402DE-E4A7-40ED-8308-4E4DE0B06DAC. 
> https://docs.oracle.com/javase/tutorial/jmx/index.html

## 简介
Java 管理扩展（JMX）框架是在 Java 1.5 中引入的，自问世以来已得到 Java 开发人员的广泛认可。它为本地或远程管理 Java 应用程序提供了一个易于配置、可扩展、可靠和友好的基础架构。该框架引入了 MBeans 概念，用于实时管理应用程序。

JMX 核心组件：
+ MBeans(Managed Beans) ：向 JMX 代理注册的 MBeans，通过它们管理资源
+ JMX agent layer ：核心组件（MbeanServer），负责维护受管 MBeans 的注册表并提供访问它们的接口
+ Remote management layer ：通常是客户端工具，如 JConsole/VisualVm

使用 JMX 技术，一个或多个 Java 对象（称为托管 Bean 或 MBeans）可对给定资源进行检测。这些 MBean 注册在一个核心管理对象服务器（称为 MBean 服务器）中。MBean 服务器充当管理代理，可在大多数已启用 Java 编程语言的设备上运行。

JMX 规范定义了 JMX agent，可以用它来管理任何已正确配置为管理的资源。JMX 代理由 MBean 服务器和一组用于处理 MBean 的服务组成，其中 MBean 服务器用于注册 MBean。这样，JMX 代理就能直接控制资源，并将其提供给远程管理应用程序。

JMX 技术定义了标准 connector （称为 JMX connector），使您能够从远程管理应用程序访问 JMX 代理。使用不同协议的 JMX 连接器提供相同的管理界面。因此，无论使用何种通信协议，管理应用程序都能透明地管理资源。

## MBean
JMX 规范定义了五种 MBean 类型：
+ Standard MBeans
+ Dynamic MBeans
+ Open MBeans
+ Model MBeans
+ MXBeans

## 注册一个MBean的一般步骤
1. 定义MBean  

	在创建 MBean 时，我们必须遵守一种特殊的设计模式。模型 MBean 类必须实现一个接口，其名称如下："模型类名称+MBean"。
	```
		public interface HelloMBean {
			public void sayHello();
			public int add(int x, int y);
			public String getName();
			public int getCacheSize();
			public void setCacheSize(int size);
		}

		public class Hello implements HelloMBean {
			private final String name = "Reginald";
			private int cacheSize = DEFAULT_CACHE_SIZE;
			private static final int
			DEFAULT_CACHE_SIZE = 200;
			public void sayHello() {
				System.out.println("hello, world");
			}

			public int add(int x, int y) {
				return x + y;
			}

			public String getName() {
				return this.name;
			}

			public int getCacheSize() {
				return this.cacheSize;
			}

			public synchronized void setCacheSize(int size) {
				this.cacheSize = size;
				System.out.println("Cache size now " + this.cacheSize);
			}
		}
	```

2. 定义MBean的名字  
	使用 `ObjectName` - 向 `PlatformMbeanServer` 注册 Mbean 类实例；这是一个由两部分组成的字符串：
	+ domain：可以是任意字符串，但根据 MBean 命名约定，它应包含 Java 包名（避免命名冲突）
	+ key：用逗号分隔的 "key=value "对列表

	在本例中，我们将使用"com.baledung.tutorial:type=basic,name=game"。

3. 创建 MBeanServer 并注册MBean

```
try {
	ObjectName objectName = new ObjectName("com.baeldung.tutorial:type=basic,name=game");
	MBeanServer server = ManagementFactory.getPlatformMBeanServer();
	server.registerMBean(new Game(), objectName);
} catch (MalformedObjectNameException | InstanceAlreadyExistsException |
		MBeanRegistrationException | NotCompliantMBeanException e) {
	// handle exceptions
}
```

## JVM 与 JMX 的关系
```
启动 JVM
  |
  +-- JVM Management API
  |
  +-- Platform MBeanServer
  |      |
  |      +-- Memory MXBean
  |      +-- Thread MXBean
  |      +-- GC MXBean
  |
  +-- 本地 JMX 管理能力
  |
  +-- 远程 JMX
         |
         +-- 默认关闭
         +-- 需要启动参数开启
```

只要启动 JVM，通常就会有 JMX 的基础管理能力，但不代表远程 JMX 已经开启。即使你没有配置任何 JMX 参数，依然可以通过 Java 代码访问 JVM 管理信息：
```
import java.lang.management.ManagementFactory;
public class Main {
    public static void main(String[] args) {
        var mbeanServer =
                ManagementFactory.getPlatformMBeanServer();
        System.out.println(mbeanServer);
        var memoryMXBean =
                ManagementFactory.getMemoryMXBean();
        System.out.println(
                memoryMXBean.getHeapMemoryUsage()
        );
    }
}
```

使用 Jconsole/visualvm 等监控工具时，选择本地 Java 进程时，JConsole 可以通过本地 JVM 管理机制连接目标进程。一般情况下不需要指定 JMX 端口。但如果你希望远程连接，则需摇则需要启动时配置：
```
java \
  -Dcom.sun.management.jmxremote \
  -Dcom.sun.management.jmxremote.port=9010 \
  -Dcom.sun.management.jmxremote.rmi.port=9010 \
  -Djava.rmi.server.hostname=127.0.0.1 \
  -Dcom.sun.management.jmxremote.authenticate=false \
  -Dcom.sun.management.jmxremote.ssl=false \
  -jar app.jar
```

JConsole 连接本地 JVM，并不是直接读取目标 JVM 的内存，也不是通过操作系统提供的某个通用 JVM 管理协议直接连接。  
在 HotSpot/OpenJDK 中，JConsole 通常采用一条特殊的本地管理链路：
1. JConsole 找到目标 Java 进程。
2. 使用 Java Attach API 附加到目标 JVM。
3. 如果目标 JVM 尚未启动本地管理 Agent，则请求目标 JVM 加载它。
4. 目标 JVM 启动 JMX Management Agent，并创建本地 JMX Connector Server。
5. Agent 将本地连接地址写入一个特殊的本地文件。
6. JConsole 获取这个连接地址，建立 JMX 连接。
7. 最终还是通过标准 JMX API 访问 MBeanServer。

这个过程涉及三个重要技术：
- Attach API：允许一个 JVM 进程附加到另一个 JVM 进程。
- Local Management Agent：目标 JVM 中负责管理和连接的 Agent。
- Local JMX Connector：提供本地 JMX 通信的 Connector。

```
import com.sun.tools.attach.VirtualMachine;
import javax.management.ObjectName;
import javax.management.openmbean.CompositeData;
import javax.management.remote.JMXConnector;
import javax.management.remote.JMXConnectorFactory;
import javax.management.remote.JMXServiceURL;

public class LocalJmxClient {
    public static void main(String[] args) throws Exception {
        String pid = "74567";
        VirtualMachine vm =
                VirtualMachine.attach(pid);
        try {
            vm.startLocalManagementAgent();
            String address =
                    vm.getAgentProperties().getProperty(
                            "com.sun.management.jmxremote.localConnectorAddress"
                    );
            JMXServiceURL url =
                    new JMXServiceURL(address);

            JMXConnector connector =
                    JMXConnectorFactory.connect(url);

            var connection =
                    connector.getMBeanServerConnection();
            ObjectName memoryName =
                    new ObjectName("java.lang:type=Memory");

            var memory =
                    connection.getAttribute(
                            memoryName,
                            "HeapMemoryUsage"
                    );

            System.out.println(memory);
            CompositeData data = (CompositeData) memory;

            System.out.println("Used = " + data.get("used"));

            System.out.println("Max = " + data.get("max"));
            connector.close();
        } finally {
            vm.detach();
        }
    }
}
```