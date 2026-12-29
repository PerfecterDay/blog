# CDS
{docsify-updated}

> https://docs.oracle.com/en/java/javase/23/vm/class-data-sharing.html#GUID-7EAA3411-8CF0-4D19-BD05-DF5E1780AA91

本章介绍类数据共享（CDS）功能，该功能有助于减少 Java 应用程序的启动时间和内存占用。
## 类数据共享（Class Data Sharing）

类数据共享（CDS）功能有助于减少多个 Java 虚拟机（JVM）之间的启动时间和内存占用。

从 JDK 12 开始，Oracle JDK 二进制发行包中预先打包了一个默认 CDS 归档文件。默认 CDS 归档文件是在构建 JDK 时通过运行以下命令创建的：

```
jcmd <pid or AppName> VM.cds <subcommand> <filename>
```

其中：
- `<subcommand>` 必须是 `static_dump` 或 `dynamic_dump`
- `<filename>` 是可选参数。如果未指定，则使用以下默认文件名：
  - 静态转储文件：`java_pid<number>_static.jsa`
  - 动态转储文件：`java_pid<number>_dynamic.jsa`，其中 `<number>` 是进程 ID

默认 CDS 归档文件位于以下位置：
- 在 Linux 和 macOS 平台上，共享归档文件存储于 `/lib/[arch]/server/classes.jsa`
- 在 Windows 平台上，共享归档文件存储于 `/bin/server/classes.jsa`

```
ls -lh /Users/demo/.local/share/mise/installs/java/zulu-21.52.203.0/lib/server/
total 93504
-r--r--r--@ 1 demo  staff    14M Aug  4 11:10 classes.jsa
-r--r--r--@ 1 demo  staff    14M Aug  4 11:10 classes_nocoops.jsa
-rw-r--r--@ 1 demo  staff    69K Aug 14 14:09 libjsig.dylib
-rw-r--r--@ 1 demo  staff    17M Aug 14 14:09 libjvm.dylib
```

默认情况下，运行时会启用默认 CDS 归档文件。指定 `-Xshare:off` 可禁用默认共享归档文件。请参阅[重新生成共享归档文件](https://docs.oracle.com/en/java/javase/23/vm/class-data-sharing.html#GUID-0260F857-A70E-4399-A1DF-A5766BE33285 "You can regenerate the shared archive for all supported platforms.")，以创建自定义共享归档文件。创建和使用自定义共享归档文件时，转储阶段和运行阶段应使用相同的 Java 堆大小。

JVM 启动时，共享归档文件会通过内存映射的方式加载，使多个 JVM 进程能够共享这些类的只读 JVM 元数据。由于访问共享归档文件比加载类更快，因此可以缩短启动时间。

类数据共享支持 ZGC、G1、Serial 和 Parallel 垃圾收集器。共享 Java 堆对象功能（属于类数据共享的一部分）仅在非 Windows 的 64 位平台上支持 G1 垃圾收集器。

在 Java SE 中引入 CDS 的主要目的是缩短启动时间。应用程序相对于其使用的核心类越小，启动时间节省的比例就越大。

通过以下两种方式降低了新 JVM 实例的内存占用成本：
1. 同一主机上的共享归档文件部分内容以只读方式映射，并由多个 JVM 进程共享。否则，这些数据需要在每个 JVM 实例中重复存储，从而增加应用程序的启动时间。
2. 共享归档文件以 Java Hotspot VM 使用的形式存储类数据。这样就不需要再占用原本用于访问运行时模块映像中原始类信息的内存。这些内存节省使同一系统能够并发运行更多应用程序。在 Windows 应用程序中，使用各种工具测量进程内存占用时，可能会发现内存占用似乎有所增加，因为更多页面被映射到进程的地址空间中。但这一增长会被 Windows 内部用于保存运行时模块映像部分内容所需内存的减少所抵消。降低内存占用仍然是一个重要目标。

### 应用程序类数据共享（Application Class-Data Sharing）
为了进一步缩短启动时间并降低内存占用，引入了应用程序类数据共享（AppCDS），它扩展了 CDS，使其能够包含应用程序类路径中的指定类。

该功能允许将应用程序类放入共享归档文件中。不同 Java 进程之间可以共享公共类元数据。AppCDS 允许内置系统类加载器、内置平台类加载器以及自定义类加载器加载归档的类。当多个 JVM 共享同一个归档文件时，可以节省内存并改善整体系统响应时间。

请参阅 Java 开发工具包工具规范中的[应用程序类数据共享](https://docs.oracle.com/en/java/javase/23/docs/specs/man/java.html#application-class-data-sharing)。

### 动态 CDS 归档文件
动态 CDS 归档扩展了应用程序类数据共享（AppCDS），允许在 Java 应用程序退出时动态归档类。

它简化了 AppCDS 的使用，无需再通过试运行来为每个应用程序创建类列表。归档的类包括所有已加载的应用程序类，以及默认 CDS 归档文件中尚未包含的库类。

要创建动态 CDS 归档文件，请使用 `-XX:+RecordDynamicDumpInfo` 参数启动 Java 应用程序；不要同时使用此参数和 `-XX:ArchiveClassesAtExit`。

请参阅 Java 开发工具包工具规范中的[使用 CDS 归档文件](https://docs.oracle.com/en/java/javase/23/docs/specs/man/java.html#using-cds-archives)。

## 重新生成共享归档文件
你可以为所有受支持的平台重新生成共享归档文件。

JDK 安装时附带的默认类列表仅包含少量核心库类。你可能希望将其他类加入共享归档文件。若要以默认 CDS 归档文件为基础创建动态 CDS 归档文件，请使用以下命令启动 Java 应用程序：

`-XX:+RecordDynamicDumpInfo`

每个应用程序都会在默认系统归档文件之上生成一个单独的动态归档文件。你可以将动态归档文件的名称作为参数传递给以下命令：

`jcmd <pid or AppName> VM.cds dynamic_dump <filename>`

如果未指定文件名，则会生成默认文件名 `java_pid<number>_dynamic.jsa`，其中 `<number>` 是进程 ID。

要重新生成归档文件，请以管理员身份登录。在联网环境中，请登录到与 Java SE 安装具有相同体系结构的计算机。确保你拥有向安装目录写入文件的权限。

若要使用用户自定义的类列表重新生成共享归档文件，请输入以下命令：

`jcmd <pid or AppName> VM.cds <subcommand> <filename>`

生成归档文件时会打印诊断信息。

## 手动控制类数据共享
类数据共享默认启用。你可以手动启用或禁用此功能。

可使用以下命令行选项进行诊断和调试。

+ `-Xshare:off` ：禁用类数据共享。
+ `-Xshare:on` ：启用类数据共享。如果无法启用类数据共享，则打印错误消息并退出。

## 注意
+ `-Xshare:on` ：仅用于测试。若 CDS 归档文件无法使用（例如，某些 VM 参数发生变化，或使用了不同的 JDK），该选项可能导致 VM 在启动期间意外退出。此选项不应在生产环境中使用。
+ `-Xshare:auto`：默认启用类数据共享。只要条件允许，就启用类数据共享。

## 自动生成 CDS 归档文件
你可以使用 `-XX:+AutoCreateSharedArchive` 命令自动创建动态 CDS 归档文件。例如：

```
java -XX:+AutoCreateSharedArchive -XX:SharedArchiveFile=app.jsa -cp app.jar
    App
```

如果指定的归档文件不存在，或者该文件由不同版本的 JDK 生成，则会创建该归档文件。

请参阅 Java 开发工具包工具规范中的[使用 -XX:+AutoCreateSharedArchive 创建动态 CDS 归档文件](https://docs.oracle.com/en/java/javase/23/docs/specs/man/java.html#creating-dynamic-cds-archive-file-with--xxautocreatesharedarchive)。

## 分析CSS数据
```
java -Xlog:cds=debug -version
java -Xlog:cds*=trace -version
```