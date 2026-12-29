# 河南特色农产品销售管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/56905)

消费者按分类浏览河南特色农产品，在商品详情页查看价格和库存，加入购物车后核对数量与金额。管理端负责维护商品资料和分类。

## 版本说明

本项目与 [高校跳蚤市场](https://github.com/ouyangxiaobai/campus-flea) 共用控制器、数据访问层和 22 张表的结构。公开版沿用该仓库的 Maven 目录、内嵌 Tomcat 和脱敏配置，采用农产品版的页面主题、样式及加入购物车后的刷新行为。未引入二手书示例数据。

| 操作 | 源码入口 | 建议检查 |
| --- | --- | --- |
| 查看分类 | [商品列表](src/main/webapp/productlb.jsp) | 分类参数与分页条件是否一致 |
| 加入购物车 | [商品详情](src/main/webapp/productdetails.jsp) | 提交后的页面刷新与数量变化 |
| 调整购物车 | [购物车控制器](src/main/java/com/controller/CartController.java) | 商品编号、购买数量和库存 |

## 本地运行

使用 JDK 8、Maven 3 和 MySQL 5.7。在仓库根目录打开 MySQL 客户端，使用空库导入 [表结构](schema.sql)。

~~~sql
CREATE DATABASE hlts CHARACTER SET utf8;
USE hlts;
SOURCE schema.sql;
~~~

在 PowerShell 中执行以下命令。请使用只允许访问本地演示库的账号。

~~~powershell
$env:DB_URL='jdbc:mysql://127.0.0.1:3306/hlts?useSSL=false&serverTimezone=Asia/Shanghai&characterEncoding=UTF-8'
$env:DB_USER=Read-Host 'MySQL 用户名'
$env:DB_PASSWORD=[Net.NetworkCredential]::new('',(Read-Host 'MySQL 密码' -AsSecureString)).Password
mvn compile dependency:build-classpath "-Dmdep.outputFile=target/cp.txt"
$cp=(Get-Content target/cp.txt -Raw).Trim()
java -cp "target/classes;$cp" LocalMarket
~~~

打开 [本地商品列表](http://127.0.0.1:8082/ssm_zxncpshop/productLb.do)。请自行添加分类、在售商品和测试用户。仓库未附带原订单、用户上传目录、旧版上传处理器及支付、邮件和地图服务凭据。依赖较旧，建议仅用于隔离的本地环境。

## 原项目运行截图

### 商城首页与轮播区域

![商城首页与轮播区域](docs/1.jpg)

### 农产品分类与推荐

![农产品分类与推荐](docs/2.jpg)

### 商品详情与购买入口

![商品详情与购买入口](docs/3.jpg)

### 购物车与金额汇总

![购物车与金额汇总](docs/4.jpg)

### 后台商品管理

![后台商品管理](docs/5.jpg)

图片来自原项目运行记录，公开版仅含数据库结构。此版本尚未完成部署联调。

## 许可

自有代码采用 [MIT](LICENSE) 许可，第三方代码与素材保留各自的版权和许可声明。
