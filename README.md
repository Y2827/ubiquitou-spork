# 校园实验室设备管理系统

基于 **Struts 7 + Jakarta EE + MySQL** 的实验室设备借用 / 归还 / 逾期提醒系统，采用经典 MVC 分层（Action → Service → DAO → Model），JSP 视图配合 Struts 标签库与 JSTL 渲染。

支持学生自助注册、浏览与借用设备、查看自己的借用记录并归还，管理员可在后台统计概览、维护设备信息、强制归还与刷新逾期状态。

---

## 功能特性

### 学生端

| 功能 | 说明 |
| --- | --- |
| 注册 / 登录 | 注册时校验用户名唯一性，登录成功后写入 Session |
| 设备列表 | 支持按设备名称 / 编号 / 类别模糊搜索，实时显示库存、已借出、可用数量 |
| 借用设备 | 选择借用天数（3 / 7 / 14 / 30 天）并填写使用目的，库存不足时禁止借用 |
| 我的借用 | 查看本人全部借用记录、借出时间、应还时间与当前状态 |
| 归还设备 | 一键归还，自动回滚设备库存并记录实际归还时间 |
| 逾期提醒 | 查看全站逾期记录，列表中超过应还时间的记录会额外标记「逾期」 |

### 管理员端

| 功能 | 说明 |
| --- | --- |
| 后台概览 | 统计设备总数、注册用户数、借用中数量、逾期数量 |
| 设备管理 | 新增 / 编辑 / 删除设备（删除为逻辑删除，`status = 0`） |
| 借用记录 | 查看全站借用记录，可对任意未归还记录执行「强制归还」 |
| 逾期管理 | 单独查看逾期列表，手动刷新逾期状态（将超期未还记录置为 `OVERDUE`） |

---

## 技术栈

| 分类 | 选型 |
| --- | --- |
| 语言 / 构建 | Java 24、Maven（`maven-war-plugin`，`finalName = lab-device`） |
| Web 框架 | Apache Struts 7.4.0（`StrutsPrepareAndExecuteFilter`） |
| 容器规范 | Jakarta Servlet 6.0、JSP 3.1（Tomcat 11 / Jetty 12） |
| 视图 | JSP + Struts 标签库（`/struts-tags`）+ JSTL 3.0（`jakarta.tags.core`） |
| 数据库 | MySQL 8.x，JDBC 直连（`mysql-connector-j 8.3.0`） |
| 测试 | JUnit 4.13.2 |

---

## 项目结构

```
dl/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/main/
    ├── java/com/test/dl/
    │   ├── action/          # 控制器：LoginAction / DeviceAction / BorrowAction / AdminAction
    │   ├── service/         # 业务逻辑：事务控制、库存校验、逾期刷新
    │   ├── dao/             # 数据访问：JDBC 原生 SQL 与结果集映射
    │   ├── model/           # 实体：User / Device / BorrowRecord
    │   └── util/DBUtil.java # 数据库连接工具
    ├── resources/
    │   ├── struts.xml       # 全局结果、方法白名单、action 映射
    │   └── sql/schema.sql   # 建库建表 + 初始化数据
    └── webapp/
        ├── WEB-INF/web.xml  # Struts Filter、欢迎页、Session 配置
        ├── WEB-INF/header.jsp
        ├── css/style.css
        ├── index.jsp        # 入口，重定向到设备列表
        ├── login.jsp        # 登录 + 注册
        ├── deviceList.jsp   # 设备列表 / 搜索
        ├── borrow.jsp       # 借用确认页
        ├── myBorrows.jsp    # 我的借用
        ├── overdue.jsp      # 逾期提醒
        ├── admin.jsp        # 管理后台概览
        ├── adminDevice.jsp  # 设备管理（列表 + 表单）
        └── error.jsp
```

---

## 数据库设计

数据库名 `lab_device`，共三张表（完整脚本见 [`src/main/resources/sql/schema.sql`](src/main/resources/sql/schema.sql)）。

| 表名 | 说明 | 关键字段 |
| --- | --- | --- |
| `t_user` | 用户 | `username`（唯一）、`password`、`role`（`ADMIN` / `STUDENT`）、`status` |
| `t_device` | 设备 | `device_code`（唯一）、`total_num`、`borrow_num`、`status`（1 正常 / 0 已删除） |
| `t_borrow_record` | 借用记录 | `user_id`、`device_id`、`borrow_time`、`due_time`、`return_time`、`status` |

**设备可用数量** = `total_num - borrow_num`（对应 `Device#getAvailableNum()`）。

**借用记录状态流转**：

```
BORROWED ──(超过 due_time，刷新逾期)──> OVERDUE
    │                                     │
    └──────────(归还 / 强制归还)───────────┴──> RETURNED
```

借用与归还在 `BorrowService` 中以**手动事务**完成：插入 / 更新记录与增减设备 `borrow_num` 必须同时成功，否则 `rollback`，避免库存与记录不一致。

---

## 快速开始

### 1. 环境要求

- JDK 24
- Maven 3.9+（或直接使用仓库自带 `mvnw`）
- MySQL 8.x
- Tomcat 11（需支持 Jakarta EE 10+；Tomcat 9 及以下不兼容）

### 2. 初始化数据库

```bash
mysql -uroot -p < src/main/resources/sql/schema.sql
```

脚本会自动创建 `lab_device` 库、三张表，并写入 4 个测试用户、6 台设备和 4 条示例借用记录。

### 3. 修改数据库连接

数据库地址、账号、密码集中在 `src/main/java/com/test/dl/util/DBUtil.java`：

```java
private static final String URL      = "jdbc:mysql://localhost:3306/lab_device?useSSL=false&serverTimezone=Asia/Shanghai&allowPublicKeyRetrieval=true&characterEncoding=utf8";
private static final String USERNAME = "root";
private static final String PASSWORD = "123456";
```

请改成你本机 MySQL 的实际账号密码。

### 4. 构建

```bash
./mvnw clean package          # Windows: mvnw.cmd clean package
```

产物为 `target/lab-device.war`。

### 5. 部署

**方式一：IDEA + Tomcat**

1. `Run → Edit Configurations → + → Tomcat Server → Local`，选择 Tomcat 11；
2. `Deployment` 中添加 `dl:war exploded`，Application context 设为 `/dl_war_exploded`；
3. 启动后访问 `http://localhost:8081/dl_war_exploded/`。

**方式二：独立 Tomcat**

将 `target/lab-device.war` 复制到 `$TOMCAT_HOME/webapps/`，启动后访问 `http://localhost:8080/lab-device/`。

**方式三：本地 Jetty（免装 Tomcat，便于调试）**

```bash
./mvnw -Djetty.http.port=8080 -Djetty.scanIntervalSeconds=0 \
  org.eclipse.jetty.ee10:jetty-ee10-maven-plugin:12.0.16:run
```

---

## 测试账号

| 账号 | 密码 | 角色 |
| --- | --- | --- |
| `admin` | `123456` | 管理员 |
| `zhangsan` | `123456` | 学生 |
| `lisi` | `123456` | 学生 |
| `wangwu` | `123456` | 学生 |

> 密码为明文存储，仅用于教学演示。

---

## 主要 URL

| 路径 | 方法 | 说明 |
| --- | --- | --- |
| `/login.jsp` | GET | 登录 / 注册页 |
| `/login/loginLogin.action` | POST | 登录 |
| `/login/loginRegister.action` | POST | 注册 |
| `/login/logoutLogin.action` | GET | 退出登录 |
| `/device/list.action` | GET | 设备列表（`?keyword=` 搜索） |
| `/device/borrowDevice.action?id=` | GET | 进入借用页 |
| `/device/confirmBorrowDevice.action` | POST | 提交借用（`id`、`days`、`remark`） |
| `/borrow/my.action` | GET | 我的借用 |
| `/borrow/returnDeviceBorrow.action` | POST | 归还（`recordId`、`deviceId`） |
| `/borrow/overdueList.action` | GET | 逾期提醒 |
| `/admin/main.action` | GET | 管理后台概览 |
| `/admin/deviceListAdmin.action` | GET | 设备管理列表 |
| `/admin/deviceFormAdmin.action?id=` | GET | 新增 / 编辑设备表单 |
| `/admin/saveDeviceAdmin.action` | POST | 保存设备 |
| `/admin/deleteDeviceAdmin.action` | POST | 删除设备（逻辑删除） |
| `/admin/overdueAdmin.action` | GET | 后台逾期列表 |
| `/admin/refreshOverdueAdmin.action` | GET | 刷新逾期状态 |
| `/admin/adminReturnAdmin.action` | POST | 管理员强制归还 |

---

## 实现要点与踩坑记录

### Struts 7 严格方法校验

Struts 7 默认只允许 `execute` 方法被直接调用，自定义方法（`login`、`borrow`、`saveDevice` 等）必须写入 `struts.xml` 的 `global-allowed-methods`，否则报 `There is no Action mapped for namespace ...`。

顺序也有要求：`global-results` → `global-allowed-methods` → `global-exception-mappings`，写反会导致配置解析失败（503）。

### 业务包需继承全局结果

`default` 包中定义的 `login` / `error` 全局结果，只有 `extends="default"` 的业务包才能继承；否则 Action 返回 `"login"` 时会抛 `No result defined for action ... and result login`。

### 关闭参数注解要求

本书项目未在 Action 字段上标注 `@StrutsParameter`，需关闭严格注解校验，否则参数注入被拒绝：

```xml
<constant name="struts.parameters.requireAnnotations" value="false" />
```

### 表单参数一律使用扁平字段

Struts 7 对嵌套属性绑定（如 `device.deviceName`）校验严格，实测会出现「部分字段未注入 → 包装类型为 null → DAO 拆箱 NPE」的问题。因此登录、注册、设备保存全部改为扁平参数（`deviceName`、`totalNum` …），由 Action 内部组装实体。

### JSP 标签的 `value` 不支持 EL

Struts 标签 `s:textfield` / `s:hidden` / `s:textarea` 的 `value` 属性为 `rtexprvalue=false`，写成 `value="${device.id}"` 会抛 `attribute [value] does not accept any expressions`。回显场景改用原生 `<input>` / `<textarea>` + EL。

### JSTL 3.0 命名空间

Jakarta EE 10 起，JSTL 核心库 URI 必须是 `jakarta.tags.core`，旧的 `http://java.sun.com/jsp/jstl/core` 已失效。

---

## 已知限制

- 用户密码以明文存储、比对，未做加盐哈希；
- 数据库连接参数硬编码在 `DBUtil`，未走连接池与外部配置；
- 仅通过 Session 判断登录态，未做 CSRF 防护与细粒度权限拦截；
- 逾期状态依赖手动刷新或访问相关页面时触发更新，未引入定时任务。

以上均为教学演示项目的简化取舍，生产环境需另行加固。
