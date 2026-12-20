# Java Agnet
{docsify-updated}

> https://www.baeldung.com/java-instrumentation?utm_source=chatgpt.com. 
> https://docs.oracle.com/en/java/javase/25/docs/api/java.instrument/java/lang/instrument/package-summary.html

该类提供了对 Java 编程语言代码进行插桩所需的服务。插桩是指向方法中添加字节码，以便收集供工具使用的数据。由于这些更改纯属附加性质，因此这些工具不会修改应用程序的状态或行为。此类无害工具的示例包括监控代理、分析器、覆盖率分析器和事件记录器。

获取 `Instrumentation` 接口实例有两种方式：
+ 当 JVM 以指定代理类的方式启动时。在这种情况下，会将一个 `Instrumentation` 实例传递给代理类的 `premain` 方法。
+ 当 JVM 提供了一种机制，可在 JVM 启动后某个时间点启动代理时。在这种情况下，会将一个 `Instrumentation` 实例传递给代理代码的 `agentmain` 方法。

一旦代理获取了 `Instrumentation` 实例，它就可以随时调用该实例上的方法。

## Agent Demo
一般而言，Java Agent 只是一个经过特殊处理的 JAR 文件。它利用 JVM 提供的 `Instrumentation` API 来修改已加载到 JVM 中的现有字节码。 

```
import java.lang.instrument.Instrumentation;
import java.util.logging.Logger;

class AgentDemo{
    private static final Logger LOGGER = Logger.getLogger(AgentDemo.class.getName());

    public static void premain(
            String agentArgs, Instrumentation inst) {
        LOGGER.info("[Agent] In premain method");
    }

    public static void agentmain(
            String agentArgs, Instrumentation inst) {
        LOGGER.info("[Agent] In agentmain method");
    }
}
```

创建 `src/main/resources/META-INF/MANIFEST.MF` 文件，内容为：
```
Agent-Class: cn.com.demo.AgentDemo
Can-Redefine-Classes: true
Can-Retransform-Classes: true
Premain-Class: cn.com.demo.AgentDemo
```

配置maven 打包配置使用上述 manifest 文件：
```
 <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-jar-plugin</artifactId>
        <configuration>
          <archive>
            <!-- 3. 可选：直接指定手写 manifest 文件（与上面二选一或补充） -->
            <manifestFile>${project.basedir}/src/main/resources/META-INF/MANIFEST.MF</manifestFile>
          </archive>
        </configuration>
      </plugin>
    </plugins>
  </build>
```

打包后，可以使用 `java -javaagent:agent.jar -jar target/demo-0.0.1-SNAPSHOT.jar` 启动应用，查看日志，会看到 `[Agent] In premain method` 的输出。

## 启动时加载 agent
```
Plain Text
    -agentlib:<库名>[=<选项>]
                  加载本机代理库 <库名>, 例如 -agentlib:jdwp
                  另请参阅 -agentlib:jdwp=help
    -agentpath:<路径名>[=<选项>]
                  按完整路径名加载本机代理库
    -javaagent:<jar 路径>[=<选项>]
                  加载 Java 编程语言代理, 请参阅 java.lang.instrument
```

## attach 到已经启动的 jvm
到目前为止，我们已经了解了CPU Profiler完整的工作原理，然而使用过JProfiler/Arthas的同学可能会有疑问，很多情况下可以直接对线上运行中的服务进行Profling，并不需要在Java进程的启动参数添加Agent参数，这是通过什么手段做到的？答案是Dynamic Attach。

总的来说，Dynamic Attach是HotSpot提供的一种特殊能力，它允许一个进程向另一个运行中的JVM进程发送一些命令并执行，命令并不限于加载Agent，还包括Dump内存、Dump线程等等。

使用上述 demo agent， 编写一个动态加载工具类：
```
public class AgentAttacher {

    public static void main(String[] args) throws IOException, AttachNotSupportedException {
        String pid = "5795";
        String arthasAgentPath = "/Users/coder_wang/Workspace/java-demo/java-agent/target/java-agent-1.0-SNAPSHOT.jar";
        VirtualMachine vm =
                VirtualMachine.attach(pid);
        try {
            vm.loadAgent(arthasAgentPath, "");
        } catch (AgentLoadException e) {
            throw new RuntimeException(e);
        } catch (AgentInitializationException e) {
            throw new RuntimeException(e);
        } finally {
            vm.detach();
        }

    }
}
```

执行这个程序后，会在指定 PID 的 jvm 进程中加载 agent，查看日志，会看到 `[Agent] In agentmain method` 的输出。
