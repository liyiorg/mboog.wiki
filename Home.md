MBOOG 文档
============

# 使用要求
  MBOOG 必须使用 java8 以上版本。

# 快速开始

* [文件配置](文件配置)
* [生成文件](生成文件)
* [对象介绍](对象介绍)
* [API介绍](API介绍)

# 示例
  [demo](demo)

# 规范要求
* 表必须包含主键。
* 表、表字段定义使用英文单词加下划线命名。
* 表字段 Boolean 类型命名使用 is_ 开头。
* 自定义扩展 mapper 、 service 方法命名使用 x 开头，用于区分是否为自定义方式，方便开发者使用。例如：
```java
List<User>  xSelectByUserName(String userName);
```
