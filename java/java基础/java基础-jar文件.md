# Java应用程序的打包
{docsify-updated}

> https://docs.oracle.com/en/java/javase/23/docs/specs/jar/jar.html

在将应用程序进行打包时，使用者一定希望仅提供给其一个单独的文件，而不是一个含有大量类文件的目录，Java归档（JAR）文件就是为此目的而设计的。一个JAR文件既可以包含类文件，也可以包含诸如图像和声音这些其他类型的文件。此外，JAR文件是压缩的，它使用了大家熟悉的ZIP压缩格式。

## jar 命令详解
jar 是 JDK 自带的工具，依赖于 JDK 的 tools.jar 包。
+ -c  创建新档案
+ -t  列出档案目录
+ -x  从档案中提取指定的 (或所有) 文件
+ -u  更新现有档案
+ -v  在标准输出中生成详细输出
+ -f  指定档案文件名
+ -m  包含指定清单文件中的清单信息
+ -n  创建新档案后执行 Pack200 规范化
+ -e  为捆绑到可执行 jar 文件的独立应用程序指定应用程序入口点
+ -0  仅存储; 不使用任何 ZIP 压缩
+ -P  保留文件名中的前导 '/' (绝对路径) 和 ".." (父目录) 组件
+ -M  不创建条目的清单文件
+ -i  为指定的 jar 文件生成索引信息
+ -C  更改为指定的目录并包含以下文件
示例：
1. jar -cf test.jar test: 将test路径下的全部内容打包成 test.jar
2. jar -cvf test.jar test: 同上，但是会显示打包过程
3. jar -cvfM test.jar test: 同上，不生成清单文件
4. jar -cvfm test.jar manifest.mf test: 同上，使用指定的清单文件
5. jar tvf test.jar: 查看指定 jar 的文件列表的详细信息
6. jar -xvf test.jar: 解压缩指定 jar 文件

## 清单文件
除了类文件、图像和其他资源外，每个JAR文件还包含一个用于描述归档特征的清单文件（manifest）。
清单文件被命名为MANIFEST.MF，它位于JAR文件的一个特殊META-INF子目录中。最小的符合标准的清单文件是很简单的：
    Manifest-Version: 1.0

复杂的清单文件可能包含更多条目。这些清单条目被分成多个节。第一节被称为**主节（main section）**。它作用于整个JAR文件。随后的条目用来指定已命名条目的属性，这些已命名的条目可以是某个文件、包或者URL。它们都必须起始于名为Name的条目。节与节之间用空行分开。例如：
```
Manifest-Version: 1.0
Built-By: BaIcy
Created-By: Apache Maven 3.8.1
Build-Jdk: 1.8.0_292
其它描述这个归档文件的行

Name:Wowo.class
描述这个文件的行
Name:com/mycompany/mypkg
描述这个包的行

Main-Class:com.mycompany.mypkg.MainClass
```

要想编辑清单文件，需要将希望添加到清单文件中的行放到文本文件中，然后运行：
`jar cfm JarFileName ManifestFileName`

要想更新一个已有的JAR文件的清单，则需要将增加的部分放置到一个文本文件中，然后执行下列命令：
`jar ufm MyArchive.jar manifest-addition.mf`

## 可执行jar
可以使用jar命令中的e选项指定程序的入口点，即通常需要在调用java程序加载器时指定的类：
`java cvfe MyArchive.jar com.mycompany.mypkg.MainClass files to add`
或者，可以在清单文件中指定应用程序的主类，包括以下形式的语句：
`Main-Class:com.mycompany.mypkg.MainClass`

不论哪一种方法，用户可以简单地通过下面命令来启动应用程序： `java -jar MyArchive.jar`。
否则，如果打包时没有指定主类，运行上述命令会报错：`java_in_action-1.0-SNAPSHOT.jar中没有主清单属性`

## 资源文件
类加载器知道如何搜索类文件，直到在类路径、存档文件或web服务器上找到为止。利用资源机制，对于非类文件也可以同样方便地进行操作。下面是必要的步骤：
1. 获得具有资源的Class对象，例如，AboutPanel.class。
2. 如果资源是一个图像或声音文件，那么就需要调用 getResource（filename）获得作为URL的资源位置，然后利用getImage或getAudioClip方法进行读取。
3. 与图像或声音文件不同，其他资源可以使用getResourceAsStream方法读取文件中的数据。  
重点在于类加载器可以记住如何定位类，然后在同一位置查找关联的资源。例如，要想利用about.gif图像文件制作图标，可以使用下列代码：
```
URL url = ResourcsTest.class.getResource("about.gif");
Image img = new ImageIcon(url).getImage();
```
这段代码的含义是“在找到ResourceTest类的地方查找about.gif文件”。  
除了可以将资源文件与类文件放在同一个目录中外，还可以将它放在子目录中。可以使用下面所示的层级资源名：
+ 相对路径资源名，它会被解释为相对于加载这个资源的类所在的包： `data/text/about.txt`
+ 绝对路径资源名，它的定位方式与类在包中的定位方式一样，在 classpath 下的路径名下查找： `/java/title.txt`


## Multi-Release JAR
使用场景：你写了一个工具 jar 包，其中有一个 `Hello` 类，你希望在不同的 JDK 下使用不同的 JDK API 来实现某个功能。  
核心问题只有一个：
在不同 JDK 版本下，用“同一个 class 名”，提供“不同实现”。 JVM 自动选择, 对使用者完全透明。

## 介绍

JAR 文件是一种基于流行的 ZIP 文件格式的文件格式，用于将多个文件聚合到一个文件中。JAR 文件本质上是一个包含可选 META-INF 目录的 ZIP 文件。JAR 文件可以通过命令行 jar 工具创建，也可以使用其他方法创建。 [`java.util.jar`](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/jar/package-summary.html) Java 平台中的 API。JAR 文件的名称没有限制，它可以是特定平台上任何合法的文件名。

## 模块化 JAR 文件
模块化 JAR 文件是指包含模块描述符的 JAR 文件。 `module-info.class`位于顶层目录（或根目录）中。模块描述符是模块声明的二进制形式。（请参阅关于 [多版本 JAR 文件](#多版本JAR文件) 进一步细化模块化 JAR 文件的定义。）

部署在模块路径（而非类路径）上的模块化 JAR 文件是一个*显式*模块。依赖项和服务提供者在模块描述符中声明。如果将模块化 JAR 文件部署在类路径上，则其行为与非模块化 JAR 文件相同。

部署在模块路径上的非模块化 JAR 文件是*自动模块*。如果 JAR 文件具有 main 属性。 `Automatic-Module-Name` （参见）则该属性的值是模块名称；否则，模块名称源自 JAR 文件名，如 中所述。 [`ModuleFinder.of(Path...)`](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/lang/module/ModuleFinder.html#automatic-modules)。

## 多版本JAR文件

多版本 JAR 文件允许单个 JAR 文件支持多个 Java 平台主版本。例如，一个多版本 JAR 文件可以同时依赖于 Java 8 和 Java 9 这两个平台主版本，其中一些类文件依赖于 Java 8 中的 API，而另一些类文件则依赖于 Java 9 中的 API。这使得库和框架开发者能够将特定 Java 平台主版本中的 API 使用与所有用户必须迁移到该主版本的要求解耦。库和框架开发者可以逐步迁移并支持新的 Java 特性，同时仍然支持旧特性。

多版本 JAR 文件由主属性标识：

```
Multi-Release: true
```

在主要部分中声明 [JAR清单](#jar-manifest)。

依赖于 Java 平台版本 9 或更高版本的类和资源文件可以位于*版本化目录*下，而不是位于顶级（或根）目录下。版本化目录位于…… [META-INF 目录](#the-meta-inf-directory) 其形式如下：

```
META-INF/versions/N
```

其中 N 是 Java 平台版本主版本号的字符串表示形式。具体来说， `N` 必须符合规范：

| *N:* | *`{1-9}` `{0-9}`** |
| --- | --- |

任何版本化的目录，其值为 `N` 小于 `9` 被忽略，就像字符串表示形式一样。 `N` 不符合上述规范。

版本控制目录下的类文件，版本号为 `N` 例如，在多版本 JAR 中，类文件版本必须小于或等于与该 JAR 关联的类文件版本。 `N`Java 平台版本的主要版本。如果类文件中的类是公共的或受保护的，则该类必须*优先于*位于顶级目录下具有相同完全限定名称和访问修饰符的类。逻辑上，这同样适用于版本低于某个特定版本的目录下的类文件中的类（如果存在）。 `N`。

如果将多版本 JAR 文件部署到类路径或模块路径上（作为自动模块或显式模块），则需要进行相应的配置。 [多版本模块](#modular-multi-release-jar-files)）主要版本 `N` 如果是 Java 平台发布运行时环境，那么从该 JAR 文件加载类的类加载器将首先在以下位置搜索类文件： `N`首先是版本控制目录，然后是之前的版本控制目录（如果存在），按降序排列，直到主版本号较低的目录。 `9`最后，位于顶层目录下。

多版本 JAR 文件中类导出的公共 API 必须在各个版本之间*完全*一致，因此，至少在版本化目录下的类文件中，版本化的公共或受保护类必须优先于顶层目录下的类文件中的类。使用诸如此类的工具来执行广泛的 API 验证检查既困难又成本高昂。 `jar` 该工具无需执行广泛的验证，Java 运行时也无需执行任何验证。未来版本的规范可能会放宽相同的 API 限制，以支持谨慎的演进。

资源 `META-INF` 目录不能进行版本控制（例如用于服务配置）。

可以对多版本 JAR 文件进行签名。

Java 运行时的引导类加载器不支持多版本 JAR 文件。如果将多版本 JAR 文件附加到引导类路径（使用 `--multirelease-jar` 参数），则会导致 Java 运行时的引导类加载器无法正常工作。 `-Xbootclasspath/a` 如果选择此选项，则 JAR 文件将被视为普通的 JAR 文件。

### 模块化多版本 JAR 文件

模块化多版本 JAR 文件是一种包含模块描述符的多版本 JAR 文件。 `module-info.class`在顶级目录中（例如，对于一个 [模块化的](#modular-jar-files) JAR 文件），或者直接放在版本化的目录中。

未导出包（未在模块描述符中声明为导出）中的公共类或受保护类不必凌驾于具有相同完全限定名称和访问修饰符的类之上，即使该类的类文件位于顶层目录下。

模块描述符通常与其他类或资源文件一样受到同等对待。模块描述符可以存在于版本控制区域内，但不能存在于顶级目录下。例如，这确保了只有 Java 8 版本控制的类才能存在于顶级目录下，而 Java 9 版本控制的类（包括模块描述符，或者可能仅包括模块描述符）可以存在于其他目录下。 `9` 版本化目录。

任何版本化的模块描述符，如果其版本高于较低级别的模块描述符，或者位于顶层， `M` 比如说，必须与……完全相同 `M`但有两个例外：

1. 主导版本描述符可以有不同的非`transitive` `requires` 条款 `java.*` 和 `jdk.*` 模块；以及
2. 主导版本描述符可以有不同的 `uses` 即使是服务类型在外部定义的条款 `java.*` 和 `jdk.*` 模块。

工具，例如 `jar` 该工具应该对版本化的模块描述符进行此类验证，但不需要 Java 运行时来执行任何验证。

## META-INF 目录

META-INF 目录中的以下文件/目录会被 Java 平台识别和解释，以配置应用程序、类加载器和服务：

- `MANIFEST.MF`

用于定义软件包相关数据的清单文件。

- `x.SF`

JAR文件的签名文件。“x”代表基本文件名。

- `x.DSA`， `x.RSA`， 或者 `x.EC`

与签名文件具有相同基本文件名的签名文件关联的签名块文件。该文件以 PKCS #7 结构存储相应签名文件的数字签名。

- `services/`

此目录存储所有服务提供程序配置文件，这些配置文件适用于部署在类路径上的 JAR 文件或部署在模块路径上作为自动模块的 JAR 文件。请参阅规范。 [服务提供商发展](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/util/ServiceLoader.html#developing-service-providers) 更多详情请见下文。

- `versions/`

该目录下包含版本化的类文件和资源文件。 [多版本发布](#multi-release-jar-files) JAR文件。

## 名称-值对和节

在详细介绍各个配置文件内容之前，需要先定义一些格式约定。大多数情况下，清单文件和签名文件中的信息都以所谓的“名称:值”对的形式表示，这种形式遵循 RFC822 标准。我们也称这些对为头部或属性。

一组名称-值对称为一个“节”。节之间用空行分隔。

任何形式的二进制数据都以 Base64 编码表示。当二进制数据行长度超过 72 字节时，需要使用续行符。二进制数据的示例包括摘要和签名。

实现应支持最大 65535 字节的头部值。

本文档中的所有规范均采用相同的语法，其中终结符以等宽字体显示，非终结符以斜体字显示。

### 规格：

| *section:* | *\*header +newline* |
| --- | --- |
| *非空部分：* | *+标题 +换行符* |
| *换行符:* | `CR LF \| LF \| CR` （*未紧随其后*） `LF`）|
| *标题：* | *名称* `:` *价值* |
| *名称:* | *字母数字\*标题字符* |
| *值:* | 空格 \* *其他字符 换行符 \*续行符* |
| *续行:* | 空格 *\*其他字符换行符* |
| *alphanum:* | {`A-Z`} \| {`a-z`} \| {`0-9`} |
| *headerchar:* | *alphanum* \| `-` \| `_` |
| *其他字符：* | *除以下任何UTF-8字符外* `NUL, CR` *和* `LF` |

- 注意：为防止直接通过电子邮件发送的文件损坏，邮件头不会以“From”四个字母开头。

上述规范中定义的非终端符号将在以下规范中引用。

## JAR清单

### 概述

JAR 文件清单由一个主节和一系列用于存放各个 JAR 文件条目的子节组成，每个子节之间用换行符分隔。主节和各个子节都遵循上述的节语法，并且各自有其特定的限制和规则。

- 主部分包含有关 JAR 文件本身以及应用程序的安全性和配置信息。它还定义了适用于每个清单条目的主要属性。此部分中的任何属性名称都不能等于“`Name`本节以空行结束。
- 各个部分定义了此 JAR 文件中包含的包或文件的各种属性。并非 JAR 文件中的所有文件都需要在清单中列出，但所有需要签名的文件都必须列出。清单文件本身无需列出。每个部分都必须以名为“`Name`“，并且该值必须是文件的相对路径，或者引用存档外部数据的绝对 URL。
- 如果同一个文件条目有多个单独的部分，则这些部分中的属性会被合并。如果某个属性在不同的部分中有不同的值，则采用最后一个值。
- 无法识别的属性将被忽略。此类属性可能包含应用程序使用的特定于实现的信息。

### 清单规范：

| *清单文件：* | *主节换行符 \*单个节* |
| --- | --- |
| *主节：* | *版本信息换行符 \*主属性* |
| *版本信息：* | `Manifest-Version :` 版本号 |
| *版本号:* | *数字+{*`.`*digit+}\** |
| *主属性:* | *（任何合法的主属性）换行符* |
| *个人部分：* | `Name :` *值* *换行符 \*每个条目属性* |
| *perentry-attribute:* | *(任何合法的 perentry 属性) 换行符* |
| *换行符:* | `CR LF \| LF \| CR` （*未紧随其后*） `LF`）|
| *数字:* | `{0-9}` |

在上述规范中，可以出现在主章节中的属性称为主属性，而可以出现在各个章节中的属性称为条目属性。某些属性可以同时出现在主章节和各个章节中，在这种情况下，条目属性的值会覆盖指定条目的主属性值。这两种属性的定义如下。

### 主要属性

主要属性是指清单文件主要部分中包含的属性。它们分为以下几类：

- 一般主要属性
	- Manifest-Version：定义清单文件的版本。该值是一个合法的版本号，如上述规范中所述。
	- Created-By：定义生成此清单文件的 Java 实现的版本和供应商。此属性由以下方式生成： `jar` 工具。
	- Signature-Version：定义 jar 文件的签名版本。该值应为有效的版本号字符串。
	- 类路径：此属性的值指定应用程序所需库的相对 URL。URL 之间用一个或多个空格分隔。应用程序类加载器使用此属性的值来构建其内部搜索路径。请参阅 [类路径属性](#class-path-attribute) 详情请见相关章节。
	- Automatic-Module-Name：定义此 JAR 文件作为自动模块部署到模块路径时使用的模块名称。更多详情请参阅规范。 [`automatic modules`](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/lang/module/ModuleFinder.html#automatic-modules)。
	- 多版本发布：此属性定义此 JAR 文件是否为多版本发布。 [多版本发布](#modular-multi-release-jar-files) JAR 文件。如果值为“true”（忽略大小写），则 Java 运行时和工具会将该 JAR 文件作为多版本 JAR 文件进行处理。否则，如果值为除“true”以外的任何值，则忽略此属性。
- 为独立应用程序定义的属性：这些属性由打包到可执行 jar 文件中的独立应用程序使用，这些 jar 文件可以通过运行“`java -jar x.jar`“。”
	- 主类：此属性的值是启动器在启动时加载的主应用程序类的类名。该值*不能*包含 `.class` 在类名后附加扩展名。
	- Launcher-Agent-Class：如果存在此属性，则其值为在应用程序主方法调用之前启动的*Java代理*的类名。此属性可用于Java代理与应用程序打包在同一个可执行JAR文件中的情况。代理类定义了一个公共静态方法名。 `agentmain` 以以下两种形式之一的形式： [`java.lang.instrument`](https://docs.oracle.com/en/java/javase/23/docs/api/java.instrument/java/lang/instrument/package-summary.html) 软件包摘要。其他属性（例如） `Can-Retransform-Classes`) 可用于指示代理所需的能力。
- 为属性定义的 [包装版本控制和密封](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/lang/Package.html) 信息：这些属性的值适用于 JAR 文件中的所有包，但可以被每个条目的属性覆盖。
	- Implementation-Title：该值是一个字符串，用于定义扩展实现的标题。
	- Implementation-Version：该值是一个字符串，用于定义扩展实现的版本。
	- 实施供应商：该值是一个字符串，用于定义维护扩展实施的组织。
	- 规范标题：该值是一个字符串，用于定义扩展规范的标题。
	- Specification-Version：该值是一个字符串，用于定义扩展规范的版本。
	- 规范供应商：该值是一个字符串，用于定义维护扩展规范的组织。
	- Sealed：此属性定义此 JAR 文件是否已密封。其值可以是“true”或“false”，不区分大小写。如果设置为“true”，则 JAR 文件中的所有包默认都已密封，除非它们被单独定义。另请参阅 [包装密封](#package-sealing) 部分。

除了 Java 平台定义的上述主要属性之外，JDK 参考实现还支持以下属性，这些属性适用于打包成可执行 JAR 文件的独立应用程序。对于未使用“--install”命令运行的 JAR 文件，这些属性将被忽略。`java -jar x.jar`“。”

- Add-Exports：更新模块，将包导出到所有未命名的模块。该值是一个以空格分隔的列表。 `<module>/<package>` 成对，其中 `<module>` 是模块名称， `<package>` 是该模块中的一个包。它等同于运行 `--add-exports <module>/<package>=ALL-UNNAMED` 对于每个 `<module>/<package>` 列表中的一对。如果一对 `<module>` 未解决，或不包含指定内容。 `<package>`对应的配对将被忽略。
- Add-Opens：更新模块以打开所有未命名模块的包。该值是一个以空格分隔的列表。 `<module>/<package>` 成对，其中 `<module>` 是模块名称， `<package>` 是该模块中的一个包。它等同于运行 `--add-opens <module>/<package>=ALL-UNNAMED` 对于每个 `<module>/<package>` 列表中的一对。如果一对 `<module>` 未解决，或不包含指定内容。 `<package>`对应的配对将被忽略。
- Enable-Native-Access：启用对类路径上所有代码（包括可执行 JAR 文件中的代码）的本地访问。唯一支持的值是 `ALL-UNNAMED`不能指定其他模块名称。这等同于运行 `--enable-native-access ALL-UNNAMED`。

### 每条目属性

每个条目的属性仅适用于与清单条目关联的单个 JAR 文件条目。如果相同的属性也出现在主部分中，则每个条目的属性值会覆盖主属性的值。例如，如果 JAR 文件 a.jar 的清单内容如下：

```
Manifest-Version: 1.0
Created-By: 1.8 (Oracle Inc.)
Sealed: true

Name: foo/bar/
Sealed: false
```

这意味着 a.jar 中归档的所有软件包都是密封的，但软件包 foo.bar 除外。

每个条目的属性分为以下几类：

- 文件内容的属性：
	- Content-Type：此属性可用于指定 JAR 文件中特定文件条目的 MIME 类型和数据子类型。其值应为字符串，格式为“类型/子类型”。例如，“image/bmp”表示图像类型，其子类型为 bmp（表示位图）。这将指示该文件条目为图像，其中数据存储为位图。RFC [1521](http://www.ietf.org/rfc/rfc1521.txt) 和 [1522](http://www.ietf.org/rfc/rfc1522.txt) 讨论并定义 MIME 类型。
- 为软件包版本控制和密封信息定义的属性：这些属性与上面定义的用于定义扩展软件包版本控制和密封信息的主要属性相同。当用作条目级属性时，这些属性会覆盖主要属性，但仅适用于清单条目指定的单个文件。
- 为Bean对象定义的属性：
	- Java-Bean：定义指定的 jar 文件条目是否为 Java Beans 对象。该值只能为“true”或“false”，不区分大小写。
- 用于签名的属性：这些属性用于签名和验证。更多详情请点击此处。
	- x-Digest-y：此属性的名称指定用于计算相应 jar 文件条目摘要值的摘要算法的名称。此属性的值存储实际的摘要值。前缀“x”指定算法名称，可选后缀“y”指示应针对哪种语言验证摘要值。
	- Magic：这是一个可选属性，应用程序可以使用它来指示验证器应如何计算清单条目中包含的摘要值。此属性的值是一组以逗号分隔的上下文特定字符串。详细说明请参见此处。

## 已签名的 JAR 文件

### 概述

可以使用命令行工具 jarsigner 或直接通过以下方式对 JAR 文件进行签名： `java.security` API。每个文件条目，包括与签名无关的文件。 `META-INF` 如果 JAR 文件已使用 jarsigner 工具签名，则该目录也会被签名。与签名相关的文件包括：

- `META-INF/MANIFEST.MF`
- `META-INF/*.SF`
- `META-INF/*.DSA`
- `META-INF/*.RSA`
- `META-INF/*.EC`
- `META-INF/SIG-*`

请注意，如果此类文件位于 `META-INF` 子目录不被视为与签名相关。这些文件名的不区分大小写版本已被保留，也不会被签名。

可以使用以下方法对 JAR 文件的子集进行签名： `java.security` API。已签名的 JAR 文件与原始 JAR 文件完全相同，只是其清单文件已更新，并且添加了两个额外的文件。 `META-INF` 目录包含签名文件和签名块文件。如果不使用 jarsigner，签名程序必须自行生成签名文件和签名块文件。

对于已签名 JAR 文件中每个已签名的文件条目，只要该条目尚未存在于清单中，就会为其创建一个单独的清单条目。每个清单条目列出一个或多个摘要属性以及一个可选的 [魔法属性](#the-magic-attribute)。

### 签名文件

每个签名者都由一个扩展名为签名的文件表示。 `.SF`该文件的主要部分与清单文件类似。它包含一个主部分，其中包含签名者提供的信息，但这些信息并非特定于任何特定的 jar 文件条目。此外， `Signature-Version` 和 `Created-By` 属性（参见），主部分还可以包括以下安全属性：

- x-Digest-Manifest-Main-Attributes（其中 x 是标准名称） `java.security.MessageDigest` 算法）：此属性的值是清单主要属性的摘要值。
- x-Digest-Manifest（其中 x 是标准名称） `java.security.MessageDigest` 算法）：此属性的值是整个清单的摘要值。

主部分之后是各个条目的列表，这些条目的名称也必须出现在清单文件中。每个条目必须至少包含其在清单文件中对应条目的摘要。

清单文件中出现但签名文件中未出现的路径或 URL 不会用于计算。

### 签名验证

如果签名有效，且自签名生成以来 JAR 文件中所有文件均未被更改，则 JAR 文件验证成功。JAR 文件验证包括以下步骤：

1. 首次解析清单文件时，请验证签名文件中的签名。为了提高效率，此验证过程可以被记住。请注意，此验证仅验证签名指令本身，而非实际的归档文件。
2. 如果一个 `x-Digest-Manifest` 如果签名文件中存在该属性，则根据对整个清单计算的摘要验证其值。如果存在多个属性，则验证结果应与该摘要进行比较。 `x-Digest-Manifest` 属性存在于签名文件中，验证其中至少有一个与计算出的摘要值匹配。
3. 如果一个 `x-Digest-Manifest` 如果签名文件中不存在该属性，或者上一步计算出的摘要值均不匹配，则执行优化程度较低的验证：
	1. 如果一个 `x-Digest-Manifest-Main-Attributes` 如果签名文件中存在该条目，则将其值与根据清单文件中主要属性计算出的摘要进行比对。如果计算失败，则 JAR 文件验证失败。为了提高效率，可以记住此判断结果。 `x-Digest-Manifest-Main-Attributes` 签名文件中不存在该条目，其不存在不影响 JAR 文件验证，清单主要属性未进行验证。
	2. 将签名文件中每个源文件信息节的摘要值与清单文件中相应条目的摘要值进行比较。如果任何摘要值不匹配，则 JAR 文件验证失败。

	存储在清单文件中的摘要值的原因之一是 `x-Digest-Manifest` 属性值可能与当前清单文件的摘要值不相等，原因在于清单文件可能包含签名后新添加的文件的节。例如，假设在生成签名（以及签名文件）后，使用 jar 工具向 JAR 文件添加了一个或多个文件。如果 JAR 文件由不同的签名者再次签名，则清单文件会发生变化（jarsigner 工具会为新文件添加节），并创建一个新的签名文件，但原始签名文件保持不变。如果自签名生成以来，JAR 文件中所有文件均未发生更改，则对原始签名的验证仍然被视为成功。这种情况适用于签名文件非头部节中的摘要值与清单文件中相应节的摘要值相等的情况。
4. 对于清单文件中的每个条目，将其摘要值与“Name:”属性中引用的实际数据计算出的摘要值进行比较，该属性指定相对文件路径或 URL。如果任何摘要值不匹配，则 JAR 文件验证失败。

示例清单文件：

```
Manifest-Version: 1.0
Created-By: 1.8.0 (Oracle Inc.)

Name: common/class1.class
SHA-256-Digest: (base64 representation of SHA-256 digest)

Name: common/class2.class
SHA1-Digest: (base64 representation of SHA1 digest)
SHA-256-Digest: (base64 representation of SHA-256 digest)
```

相应的签名文件如下：

```
Signature-Version: 1.0
SHA-256-Digest-Manifest: (base64 representation of SHA-256 digest)
SHA-256-Digest-Manifest-Main-Attributes: (base64 representation of SHA-256 digest)

Name: common/class1.class
SHA-256-Digest: (base64 representation of SHA-256 digest)

Name: common/class2.class
SHA-256-Digest: (base64 representation of SHA-256 digest)
```

### 魔法属性

验证给定清单条目的签名的另一个要求是，验证者必须了解该条目清单条目中的 Magic 密钥对值的值。

Magic 属性是可选的，但如果解析器要验证条目的签名，则必须理解条目的 Magic 键的值。

Magic 属性的值是一组以逗号分隔的上下文相关字符串。逗号前后的空格将被忽略。区分大小写。Magic 属性的确切含义取决于具体应用。这些值指示如何计算清单条目中包含的哈希值，因此对于正确验证签名至关重要。关键字可用于动态或嵌入式内容、多语言文档的多个哈希值等。

以下是清单文件中 Magic 属性的两个潜在用途示例：

```
Name: http://www.example-scripts.com/index#script1
SHA-256-Digest: (base64 representation of SHA-256 hash)
Magic: JavaScript, Dynamic

Name: http://www.example-tourist.com/guide.html
SHA-256-Digest: (base64 representation of SHA-256 hash)
SHA-256-Digest-French: (base64 representation of SHA-256 hash)
SHA-256-Digest-German: (base64 representation of SHA-256 hash)
Magic: Multilingual
```

在第一个示例中，这些 Magic 值可能表明 HTTP 查询的结果是嵌入在文档中的脚本，而不是文档本身，并且该脚本是动态生成的。这两个信息指示如何计算哈希值，以便与清单文件的摘要值进行比较，从而验证签名是否有效。

在第二个示例中，“Magic”值表示检索到的文档可能已针对特定语言进行了内容协商，并且要验证的摘要取决于检索到的文档是用哪种语言编写的。

## 数字签名

数字签名是经过签名的文本版本。 `.SF` 签名文件。这些是二进制文件，不应由人类解读。

数字签名文件的文件名与 .SF 文件相同，但扩展名不同。扩展名会根据签名者私钥的算法而变化。

- `.RSA` （PKCS7 签名，适用于 RSA 或 RSASSA-PSS 密钥）
- `.EC` （PKCS7签名，适用于EC或EdDSA密钥）
- `.DSA` （PKCS7签名，适用于DSA或其他任何密钥算法）

不使用 PKCS #7 格式的数字签名文件必须位于 `META-INF` 目录并带有前缀“`SIG-`相应的签名文件（`.SF` 文件）也必须具有相同的前缀。对于不支持外部签名数据的格式，该文件应包含签名的副本。`.SF\` 文件。因此，某些数据可能重复，验证人员应比较这两个文件。

支持外部数据的格式要么引用 `.SF` 文件，或对其执行隐式引用计算。

每个 `.SF` 文件可以有多个数字签名，但这些签名应该由同一法律实体生成。

文件扩展名可以包含 1 到 3 个字母数字字符。无法识别的扩展名将被忽略。

## 关于清单和签名文件的说明

以下是适用于清单文件和签名文件的其他限制和规则列表。

- 属性：
	- 在所有情况下，所有部分中无法识别的属性都会被忽略。
	- 属性名称不区分大小写。但是，生成清单文件和签名文件的程序应使用本规范中所示的大小写形式。
	- 同一节中属性名称不能重复。
- 版本：
	- Manifest-Version 和 Signature-Version 必须放在第一位，而且必须如此（这样才能方便地将它们识别为特殊字符串）。除此之外，主节内属性的顺序并不重要。
- 订购：
	- 各个舱单条目的顺序并不重要。
	- 单个签名条目的顺序并不重要，但被签名的摘要是按这个顺序排列的。
- 线长：
	- 任何一行的长度都不能超过 72 字节（不是字符），以 UTF-8 编码形式表示。如果某个值会导致初始行长度超过此限制，则应将其延续到额外的行（每行以一个空格开头）。
- 错误：
	- 如果无法按照此规范解析文件，则应输出警告，并且不应信任任何签名。
- 局限性：
	- 由于头部名称不能连续，头部名称的最大长度为 70 字节（名称后面必须有一个冒号和一个空格）。
	- NUL、CR 和 LF 不能嵌入到标头值中，NUL、CR、LF 和 ":" 也不能嵌入到标头名称中。
	- 实现方案应支持 65535 字节（而非字符）的头部值，并且每个文件最多支持 65535 个头部。虽然可能会出现内存不足的情况，但不应设置低于这些值的硬编码限制。
- 签署人：
	- 理论上，不同的实体可以使用不同的签名算法来共享同一个签名文件。这违反了标准，多余的签名可能会被忽略。
- 算法：
	- 本标准未强制规定摘要算法或签名算法。但是，必须支持 SHA-256 和 SHA1 摘要算法中的至少一种。

## 类路径属性

应用程序的清单文件可以指定一个或多个相对 URL，指向其所需的其他库的 JAR 文件和目录。这些相对 URL 将相对于加载该应用程序的代码库（“*上下文 JAR*”）进行处理。

应用程序（或者更一般地说，JAR 文件）通过 manifest 属性指定其所需库的相对 URL。 `Class-Path`此属性列出了在主机 Java 虚拟机上找不到其他库的实现时，要搜索的 URL。这些相对 URL 可能包含 JAR 文件以及应用程序所需的任何库或资源的目录。不以“/”结尾的相对 URL 默认指向 JAR 文件。例如：

```
Class-Path: servlet.jar infobus.jar acme/beans.jar images/
```

最多一个 `Class-Path` 可以在 JAR 文件的清单中指定标头。

一个 `Class-Path` 满足以下条件方可有效提交：

- 它可以用来创建 [`URL`](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/net/URL.html#%3Cinit%3E\(java.net.URL,java.lang.String\))通过将其与上下文 JAR 的 URL 进行比对来解析。
- 这是相对的，而不是 [绝对](https://docs.oracle.com/en/java/javase/23/docs/api/java.base/java/net/URI.html#isAbsolute\(\))也就是说，它不包含方案组件，除非上下文 JAR 是从文件系统加载的，在这种情况下， `file` 出于兼容性考虑，允许采用此方案。
- 此条目所代表的 JAR 文件或目录的位置位于上下文 JAR 的包含目录中。使用“`../`除非上下文 JAR 是从文件系统加载的，否则不允许导航到父目录。

无效条目将被忽略。有效条目将根据上下文 JAR 文件进行解析。如果生成的 URL 无效或指向找不到的资源，则该 URL 将被忽略。重复的 URL 将被忽略。

生成的 URL 将插入到类路径中，紧跟在上下文 JAR 文件的 URL 之后。例如，给定以下类路径：

```
a.jar b.jar
```

如果 `b.jar` 包含以下内容 `Class-Path` 清单属性：

```
Class-Path: lib/x.jar a.jar
```

那么，这种搜索路径的有效路径是 `URLClassLoader` 例如：

```
a.jar b.jar lib/x.jar
```

当然，如果 `x.jar` 如果某个 URL 本身有依赖项，那么这些依赖项将按照相同的规则添加，以此类推，每个后续 URL 都如此。在实际实现中，JAR 文件依赖项采用延迟处理，也就是说，只有在需要时才会打开 JAR 文件。

## 包装密封

JAR 文件和软件包可以选择进行*密封*，以便软件包可以强制版本内的一致性。

封装在 JAR 文件中的包指定该包中定义的所有类都必须源自同一个 JAR 文件。否则， `SecurityException` 被扔了出去。

密封的 JAR 指定该 JAR 定义的所有包都是密封的，除非对某个包进行专门的覆盖。

密封包装是通过清单属性指定的， `Sealed`其值为 `true` 或者 `false` （不考虑大小写）。例如：

```
Name: javax/servlet/internal/
Sealed: true
```

具体来说， `javax.servlet.internal` 该软件包是密封的，并且该软件包中的所有类都必须从同一个 JAR 文件加载。

如果缺少此属性，则包密封属性为包含 JAR 文件的属性。

密封的JAR文件通过相同的清单头进行指定。 `Sealed`，其值再次为任一 `true` 或者 `false`。 例如，

```
Sealed: true
```

指定此归档中的所有软件包都将被密封，除非使用以下方式显式地为特定软件包覆盖此设置： `Sealed` 清单条目中的属性。

如果缺少此属性，为了向后兼容，系统会假定 JAR 文件未密封。此时，系统默认会检查包头以获取密封信息。

包密封对于安全性也很重要，因为它将对包保护成员的访问限制为仅限于源自同一 JAR 文件的包中定义的类。