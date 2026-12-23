# string

### 1、方法：

| 方法                   | 功能                      |
| -------------------- | ----------------------- |
| `length()`           | 获取字符串长度                 |
| `charAt()`           | 获取指定位置的字符               |
| `equals()`           | 比较两个字符串内容是否相同           |
| `equalsIgnoreCase()` | 忽略大小写比较字符串              |
| `contains()`         | 判断是否包含指定字符串             |
| `startsWith()`       | 判断是否以指定字符串开头            |
| `endsWith()`         | 判断是否以指定字符串结尾            |
| `indexOf()`          | 查找字符串第一次出现的位置           |
| `lastIndexOf()`      | 查找字符串最后一次出现的位置          |
| `substring()`        | 截取字符串                   |
| `replace()`          | 替换字符串内容                 |
| `split()`            | 按指定规则拆分字符串              |
| `trim()`             | 去除字符串两端空白               |
| `toUpperCase()`      | 转换为大写                   |
| `toLowerCase()`      | 转换为小写                   |
| `isEmpty()`          | 判断字符串是否为空 `""`          |
| `isBlank()`          | 判断字符串是否为空白字符串（Java 11+） |
| `toCharArray()`      | 转换成字符数组                 |

### 2、StringBuilder

* **作用**：用于频繁拼接、修改字符串。

* **特点**：可变字符串，修改不会频繁创建新的 `String` 对象。

* **常用方法**：`append()`、`insert()`、`delete()`、`reverse()`、`toString()`

* **适用**：循环拼接字符串等场景。

### 3、StringJoiner

* **作用**：用于按照指定分隔符拼接多个字符串。

* **特点**：可以统一设置**分隔符、前缀、后缀**。

* **常用方法**：`add()`、`setEmptyValue()`、`merge()`、`toString()`

* **适用**：拼接列表、集合中的字符串。
