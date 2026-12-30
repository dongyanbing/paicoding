# 技术派（paicoding）Code Wiki

> 本文档面向二次开发者与维护者，按「模块 → 分层 → 链路 → 数据 → 配置 → 运维」逐层展开。
> 所有类名、方法名、配置键、命令与路径均来自仓库真实文件；行号以当前工作区文件为准。
> 文中统一使用仓库内 `paicoding-web` 模块的实际配置（`server.port: 8080`、`database.name: pai_coding`），
> 与 `README.md`、`CLAUDE.md` 的叙述存在差异之处，在第十四章「已知边界」集中说明。

---

## 1. 项目全景

### 1.1 定位

技术派（PaiCoding）是一个**以技术文章 / 教程专栏为核心的内容社区**，同时叠加了会员付费、AI 问答助手、微信生态登录、知识星球白名单、微信小程序客户端等能力。

从代码看，它是一个「服务端渲染（Thymeleaf）+ REST 混合」的单体应用：

- 页面路由由 `@Controller` 返回 Thymeleaf 视图名（如 `views/home/index`）。
- 数据交互由 `@RestController` 返回统一包装 `ResVo`，并大量使用「返回 HTML 片段 + 前端 `innerHTML` 替换」的方式做分页加载（如 `NextPageHtmlVo`）。
- 存在两套客户端：Web（`paicoding-ui` 模板）与微信原生小程序（`paicoding-miniapp`，走 `/mini/api/**`）。

### 1.2 核心功能域

| 功能域 | 主要内容 | 主要落点 |
|---|---|---|
| 文章 | 发布 / 编辑 / 删除、分类与标签、SEO slug、版本（edition）、划线评论 | `paicoding-service/.../article/**` |
| 教程专栏 | 专栏、专栏分组、专栏文章排序与阅读 | `paicoding-service/.../article/**`（Column*） |
| 评论 | 一级 / 二级评论、划线定位、@AI 机器人流式回复 | `paicoding-service/.../comment/**` |
| 用户 | 注册登录（用户名密码 / 微信 / 知识星球 / 小程序）、会话与设备风控、禁言 | `paicoding-service/.../user/**` |
| 互动 | 点赞、收藏、阅读、关注、消息通知 | `UserFootService`、`NotifyService`、`UserRelationService` |
| 检索 | ES 全文检索（标题 / 摘要 / 正文）+ MySQL 回源 | `ArticleSearchServiceImpl` |
| AI | 多供应商聊天（ChatGPT / 智谱 / 讯飞 / 阿里 / DeepSeek / 豆包）、AI 写摘要、AI 生成 slug | `paicoding-service/.../chatai/**` |
| 统计与排行 | PV/UV、请求计数、用户活跃度排行榜 | `statistics/**`、`rank/**` |
| 运营与后台 | 分类 / 标签 / 配置 / 敏感词 / 白名单 / 微信菜单管理 | `paicoding-web/.../admin/rest/**` |
| 支付与增值 | 微信支付（H5 / JSAPI / Native）、文章付费、邮件支付（离线） | `pay/**`、`article/service/ArticlePayService` |
| 存储与媒体 | 图片上传（本地 / 阿里 OSS）、阿里云点播（VOD） | `image/**`、`video/**` |

### 1.3 技术栈

| 层 | 技术 / 版本 | 事实来源 |
|---|---|---|
| 语言 / JDK | Java 8（`maven.compiler.source/target = 1.8`） | `pom.xml:26-27` |
| 基础框架 | Spring Boot 2.7.1（`spring-boot-starter-parent`） | `pom.xml:14-17` |
| Web | Spring MVC + Thymeleaf（SSR）+ WebSocket/STOMP | `paicoding-web/pom.xml:39-42`、`WsChatConfig.java:24` |
| ORM | MyBatis-Plus 3.5.2 + MyBatis XML Mapper | `pom.xml:29`、`paicoding-service/src/main/resources/mapper/*.xml` |
| 数据库 | MySQL（`mysql-connector-java`），库名 `pai_coding` | `paicoding-web/src/main/resources/application.yml:95-96` |
| 建表管理 | Liquibase（`classpath:liquibase/master.xml`） | `application.yml:41-43` |
| 缓存 | Redis（Spring Data Redis）、Caffeine 本地缓存 | `paicoding-core/pom.xml:65-83` |
| 检索 | Elasticsearch 7.17.4 客户端（RestHighLevelClient）+ 手写 DSL JSON | `pom.xml:47`、`ElasticsearchConfig.java:83` |
| 消息 | 原生 RabbitMQ AMQP Client + Spring 事件（`ApplicationEventPublisher`） | `paicoding-core/pom.xml:97-101`、`ArticleSearchSyncListener.java:25` |
| 鉴权 | 自研 `@Permission` + JWT 会话（`java-jwt`）+ Redis 会话表 | `Permission.java:12`、`UserSessionHelper.java:155` |
| 接口文档 | Knife4j（`knife4j-openapi2-spring-boot-starter`），入口 `/doc.html` | `pom.xml:41`、`QuickForumApplication.java:79` |
| 对象存储 | 阿里云 OSS SDK 3.17.2（可切换本地存储） | `pom.xml:30`、`service/image/oss/**` |
| 视频 | 阿里云 VOD SDK 2.16.32（默认关闭） | `pom.xml:32`、`application-vod.yml:3` |
| 支付 | `wechatpay-java` 0.2.14 | `paicoding-service/pom.xml:110-114` |
| 前端（Web） | Thymeleaf + jQuery + Bootstrap + Editor.md + KaTeX + STOMP/SockJS（无打包构建） | `paicoding-ui/src/main/resources/static/**` |
| 前端（小程序） | 微信原生小程序（glass-easel）+ tdesign-miniprogram + mp-html | `paicoding-miniapp/app.json:3`、`package.json` |
| 测试 | JUnit 4/5、Spock 2.1（Groovy）、Spring Boot Test | `paicoding-web/pom.xml:132-164` |

### 1.4 多模块工程形态

根 `pom.xml` 声明了 **5 个 Maven 模块**（`pom.xml:6-12`）：

```
paicoding-ui, paicoding-web, paicoding-service, paicoding-core, paicoding-api
```

另外仓库根目录还有一个 **`paicoding-miniapp`** 目录，它**不是 Maven 模块**（未出现在 `<modules>` 中），是独立的微信小程序工程，仅包含 `app.json`、`pages/`、`components/`、`skills/` 等小程序资产。

### 1.5 核心概念表

| 概念 | 含义 | 代码锚点 |
|---|---|---|
| `ReqInfo` / `ReqInfoContext` | 单次请求上下文（用户、IP、UA、设备指纹、SEO、会话），基于 `TransmittableThreadLocal` | `api/model/context/ReqInfoContext.java:17` |
| `ResVo<T>` | 统一响应包装，内含 `Status{code,msg}` 与 `result` | `api/model/vo/ResVo.java:14` |
| `StatusEnum` | 「业务-状态-code」三段式错误码 | `api/model/vo/constants/StatusEnum.java:26` |
| `@Permission` / `UserRole` | 方法或类级访问控制，`ADMIN / OPERATOR / LOGIN / ALL` | `core/permission/Permission.java:12`、`UserRole.java:25` |
| `UserFoot` | 用户与「文档」（文章 / 评论）之间的足迹（阅读、点赞、收藏、评论） | `service/user/repository/entity/UserFootDO.java` |
| `PushStatusEnum` | 文章状态：`ONLINE` / `REVIEW` / `OFFLINE` | `api/model/enums/PushStatusEnum.java` |
| `ArticleEdition` | 文章版本管理（一篇文章多个 edition / detail） | `service/article/repository/entity/ArticleEditionDO.java`、`update_schema_261113_article_edition.sql` |
| `GlobalVo` | 注入所有页面模板的全局变量（站点信息、登录态、导航、SEO） | `web/global/vo/GlobalVo.java`、`GlobalInitService.java:66` |
| `NextPageHtmlVo` | 分页「下一批 HTML 片段 + 是否还有更多」 | `api/model/vo/NextPageHtmlVo.java` |
| `PageParam` | 统一分页参数（页码、页大小、offset） | `api/model/vo/PageParam.java` |

---

## 2. 模块拓扑与依赖

### 2.1 树形结构与职责

```
paicoding（com.github.paicoding.forum:paicoding-forum:0.0.1-SNAPSHOT）
├── paicoding-api       对外契约层：DTO/VO/枚举/异常/请求上下文/基础实体（无内部依赖）
├── paicoding-core      技术底座：工具类、Redis 封装、动态配置、数据源路由、MDC、敏感词、限流网关、WebSocket 工具
├── paicoding-service   业务层：MyBatis DAO/Mapper/Entity、领域 Service、ES 检索、AI 供应商、支付、通知
├── paicoding-ui        纯资源模块：Thymeleaf 模板 + 静态 CSS/JS（只有 spring-boot-starter-thymeleaf 依赖）
├── paicoding-web       接入层：启动类、Controller、Filter/Interceptor、全局异常、后台 REST、小程序 REST
└── paicoding-miniapp   非 Maven：微信原生小程序工程（独立构建/发布）
```

一句话定位：

| 模块 | 一句话职责 |
|---|---|
| `paicoding-api` | 定义「谁都能看、谁都能用」的数据契约，保证 core 与 service 之间不互相污染。 |
| `paicoding-core` | 与业务无关的技术组件集合，被 service 与 web 复用（Redis、配置热更新、多数据源、MDC、敏感词切面）。 |
| `paicoding-service` | 所有业务规则与持久化细节都在这里，对外只暴露 `service/*Service` 接口。 |
| `paicoding-ui` | 只装模板与静态资源，本身没有 Java 代码，由 web 模块用 classpath 加载。 |
| `paicoding-web` | HTTP 入口与装配中心，负责鉴权、上下文构建、异常兜底、视图渲染、应用启动。 |
| `paicoding-miniapp` | 微信小程序客户端，通过 `/mini/api/**` 与后端交互，走 Bearer Token 而非 Cookie。 |

### 2.2 模块依赖图（由 `pom.xml` 实测）

```
paicoding-web
├── paicoding-ui         (paicoding-web/pom.xml:23-26)
└── paicoding-service    (paicoding-web/pom.xml:28-31)

paicoding-service
└── paicoding-core       (paicoding-service/pom.xml:15-18)

paicoding-core
└── paicoding-api        (paicoding-core/pom.xml:20-23)

paicoding-ui
└── (仅 spring-boot-starter-thymeleaf，无内部依赖)  (paicoding-ui/pom.xml:14-19)

paicoding-api
└── (无内部依赖)
```

要点：`paicoding-api` 位于依赖链最底端，**实体（DO）并不在 api 模块**，而在 `paicoding-service` 的 `repository/entity` 包内；`api` 模块只放 `BaseDO` / `BaseDTO` 与 DTO/VO。

### 2.3 分层调用链

```
HTTP 请求
  → ReqRecordFilter（web/hook/filter，构建 ReqInfo 上下文 + 登录态 + 设备指纹）        web
  → GlobalViewInterceptor（web/hook/interceptor，@Permission 校验 + 全局模型注入）      web
  → Controller（web/front/** 或 web/admin/rest/**）                                   web
      → Service 接口（service/*/service/*Service）                                     service
          → DAO（service/*/repository/dao，继承 MyBatis-Plus ServiceImpl）              service
              → Mapper（interface + resources/mapper/*.xml）                            service
          → 基础设施（core/cache/RedisClient、core/net/HttpRequestHelper 等）           core
      ← DTO/VO（api/model/vo/**）                                                      api
  ← ResVo / ModelAndView / HTML 片段
异常 → ForumExceptionHandler（web/global，HandlerExceptionResolver）→ JSON 或 error/500
```

---

## 3. paicoding-core 详解

### 3.1 包结构

| 包 | 职责 |
|---|---|
| `core/async` | `@AsyncExecute` 注解 + AOP 切面 + `AsyncUtil` 线程池封装 |
| `core/autoconf` | 动态配置容器（`DynamicConfigContainer`）、`@Value` 占位符热刷新、`ConfigRefreshEventListener` |
| `core/cache` | `RedisClient`：基于 `RedisConnection` 的静态 Redis 门面 |
| `core/common` | `CommonConstants`：MQ 交换机/队列名、分类常量、首页轮播图 |
| `core/config` | 各类 `@ConfigurationProperties`：`OssProperties`、`ImageProperties`、`AliVodProperties`、`RabbitmqProperties`、`ProxyProperties` |
| `core/dal` | 主从数据源：`@DS`、`DsAspect`、`MyRoutingDataSource`、`DataSourceConfig`、`SqlStateInterceptor` |
| `core/markdown` | Flexmark 扩展：自定义 admonition 块、图片标题 |
| `core/mdc` | `@MdcDot` 注解 + `MdcAspect` + traceId 生成器（`SelfTraceIdGenerator`、`SkyWalkingTraceIdGenerator`） |
| `core/net` | `HttpRequestHelper`、`ProxyCenter`（代理池）、`SslUtils` |
| `core/permission` | `@Permission` 注解与 `UserRole` 枚举 |
| `core/rabbitmq` | 自研 RabbitMQ 连接池（`RabbitmqConnection`、`RabbitmqConnectionPool`、`RabbitmqUtil`） |
| `core/region` | `IpRegionInfo`：基于 ip2region 的 IP 归属地 |
| `core/senstive` | 敏感词服务 `SensitiveService`、`@SensitiveField` 注解、MyBatis 读拦截器 `SensitiveReadInterceptor` |
| `core/util` | 30+ 工具类（见 3.2） |
| `core/ws` | `WebSocketResponseUtil` |

### 3.2 关键类与方法

| 名称 | 位置 | 职责 |
|---|---|---|
| `ForumCoreAutoConfig` | `paicoding-core/src/main/java/com/github/paicoding/forum/core/ForumCoreAutoConfig.java:26` | core 模块的自动装配入口：`@ComponentScan` 扫描整个 core 包，构造方法里把 `RedisTemplate<String,String>` 注册进 `RedisClient`（`:30-32`） |
| `ForumCoreAutoConfig#cacheManager` | 同上 `:39-51` | 定义 `caffeineCacheManager`：`expireAfterWrite(5min)`、`initialCapacity(100)`、`maximumSize(200)` |
| `ForumCoreAutoConfig#init` | 同上 `:53-57` | `@PostConstruct` 中初始化代理池 `ProxyCenter.initProxyPool` |
| `RedisClient` | `core/cache/RedisClient.java:30` | 静态 Redis 门面，**所有 key 自动加前缀 `pai_`**（`:32`、`:69-73`），值默认按 JSON 序列化（`:54-61`） |
| `RedisClient#getStr / setStr / setStrWithExpire` | 同上 `:100`、`:113`、`:150` | String 读写；`setStrIfAbsentWithExpire`（`:167`）实现「SET NX + TTL」，被 ES 索引重建锁复用 |
| `RedisClient#hIncr / hGetAll / hSet` | 同上 `:212`、`:176`、`:225` | Hash 计数，用于用户/文章统计（见第九章） |
| `RedisClient#zIncrBy / zTopNScore` | 同上 `:347`、`:394` | ZSet 活跃度积分与榜单 |
| `RedisClient#pipelineAction` | 同上 `:465` | 管道批量执行封装 |
| `DynamicConfigContainer` | `core/autoconf/DynamicConfigContainer.java` | 运行时配置容器，注册刷新回调；`QuickForumApplication` 用它把 `GlobalViewConfig` 的 host 与本地端口同步（`QuickForumApplication.java:105-108`） |
| `DotenvUtil` | `core/util/DotenvUtil.java` | 启动前加载仓库根 `.env` / `.env.local`；`QuickForumApplication.java:84` 在 `SpringApplication.run` 之前调用 |
| `SpringUtil` | `core/util/SpringUtil.java` | 静态获取 Bean / 发布事件（`SpringUtil.publishEvent`），业务层大量使用 |
| `SessionUtil` | `core/util/SessionUtil.java` | Cookie 查找、创建、删除（会话 key 与设备 key） |
| `JsonUtil` | `core/util/JsonUtil.java` | Jackson 封装 + `bigIntToStrsimpleModule()`（把 Long 序列化为字符串，防前端精度丢失） |
| `MarkdownConverter` | `core/util/MarkdownConverter.java` | Markdown → HTML（Flexmark），文章详情与评论渲染复用 |
| `UrlSlugUtil` | `core/util/UrlSlugUtil.java` | SEO slug 合法性校验（小写字母/数字/连字符） |
| `IdUtil` | `core/util/id/IdUtil.java` | 分布式 ID 生成入口（Snowflake，见 `id/snowflake/**`） |
| `SensitiveService` | `core/senstive/SensitiveService.java` | 敏感词校验；文章发布与评论保存前调用（`ArticleWriteServiceImpl.java:297-305`、`CommentWriteServiceImpl.java:61`） |
| `MdcUtil` / `@MdcDot` | `core/mdc/MdcUtil.java`、`MdcDot.java` | 全链路 traceId；`ReqRecordFilter.java:134` 在请求进入时 `MdcUtil.addTraceId()`，返回头写 `g-trace-id`（`:187`） |
| `DataSourceConfig` / `@DS` | `core/dal/DataSourceConfig.java`、`core/dal/DS.java` | 主从数据源切换（`MyRoutingDataSource` + `DsAspect`） |
| `RabbitmqUtil` / `RabbitmqConnectionPool` | `core/rabbitmq/**` | 原生 AMQP 连接池；service 层 `RabbitmqServiceImpl` 在其之上封装 |

### 3.3 统一返回 / 异常 / 拦截器 / 工具的分工边界

- **统一返回在 api 模块**（`ResVo`、`Status`、`StatusEnum`），core 只提供序列化工具 `JsonUtil`。
- **异常体系在 api 模块**：`ForumException`（业务异常基类）、`ForumAdviceException`、`ExceptionUtil.of(...)` 工厂；web 模块的 `GlobalExceptionHandler` 只处理 `ForumAdviceException`（`GlobalExceptionHandler.java:17-20`）。
- **拦截器与过滤器在 web 模块**（core 只提供注解 `@Permission` 与角色枚举），避免 core 反向依赖 Servlet 容器语义。
- **工具类在 core**：如 `NumUtil.nullOrZero`、`NumUtil.upZero` 在 controller 中频繁用于判空与判正（`CommentRestController.java:117`、`:368`）。

---

## 4. paicoding-api 详解

包根：`com.github.paicoding.forum.api.model`。

### 4.1 包结构

| 包 | 内容 |
|---|---|
| `context` | `ReqInfoContext`、`ArticleEditionRequest`（文章版本上下文） |
| `entity` | `BaseDO`（`id`+`createTime`+`updateTime`，`@TableId(type = IdType.AUTO)`）、`BaseDTO` |
| `enums` | 50+ 业务枚举（见 4.3） |
| `event` | `ArticleMsgEvent`、`ConfigRefreshEvent`、`NotifyMsgEvent` |
| `exception` | `ForumException`、`ForumAdviceException`、`ExceptionUtil`、`NoVlaInGuavaException` |
| `openapi/user` | `OpenApiUserDTO`（开放接口对外用户模型） |
| `util/cdn` | `CdnUtil`、`CdnImgSerializer`（CDN 前缀拼接与序列化） |
| `vo` | 请求/响应模型，按域分子包 |

### 4.2 主要 DTO / VO 清单

**通用与分页**

| 类 | 说明 |
|---|---|
| `ResVo<T>` | 统一响应 `{status, result}` |
| `Status` | `{code, msg}`，`code=0` 表示成功 |
| `PageParam` | 页码 / 页大小 / offset（`DEFAULT_PAGE_NUM`、`DEFAULT_PAGE_SIZE`） |
| `PageVo<T>` | 总数 + 列表 |
| `PageListVo<T>` | 列表 + `hasMore` + `nextPage` |
| `NextPageHtmlVo` | `html` + `hasMore`，用于无限滚动 |

**文章与专栏**（`vo/article`、`vo/article/dto`）

| 类 | 说明 |
|---|---|
| `ArticlePostReq` | 文章发布/更新请求（`articleId`、`title`、`shortTitle`、`summary`、`content`、`categoryId`、`tagIds`、`columnId`、`urlSlug`） |
| `ArticleDTO` | 文章详情/列表模型（含 `author`、`authorName`、`authorAvatar`、`category`、`tags`、`urlSlug`） |
| `ArticleAdminDTO` / `ArticleEditionSummaryDTO` / `ArticleMetadataSnapshotDTO` | 后台与版本管理模型 |
| `ArticleSearchSnippetDTO` | 检索高亮片段 |
| `ColumnDTO` / `ColumnArticleDTO` / `ColumnArticlesDTO` / `ColumnArticleGroupDTO` / `ColumnReadmeDTO` | 专栏体系 |
| `CategoryDTO` / `TagDTO` / `TagSelectDTO` | 分类与标签 |
| `SimpleArticleDTO` / `SimpleColumnDTO` / `YearArticleDTO` | 轻量列表模型 |
| `PayConfirmDTO` / `ArticlePayInfoDTO` | 付费确认 |

**评论**（`vo/comment`）

| 类 | 说明 |
|---|---|
| `CommentSaveReq` | 评论保存请求（`articleId`、`parentCommentId`、`topCommentId`、`commentContent`、`highlight`、`skipAiTrigger`、`editionId`、`articleDetailId`） |
| `CommentAiStreamReq` / `HighlightAiStreamReq` / `HighlightAiStreamEvent` | @AI 机器人的 SSE 请求与事件 |
| `TopCommentDTO` / `SubCommentDTO` / `BaseCommentDTO` / `CommentAdminDTO` | 评论展示模型 |
| `HighlightDto` | 划线定位（`selectedText`、`textStart`、`textFingerprint`、`revision`、`anchoredDetailId`） |
| `SubCommentListVO` | 子评论分页 |

**用户**（`vo/user`、`vo/user/dto`）

| 类 | 说明 |
|---|---|
| `UserSaveReq` / `UserPwdLoginReq` / `UserZsxqLoginReq` / `UserInfoSaveReq` / `UserRelationReq` | 登录、注册、资料、关注请求 |
| `BaseUserInfoDTO` / `SimpleUserInfoDTO` / `UserStatisticInfoDTO` / `FollowUserInfoDTO` | 用户展示模型 |
| `UserActiveSessionDTO` / `UserLoginAuditDTO` / `UserShareRiskDTO` | 会话风控与登录审计 |
| `UserPayCodeDTO` / `ZsxqUserInfoDTO` / `OperatorAccountDTO` | 支付码、星球、运营账号 |
| `UserForbidReq` / `UserUnforbidReq` / `OperatorAccountCreateReq` / 若干 `Search*Req` | 后台管理请求 |

**其他域**：`vo/ai/config/**`（AI 配置）、`vo/banner/**`（`ConfigDTO`）、`vo/chat/**`（`ChatItemVo`、`ChatRecordsVo`、`ChatSessionItemVo`）、`vo/config/**`（`GlobalConfigDTO`、`NavbarConfigDTO`、`SensitiveWordConfigDTO`）、`vo/notify/**`（`NotifyMsgDTO`、`NotifyMsgEvent`）、`vo/pay/**`（`PayInfoDTO`）、`vo/rank/**`（`RankInfoDTO`、`RankItemDTO`）、`vo/recommend/**`（`CarouseDTO`、`SideBarDTO`、`RateVisitDTO`）、`vo/seo/**`（`Seo`、`SeoTagVo`）、`vo/shortlink/**`、`vo/statistics/**`、`vo/table/**`、`vo/wx/menu/**`（微信菜单 13 个模型）、`vo/wx/mini/**`（小程序 12 个模型）。

### 4.3 主要枚举

| 分组 | 枚举 |
|---|---|
| 内容状态 | `PushStatusEnum`、`ToppingStatEnum`、`CreamStatEnum`、`ArticleTypeEnum`、`ArticleReadTypeEnum`、`ArticleEventEnum`、`OfficalStatEnum`、`SourceTypeEnum` |
| 互动 | `OperateTypeEnum`、`OperateArticleEnum`、`DocumentTypeEnum`、`CollectionStatEnum`、`PraiseStatEnum`、`ReadStatEnum`、`CommentStatEnum`、`FollowTypeEnum`、`FollowStateEnum`、`FollowSelectEnum` |
| 用户 | `RoleEnum`、`LoginTypeEnum`、`LoginQrTypeEnum`、`LoginAuditEventEnum`、`UserSessionStateEnum`、`StarSourceEnum`、`UserAIStatEnum`、`UserAiStrategyEnum` |
| 专栏 | `ColumnStatusEnum`、`ColumnTypeEnum`、`ColumnArticleReadEnum`、`MovePositionEnum` |
| AI / 聊天 | `AISourceEnum`、`AiBotEnum`、`AiChatStatEnum`、`ChatAnswerTypeEnum`、`ChatSocketStateEnum`、`WsConnectStateEnum` |
| 其他 | `ConfigTagEnum`、`ConfigTypeEnum`、`NotifyStatEnum`、`NotifyTypeEnum`、`PayStatusEnum`、`ThirdPayWayEnum`、`ActivityRankTimeEnum`、`HomeSelectEnum`、`SidebarStyleEnum`、`SiteVisitStatisticsEnum`、`TagTypeEnum`、`YesOrNoEnum` |

### 4.4 对外契约要点

1. **响应统一**：所有 REST 返回 `ResVo`，业务失败不用 HTTP 5xx，而是 `status.code` 非 0（例如 `StatusEnum.FORBID_NOTLOGIN = 100_403_003`）。
2. **Long 精度**：`PaiWebConfig#configureMessageConverters`（`PaiWebConfig.java:89-98`）与 `JsonUtil.bigIntToStrsimpleModule()` 把所有 Long 序列化成字符串，前端按字符串处理 ID。
3. **错误码分段**：`StatusEnum` 注释明确「业务-状态-code」（`StatusEnum.java:4-23`），100 全局、200 文章、300 评论、400 用户。
4. **小程序契约独立**：`vo/wx/mini/**` 是小程序专用模型，不复用 Web 的 `ResVo` 包装语义（见 `WxMiniProgramRestController`）。

---

## 5. paicoding-service 详解

### 5.1 包结构

| 包 | 职责 |
|---|---|
| `article/{conveter,helper,repository,service}` | 文章、分类、标签、专栏；含 ES 检索子包 `service/search` |
| `chatai/{bot,config,constants,search,service}` | AI 聊天门面、机器人、供应商实现、Web 搜索 |
| `comment/{converter,repository,service}` | 评论与 `CommentEditionSupport`（版本/划线支持） |
| `config/{async,converter,es,property,repository,security,service}` | 站点配置、字典、ES 客户端配置、任务线程池、密码加密 |
| `image/{oss,repository,service}` | 图片上传策略（本地 / OSS / Rest）、图片尺寸缓存 |
| `notify/{config,help,repository,service}` | 站内通知、RabbitMQ 通知发送 |
| `openapi/oauth` | 开放平台静默登录 |
| `pay/{config,model,service}` | 支付抽象、微信支付三种下单方式、邮件支付 |
| `rank/{service}` | 用户活跃度积分与榜单 |
| `sensitive/service` | 敏感词后台管理与绕审服务 |
| `shortlink` | 短链生成与跳转记录 |
| `sidebar/service` | 首页/详情页侧边栏 |
| `sitemap` | sitemap.xml / robots.txt / llms.txt 数据 |
| `statistics` | PV/UV、请求计数、用户统计事件监听 |
| `table` | 「多维表格」AI 会话与异常 |
| `user` | 用户、注册、登录、会话、风控、足迹、关系、白名单、AI 配额 |
| `video` | 阿里云 VOD 上传鉴权与播放地址 |
| `constant` | `EsIndexConstant`、`EsFieldConstant` |
| `ServiceAutoConfig` | 组件扫描 + `@MapperScan`（8 个 mapper 包） |

### 5.2 领域服务清单

| 领域 | 类型 | 实现 | 说明 |
|---|---|---|---|
| 文章读 | `ArticleReadService` | `ArticleReadServiceImpl` | 详情、列表、按分类/标签/作者、统计；核心入口 `queryDetailArticleInfo`（`:117`）、`queryFullArticleInfo`（`:139`） |
| 文章写 | `ArticleWriteService` | `ArticleWriteServiceImpl` | `saveArticle`（`:92`）、`deleteArticle`（`:270`），事务内写 `article` + `article_detail` + `article_tag` 并发布事件 |
| 文章推荐 | `ArticleRecommendService` | `ArticleRecommendServiceImpl` | 详情页相关推荐 |
| 文章设置（后台） | `ArticleSettingService` | `ArticleSettingServiceImpl` | 后台增删改查、ES 重建、SEO/ slug 生成 |
| 文章版本 | `ArticleEditionService`（具体类，`@Service`） | 无独立 impl | 版本列表 / 详情 / 发布 / 撤回，由 `ArticleSettingRestController` 暴露（类声明见 `ArticleEditionService.java:24`） |
| 文章付费 | `ArticlePayService` | `ArticlePayServiceImpl` | 下单、轮询支付状态、回调 |
| 阅读权限 | `ArticleReadingAccess`（具体类，`@Service`） | 无独立 impl | `canReadFull(article, userId)`（`:20`）判断正文是否可读，用于 AI 上下文与试看控制 |
| SEO slug | `SlugGeneratorService`（具体类，`@Service`） | 无独立 impl | `generateSlugWithAI(title)`（`:71`），失败抛 `StatusEnum.UNEXPECT_ERROR`（`ArticleWriteServiceImpl.java:156-163`） |
| 检索 | `ArticleSearchService` | `ArticleSearchServiceImpl` | `enabled()`（`:84`）、`searchOnlineArticleIds`（`:107`）、`rebuildArticleIndex`（`:194`）、`syncArticle`（`:218`）、`deleteArticle`（`:241`） |
| 分类 / 标签 | `CategoryService`、`TagService`、`CategorySettingService`、`TagSettingService` | 对应 `*Impl` | 分类缓存 + 标签云缓存（`TagSettingServiceImpl.java:100-108`） |
| 专栏 | `ColumnService`、`ColumnSettingService` | 对应 `*Impl` | 专栏文章关系、分组、排序 |
| 评论 | `CommentReadService`、`CommentWriteService`、`CommentSettingService` | 对应 `*Impl` | 写评论 `saveComment`（`:60`）→ `addComment`（`:115`） |
| 评论版本支持 | `CommentEditionSupport`（具体类，`@Service`） | 无独立 impl | 绑定文章版本、校验评论可见性、生成 AI 上下文（`CommentRestController.java:89-93` 使用） |
| 聊天 | `ChatService`、`ChatServiceFactory`、`ChatHistoryService`、`AiBots`、`AiBotService`、`AiWebSearchService` | 多实现（见 5.4） | 供应商路由 + 流式/同步回调 |
| 配置 | `ConfigService`、`GlobalConfigService`、`DictCommonService`、`NavbarConfigService`、`WxMenuService` | 对应 `*Impl` | 站点动态配置与微信菜单 |
| 通知 | `NotifyService`、`RabbitmqService` | `NotifyServiceImpl`、`RabbitmqServiceImpl` | `NotifyMsgListener` 监听事件落库 |
| 支付 | `PayService`、`ThirdPayHandler`、`PayServiceFactory` | `OnlinePayServiceImpl`、`EmailPayServiceImpl` | 微信 H5/JSAPI/Native 集成在 `service/integration/wx/**` |
| 用户 | `UserService`、`RegisterService`、`LoginService`、`LoginAuditService`、`UserAiService`、`UserFootService`、`UserRelationService`、`UserTransferService` | 对应 `*Impl` | 会话、设备风控、足迹 |
| 白名单 | `AuthorWhiteListService`、`ZsxqWhiteListService` | 对应 `*Impl` | 免审作者、星球白名单 |
| 排行 | `UserActivityRankService` | `UserActivityRankServiceImpl` | 日榜/月榜（ZSet），监听 `UserActivityListener` |
| 统计 | `CountService`、`RequestCountService`、`UserStatisticService`、`StatisticsSettingService` | 对应 `*Impl` | Redis Hash 计数 + 定时落库 |
| 其他 | `SidebarService`、`SitemapService`、`ShortLinkService`、`ImageService`、`VideoService`、`SensitiveAdminService`、`SensitiveBypassService`、`SensitiveAiOptimizeService` | 各自实现（部分类名不同，如 `VideoService` → `AliVodServiceImpl`） | 侧边栏、站点地图、短链、图片、视频、敏感词后台 |
| 表格 AI | `TableAiService`、`TableAgentSession`、`TableException`（均为具体类） | —— | 「多维表格」AI 会话与限流 |

### 5.3 数据访问方式

**双轨并存：MyBatis-Plus 为主 + 手写 XML 为辅。**

- DAO 统一继承 `ServiceImpl<Mapper, DO>`，直接使用 `save` / `updateById` / `getById` / `getBaseMapper()`：
  `public class ArticleDao extends ServiceImpl<ArticleMapper, ArticleDO> { ... }`（`ArticleDao.java:54`）。
- 复杂 SQL 放在 `paicoding-service/src/main/resources/mapper/*.xml`（10 个文件：`ArticleMapper.xml`、`ArticleTagMapper.xml`、`ColumnArticleMapper.xml`、`CommentMapper.xml`、`NotifyMsgMapper.xml`、`QueryCountMapper.xml`、`UserAiMapper.xml`、`UserFootMapper.xml`、`UserLoginAuditMapper.xml`、`UserRelationMapper.xml`）。
- `@MapperScan` 在 `ServiceAutoConfig.java:13-22` 显式列出 8 个包，新增域必须补进这个列表。
- 实体统一继承 `BaseDO`（`id` 自增、`createTime`、`updateTime`），字段映射用 `mybatis-plus.configuration.map-underscore-to-camel-case: true`（`application.yml:99-101`）。
- 分页通过 `PageParam` 计算 offset，DAO 用 `LIMIT #{offset}, #{size}` 手写（见 `ArticleMapper.xml`）。
- 乐观/悲观锁局部使用：`ArticleDao.getBaseMapper().selectForUpdateById(...)` 用于「已启用版本管理的文章不允许直接覆盖」（`ArticleWriteServiceImpl.java:103-106`）。

### 5.4 AI 供应商实现（chatai）

| 供应商 | 实现类 | 配置键 |
|---|---|---|
| OpenAI / ChatGPT | `ChatGptAiServiceImpl`、`ChatGptIntegration` | `chatgpt.conf.CHAT_GPT_3_5.keys`、`apiHost`（`application-ai.yml:53-69`） |
| 智谱 | `ZhipuAiServiceImpl`、`ZhipuCodingAiServiceImpl` | `zhipu.apiSecretKey`、`zhipu.model`、`zhipu.coding.*`（`application-ai.yml:38-50`） |
| 讯飞星火 | `XunFeiAiServiceImpl` | `xunfei.*`（`application-ai.yml:78-84`） |
| 阿里通义 | `AliAiServiceImpl` | `ali.model`（`application-ai.yml:34-35`） |
| DeepSeek | `DeepSeekChatServiceImpl` | `deepseek.apiKey`、`deepseek.model`（`application-ai.yml:86-90`） |
| 豆包 | `DoubaoAiServiceImpl`、`DoubaoConfig` | `doubao.api-key`、`doubao.end-point`（`application-ai.yml:92-95`） |
| 演示 | `PaiAiDemoServiceImpl` | `ai.source` 中 `PAI_AI`（`application-ai.yml:19-25`） |

统一入口是 `AiBots`（`chatai/bot/AiBots.java`）：`triggerStream(...)` / `triggerSync(...)` 两个方法同时承载「流式增量」与「一次性结果」，`CommentRestController` 的 SSE 接口直接调用它们（`CommentRestController.java:263`、`:383`）。

### 5.5 缓存与检索

**缓存分三层**

| 层 | 机制 | 例子 |
|---|---|---|
| 本地 | Caffeine（`caffeineCacheManager`，5 分钟过期） | 文章侧边栏 `sideBar_{articleId}`，文章事件到来时主动 evict（`ArticleSearchSyncListener.java:32-33`） |
| Redis | `RedisClient`（key 前缀 `pai_`） | 会话 `user_sessions:*`、`session_meta:*`、统计 Hash、活跃度 ZSet、白名单 Set |
| 页面 | Thymeleaf 片段渲染后由前端缓存 DOM | 无限滚动只请求 HTML 片段 |

**Elasticsearch**

- 客户端 Bean 名 `restHighLevelClient`，仅在 `elasticsearch.open` 存在时创建（`ElasticsearchConfig.java:36`、`:83`）。
- 索引名由 `elasticsearch.article-index` 控制，默认 `paicoding_article_v1`；常量同值 `EsIndexConstant.ES_INDEX_ARTICLE`（`EsIndexConstant.java:16`）。
- 查询用**手写 JSON DSL** 通过低层 `RestClient` 发送，未使用 `QueryBuilders`：`ArticleSearchServiceImpl` 里 `buildSearchBody(...)` + `search(...)`（`:257`）。
- 设计原则写在类注释：「ES 只负责召回和排序，文章展示数据仍回源 MySQL」（`ArticleSearchServiceImpl.java:49-51`）。
- 增量同步：`ArticleSearchSyncListener#onArticleEvent`（`:25`）用 `@TransactionalEventListener + @Async`，事务提交后同步索引；`DELETE` 事件走 `deleteArticle`。
- 索引缺失时的「冷启动补数据」用 Redis 分布式锁 + 一次性标记（`ArticleSearchServiceImpl.java:78-81`、`:746-767`），锁 key 通过 `RedisClient.setStrIfAbsentWithExpire` 抢占。

---

## 6. paicoding-web 详解

### 6.1 启动流程（真实类与方法）

启动类：`com.github.paicoding.forum.web.QuickForumApplication`（`QuickForumApplication.java:47`）。

| 步骤 | 位置 | 行为 |
|---|---|---|
| 1 | `main` `:83-86` | `DotenvUtil.load()` 先加载 `.env` / `.env.local`，再 `SpringApplication.run(...)` |
| 2 | 类注解 `:42-46` | `@EnableAsync`、`@EnableScheduling`、`@EnableCaching`、`@ServletComponentScan`、`@SpringBootApplication` |
| 3 | `addInterceptors` `:64-66` | 注册 `GlobalViewInterceptor` 拦截 `/**` |
| 4 | `configureHandlerExceptionResolvers` `:69-71` | 把 `ForumExceptionHandler` 插到解析器链首位（`resolvers.add(0, ...)`） |
| 5 | `addResourceHandlers` `:78-81` | 解决 Knife4j `/doc.html`、`/webjars/**` 404 |
| 6 | `customServerPortTomcatConnectorCustomizer` `:93-103` | **仅 dev**：`SocketUtil.findAvailableTcpPort(8000, 10000, webPort)`，8080 被占用时自动换端口 |
| 7 | `registerLocalHostRefresh` `:105-108` | 把 `GlobalViewConfig` 注册进 `DynamicConfigContainer`，配置刷新时同步本机 host |
| 8 | `run` `:110-117` | 设置 `JacksonTypeHandler` 的 `ObjectMapper`；`syncLocalHost()`；打印「启动成功，点击进入首页」 |
| 9 | `syncLocalHost` `:119-130` | 若 `view.site.host` 为空或指向 127.0.0.1 / localhost / 0.0.0.0，则改写成实际端口 |

加载顺序补充：`ForumDataSourceInitializer`（`config/init/ForumDataSourceInitializer.java:34`）在数据源就绪时判断库是否存在并触发建库；建表/初始化数据由 Liquibase 读取 `classpath:liquibase/master.xml`（`application.yml:41-43`）。

### 6.2 配置装配

`application.yml:28-29` 用 `spring.config.import` 串联 10 个配置文件：

```
application-dal.yml, application-web.yml, application-config.yml, application-image.yml,
application-email.yml, application-rabbitmq.yml, application-ai.yml, application-pay.yml,
application-login.yml, application-vod.yml
```

其中 `application.yml` / `application-config.yml` / `application-email.yml` 在 `src/main/resources`（所有环境共享），其余在 `src/main/resources-env/{dev,test,pre,prod}/`（由 Maven profile 的 `${env}` 目录过滤复制，见 `pom.xml:187-231`）。

### 6.3 Controller 接口清单

#### 6.3.1 前台页面（返回视图，`@Controller`）

| 路径 | 类 / 方法 | 视图 |
|---|---|---|
| `/`、`/index`、`/login` | `IndexController#index`（`front/home/IndexController.java:22-28`） | `views/home/index` |
| `/article/detail/{articleId}` | `ArticleViewController#detail`（`:175`） | `views/article-detail/index` 或 301 到 slug |
| `/article/detail/{articleId}/{urlSlug}` | `ArticleViewController#detailWithSlug`（`:148`） | 301 到 `/{urlSlug}` |
| `/article/edit` | `ArticleViewController#edit`（`:108`，`@Permission(LOGIN)`） | `views/article-edit/index` |
| `/article/payConfirm` | `ArticleViewController#payConfirm`（`:309`） | —— |
| `/article/category/{category}`、`/article/tag/{tag}` | `ArticleListViewController`（`:42`、`:61`） | `views/article-category-list/index`、`views/article-tag-list/index` |
| `/article/{urlSlug}` | `ArticleSlugViewController`（`:35`，正则 `[a-z0-9][a-z0-9-]*`） | 详情页 |
| `/column`、`/column/list`、`/column/{columnKey}`、`/column/{columnKey}/{section}`、`/column/{columnKey}/{articleSlug}` | `ColumnViewController`（`:95`、`:114`、`:157`、`:184`、`:200`） | `views/column-home/index`、`views/column-detail/index` |
| `/search` | `SearchViewController`（`:32`） | `views/article-search-list/index` |
| `/user/home`、`/user/{userId}`、`/user/pay` | `UserViewController`（`:68`、`:100`、`:211`） | `views/user/index` |
| `/notice/{type}` | `NoticeViewController`（`:32`） | `views/notice/index` |
| `/chat`、`/chat/home` | `ChatViewController`（`:25`） | `views/chat-home/index` |
| `/rank/{time}` | `RankController#rank`（`front/rank/RankController.java:34`） | `views/rank/index` |
| `/sitemap`、`/sitemap.xml`、`/robots.txt`、`/llms.txt`、`/sitemap/refresh` | `SiteMapController`（`:28`、`:34`、`:46`、`:52`、`:58`） | 文本/XML 响应 |

#### 6.3.2 前台数据接口（`@RestController`）

| 分组 | 路径 | 类 |
|---|---|---|
| 文章 | `GET /article/api/data/detail/{articleId}`、`/article/api/recommend`、`POST /article/api/generateSummary`、`GET /article/api/tag/list`、`/article/api/category/list`、`/article/api/favor`、`POST /article/api/post`、`/article/api/delete` | `ArticleRestController`（`:54`，方法见 `:87`、`:111`、`:128`、`:138`、`:151`、`:174`、`:205`、`:232`） |
| 文章列表 | `GET /article/api/list/data/category/{category}`、`/article/api/list/category/{category}`、`/article/api/list/tag/{tag}` | `ArticleListRestController`（`:24`、`:40`、`:60`、`:82`） |
| 文章付费 | `/article/api/pay/toPay`、`/paying`、`/callback` | `ArticlePayRestController`（`:30`、`:46`、`:63`、`:79`） |
| 专栏 | `GET /column/api/list`、`/column/api/menu/{column}` | `ColumnRestController`（`:22`、`:37`、`:57`） |
| 评论 | `GET /comment/api/context`、`/list`、`POST /post`、`/highlightComment`、`/relocateHighlight`、`POST /highlightAiStream`（SSE）、`POST /commentAiStream`（SSE）、`GET /listTopComment`、`/articleCommentsHtml`、`/listPageHtml`、`/subComments`、`/delete`、`/favor` | `CommentRestController`（`:63`，方法见 `:88`、`:114`、`:132`、`:173`、`:197`、`:208`、`:326`、`:419`、`:434`、`:635`、`:672`、`:694`、`:708`） |
| 搜索 | `GET /search/api/hint`、`/search/api/list` | `SearchRestController`（`:27`、`:42`、`:57`） |
| 通知 | `/notice/api/list`、`/items`、`/notifyToSelf`、`/notifyToAll` | `NoticeRestController`（`:35`、`:67`、`:82`、`:116`、`:128`） |
| 用户 | `POST /user/api/saveUserRelation`、`/saveUserInfo`、`GET /user/api/articleList`、`/followList` | `UserRestController`（`:32`、`:57`、`:71`、`:89`、`:106`） |
| 用户迁移 | `POST /user/api/transfer/userPwd`、`/user/api/transfer/zsxq` | `UserTransferController`（`:26`、`:42`、`:50`） |
| 登录 | `POST /login/username`、`POST /login/register`、`/logout`、`/login/zsxq` | `LoginRestController`（`:45`、`:67`、`:83`、`:102`） |
| 微信 | `WxLoginController`、`WxCallbackRestController`、`PaiSmartWechatQrGatewayController`、`PaiResumeWechatQrGatewayController` | `front/login/wx/**` |
| 知识星球 | `ZsxqLoginController` | `front/login/zsxq/controller` |
| 短链 | `POST /sol/url`、`GET /sol/{shortCode}`、`GET /sol/gen` | `ShortLinkController`（`:29`、`:41`、`:53`、`:59`） |
| 图片 | `/image/upload`、`/image/qrscan`、`/image/save`（同时挂 `admin/image/`、`api/admin/image/`） | `ImageRestController`（`:29`、`:43`、`:62`、`:80`） |
| 视频 | `POST /video/upload/auth`、`/video/upload/refresh`、`GET /video/play/url`、`GET /video/play/redirect` | `VideoRestController`（`:17`、`:23`、`:29`、`:34`）、`VideoPlayController`（`:16`、`:22`） |
| 聊天 | `GET /chat/api/listSession`、`/chat/api/syncHistory`、`/chat/api/updateSession` | `ChatRestController`（`:88`、`:107`、`:120`） |
| 小程序 | `POST /mini/api/auth/login`、`/auth/login/pwd`、`/auth/logout`、`GET /mini/api/user/me` … 共 20+ 个端点 | `WxMiniProgramRestController`（`:88`、`:125`…`:506`） |
| 开放平台 | `GET /openapi/login/loginByToken` | `SilentLoginOpenApi`（`:16`、`:25`） |
| 其他 | `DictCommonController`、`TableRestController`、`TestController`（`/test/**` 调试用）、`HealthServlet`（`/check`，`front/test/rest/HealthServlet.java:14`） | —— |

#### 6.3.3 后台接口（`web/admin/rest`，双前缀 `/api/admin/**` 与 `/admin/**`）

| 前缀 | 类 | 主要端点 |
|---|---|---|
| `/api/admin`、`/admin` | `AdminLoginController`（`:34`） | `login`、`isLogined`、`probe`、`info`、`logout` |
| `.../article/` | `ArticleSettingRestController`（`:41`） | `edition/list`、`edition/save`、`edition/withdraw`、`save`、`update`、`operate`、`delete`、`detail`、`list`、`search/rebuild`、`query`、`generate/seo`、`generate/slug`、`update/slug` |
| `/admin/article/slug` | `ArticleSlugMigrationController`（`:24`） | `migrate`、`regenerate`、`count` |
| `.../column/` | `ColumnSettingRestController`（`:53`） | 30+ 端点：专栏、分组、文章排序（`sortColumnArticleApi`、`moveColumnArticleOrGroup`） |
| `.../category/`、`.../tag/`、`.../comment/`、`.../config/`、`.../global/config/`、`.../statistics/`、`.../user/`、`.../sensitive/`、`.../wx/menu/`、`.../ai/config/` | 各自的 `*SettingRestController` / `*AdminRestController` | 分类、标签、评论、配置、统计、用户（`forbid`/`unforbid`/`session`/`share-risk`）、敏感词、微信菜单、AI 配置 |
| `/api/admin/author/whitelist`、`/api/admin/zsxq/whitelist` | `AuthorWhiteListController`（`:25`）、`ZsxqWhiteListController`（`:27`） | 免审作者、星球白名单增删查 |

### 6.4 鉴权与拦截

| 组件 | 位置 | 作用 |
|---|---|---|
| `@Permission(role=...)` | `core/permission/Permission.java:12` | 方法或类级声明；未标注等价 `UserRole.ALL` |
| `GlobalViewInterceptor#preHandle` | `web/hook/interceptor/GlobalViewInterceptor.java:43` | 读 `@Permission`；`ALL` 时顺便上报活跃度（`:58`）；未登录访问 REST 返回 `StatusEnum.FORBID_NOTLOGIN` JSON（`:63-70`）；访问 `/admin/**` 未登录重定向 `/admin`（`:71-72`）；角色不匹配返回 403（`:79-84`） |
| `GlobalViewInterceptor#postHandle` | 同上 `:90` | 非 200 状态时重建登录态再注入 `global` 模型（注释里标明已知缺陷，见第十四章） |
| `ReqRecordFilter` | `web/hook/filter/ReqRecordFilter.java:55` | `@WebFilter(urlPatterns="/*")`；构建 `ReqInfo`、CORS、traceId、设备指纹、PV/UV 异步统计；`finally` 中 `MdcUtil.clear()` + `ReqInfoContext.clear()`（`:110-112`） |
| `GlobalInitService#initLoginUser` | `web/global/GlobalInitService.java:118` | 先读小程序 `Authorization: Bearer` / `X-Pai-Token`（`:144-160`），再回退 Cookie `SESSION_KEY`；会话失效时删 Cookie（`:139`） |
| `OpenApiFilter` / `CanonicalUrlRedirectFilter` | `web/hook/filter/**` | 开放接口 IP 白名单校验、SEO canonical 重定向 |
| `WxCallbackSignatureTest` 对应的签名校验 | `front/login/wx/callback` | 微信回调签名验证 |

会话实现：`UserSessionHelper#genSession`（`UserSessionHelper.java:155`）签发 JWT 并写入 Redis（`RedisClient.setStrWithExpire(token, userId, expireSeconds)`，`:173`），key 前缀 `user_sessions:`（`:56`）+ 全局 `pai_`；`logout`（`:234`）删除会话并记录原因。

### 6.5 静态资源与前端对接

- 模板与静态资源在 `paicoding-ui` 模块，web 模块通过 classpath 自动加载，无需额外配置。
- 本地图片上传目录通过 `spring.web.resources.static-locations` 追加（`application-image.yml:15-22`），同时兼容 Windows `file:///d:` 与 Unix `file:`。
- 页面提交流程：模板里内联 JS 调用 `/article/api/...`，返回 `ResVo`；分页滚动调用 `loadMore(...)`（`static/js/biz/loadMore.js`），接口返回 `NextPageHtmlVo.html` 片段后直接插入 DOM（示例见 `views/home/index.html:64`）。
- 全局变量 `global` 由 `GlobalInitService#globalAttr()`（`:66`）注入，模板中通过 `th:replace="components/layout/header :: head(...)"` 等片段共享。

---

## 7. 前端详解

### 7.1 paicoding-ui（Web 前端）

**技术栈**：Thymeleaf 服务端渲染；静态资源使用「原生 JS + jQuery 插件」，**没有 npm/webpack/vite 构建**（模块 `pom.xml` 只有 thymeleaf 依赖，`paicoding-ui/pom.xml:14-19`）。

| 目录 | 内容 |
|---|---|
| `templates/views/**` | 业务页面，约定「页面/index.html 为主页面，页面/模块/xxx.html 为子模块」（`docs/前端工程结构说明.md:5-23`） |
| `templates/components/**` | 公共片段：`layout/header`、`layout/footer`、`layout/navbar`、`article/article-card`、`comment/*`、`side/*`、`notice/*`、`user/user-card` |
| `templates/error/403|404|500.html` | 错误页，由 `ForumExceptionHandler#getErrorPage` 选择（`ForumExceptionHandler.java:138-150`） |
| `static/css/{common,global,views,components,three}` | 分级样式 |
| `static/js/{lib,biz}` | `lib` 为第三方库（jQuery、Bootstrap、marked、KaTeX、STOMP、SockJS、jsQR…）；`biz` 为业务脚本 |
| `static/editormd/**` | Editor.md 富文本/Markdown 编辑器 |
| `static/vendor/tabulator/6.3.1/**` | 表格组件 |
| `static/aliyun-vod/lib/**` | 阿里云点播 Web 上传 SDK |

业务脚本清单（`static/js/biz`）：`forum.js`（全局初始化）、`login.js`、`comment.js`、`highlightcomment.js`、`ai-comment.js`、`selection.js`、`toc.js`、`loadMore.js`、`toolaction.js`、`article-editions.js`、`article-tables.js`、`table-model.js`、`editor-image-resize.js`、`comment-markdown.js`、`select2.zh_CN.js`。

**页面路由与后端映射**（示例）：

| 页面 | 模板 | 对应 Controller |
|---|---|---|
| 首页 | `views/home/index.html` | `IndexController` |
| 文章详情 | `views/article-detail/index.html` | `ArticleViewController#detail` |
| 文章编辑 | `views/article-edit/index.html` | `ArticleViewController#edit` |
| 分类/标签列表 | `views/article-category-list/index.html`、`views/article-tag-list/index.html` | `ArticleListViewController` |
| 搜索 | `views/article-search-list/index.html` | `SearchViewController` |
| 专栏首页/详情 | `views/column-home/index.html`、`views/column-detail/index.html` | `ColumnViewController` |
| 通知 | `views/notice/index.html` | `NoticeViewController` |
| 个人主页 | `views/user/index.html` | `UserViewController` |
| 排行榜 | `views/rank/index.html` | `RankController` |
| AI 聊天 | `views/chat-home/index.html` | `ChatViewController` |
| 登录 | `views/login/wx.html`、`views/login/code.html` | 首页路由 `/login` |

**构建方式**：随 Maven 打包（资源模块），无独立构建命令；开发期依赖 `spring-boot-devtools` 热部署与 `spring.thymeleaf.cache: false`（`resources-env/dev/application-web.yml:12`）。

### 7.2 paicoding-miniapp（微信小程序）

**技术栈**：微信原生小程序（`componentFramework: glass-easel`，`app.json:3`），UI 组件库 `tdesign-miniprogram`，富文本 `mp-html`（`package.json`）。

| 目录 | 内容 |
|---|---|
| `app.json` | 10 个页面 + 2 个 tabBar（文章 / 我的）+ `subPackages`（`skills` 独立分包） |
| `pages/index` | 首页文章流 |
| `pages/detail` | 文章详情 |
| `pages/search` | 搜索 |
| `pages/profile`、`pages/profile-edit` | 个人中心与资料编辑 |
| `pages/following`、`pages/my-articles`、`pages/collection`、`pages/history` | 关注、我的文章、收藏、浏览历史 |
| `pages/login` | 强制登录页 |
| `components/article-card`、`components/empty-state` | 复用组件 |
| `skills/article-search` | 微信 AI 模式可调用的「文章搜索/详情」技能（`app.json:48-64`） |
| `utils/config.js` | `API_BASE_URL.develop` 等环境地址 |

**与后端对接**：只调用 `/mini/api/**`（`WxMiniProgramRestController.java:88`），鉴权走 `Authorization: Bearer <token>`（`WxMiniProgramAuthService.java:40-41`），后端在 `GlobalInitService#findSessionFromHeader` 中解析（`:144-160`）。小程序不使用 Cookie。

**构建 / 发布**：无 npm build（`package.json` 只声明依赖）；用微信开发者工具打开工程目录，`project.config.json` 控制 appid 与域名校验。本地联调与发布检查脚本：

```bash
# 本地接口冒烟（只读校验，不修改仓库）
RUN_API_SMOKE=true BASE_URL=http://127.0.0.1:8080 ../scripts/preflight-miniapp.sh
# 本地后端 + API smoke 一键（脚本自行启动/关闭后端）
../scripts/run-miniapp-local-e2e.sh
```

（来源：`paicoding-miniapp/README.md:12-22`。）

---

## 8. 端到端核心链路

### 8.1 链路一：用户名密码登录 → 发文章 → 进审核/上线 → 列表与检索

**Step 1｜登录**

1. 前端 POST `/login/username`（`LoginRestController.java:45`）。
2. `LoginServiceImpl#loginByUserPwd`（`LoginServiceImpl.java:126`）：
   - `userDao.getUserByUserName(username)` 查用户，不存在记审计并抛 `StatusEnum.USER_NOT_EXISTS`（`:127-131`）。
   - `userPwdEncoder.match(password, user.getPassword())` 校验；失败记审计并抛 `StatusEnum.USER_PWD_ERROR`（`:133-138`）。
   - `userAiService.initOrUpdateAiInfo(...)` 兼容历史数据（`:142`）。
   - `userSessionHelper.genSession(userId, username, LoginTypeEnum.USER_PWD.getType())`（`:146`）。
3. `UserSessionHelper#genSession`（`UserSessionHelper.java:155`）签发 JWT 并把 `token → userId` 写入 Redis（`:173`）。
4. Controller 写 Cookie：`response.addCookie(SessionUtil.newCookie(LoginService.SESSION_KEY, session))`（`LoginRestController.java:52`），并附加风控提示（`:54-57`）。

**Step 2｜发文章**

1. `POST /article/api/post`（`ArticleRestController.java:205`，`@Permission(role = UserRole.LOGIN)`）。
2. `ArticleWriteServiceImpl#saveArticle`（`ArticleWriteServiceImpl.java:92`）：
   - `ArticleConverter.toArticleDo(req, author)` 转实体。
   - `resolveArticleUrlSlug(req)`（`:125`）生成 SEO slug：显式传入则校验（`UrlSlugUtil.isValidSlug` 且非纯数字，`:180-182`），否则调 `slugGeneratorService.generateSlugWithAI(title)`（`:156-163`），并循环去重（`generateUniqueArticleSlug`，`:165-178`）。
   - `imageService.mdImgReplace(content)` 处理 Markdown 图片。
   - 非管理员/非白名单作者时 `recordSensitiveHits(...)`（`:96-98`、`:297-305`）。
   - `transactionTemplate.execute(...)` 内判断是否可以更新（`:99-122`）。
3. 新建走 `insertArticle`（`:192-224`）：
   - `needToReview(article)` 为真则状态置 `PushStatusEnum.REVIEW`（`:194-197`、`:293-295`）。
   - `IdUtil.genId()` 生成主键 → `articleDao.saveOrUpdate`（`:201-203`）。
   - `articleDao.saveArticleContent(articleId, content)` 写 `article_detail`（`:206`）。
   - `articleTagDao.batchSave(articleId, tags)`（`:209`）。
   - `userFootService.saveOrUpdateUserFoot(ARTICLE, articleId, userId, userId, READ)` 让作者自己出现在「我的阅读」（`:212`）。
   - 发布 `ArticleMsgEvent(CREATE)`，并按状态发布 `ONLINE` 或 `REVIEW`（`:216-222`）。
4. Controller 回填 `articleId` 与 `urlSlug`（`ArticleRestController.java:211-221`），前端跳详情页。

**Step 3｜审核与上线**

- 审核动作由后台 `GET /api/admin/article/operate`（`ArticleSettingRestController.java:110`）触发，本质是改 `article.status`。
- 作者/运营豁免逻辑集中在 `canBypassArticlePublishModeration`（`ArticleWriteServiceImpl.java:323-330`）：`UserRole.hasAdminPermission(role)` 或 `articleWhiteListService.authorInArticleWhiteList(authorId)`。

**Step 4｜列表**

- 首页：`GET /` → `IndexController#index`（`IndexController.java:22`）→ `IndexRecommendHelper#buildIndexVo`（`IndexRecommendHelper.java:52`）聚合分类、轮播、文章列表、侧边栏、登录统计。
- 分类分页：`GET /article/api/list/category/{category}`（`ArticleListRestController.java:60`）→ `ArticleReadServiceImpl#queryArticlesByCategory`（`ArticleReadServiceImpl.java:186`）→ 渲染 `views/article-category-list/article/list` 片段返回 `NextPageHtmlVo`。

**Step 5｜检索（ES 召回 + MySQL 回源）**

1. `GET /search/api/list`（`SearchRestController.java:57`）。
2. `ArticleSearchServiceImpl#searchOnlineArticleIds`（`:107`）只查「已上线」文档（`onlineFilters()`），字段权重覆盖 `title`、`shortTitle`、`summary`、`content`。
3. 拿到 id 列表后回 MySQL 组装 `ArticleDTO`（类注释 `:49-51`）。
4. 索引如何保持最新：文章事件 → `ArticleSearchSyncListener#onArticleEvent`（`:25`）→ `syncArticle(articleId)`（`:218`）或 `deleteArticle(articleId)`（`:241`）。

### 8.2 链路二：文章详情 → 评论 → 点赞/收藏

**Step 1｜详情**

1. `GET /article/detail/{articleId}`（`ArticleViewController.java:175`）：先查专栏关系 `columnService.getColumnArticleRelation(articleId)`，若是专栏文章则 301 到 `/column/{key}/{section}`（`:209-226`）。
2. 普通文章：`articleService.queryFullArticleInfo(articleId, loginUserId)`（`:198`），有 `urlSlug` 时 301 到 `/{urlSlug}`（`:199-201`），否则渲染详情页。
3. JSON 版详情：`GET /article/api/data/detail/{articleId}`（`ArticleRestController.java:87`）额外把 Markdown 转 HTML（`MarkdownConverter.markdownToHtml`，`:93`）并补作者昵称/头像（`:97-99`）。

**Step 2｜发评论**

1. `POST /comment/api/post`（`CommentRestController.java:132`，需登录）。
2. 校验 `articleId` 与文章存在（`:135-141`），`StringEscapeUtils.escapeHtml3` 转义（`:145`），设置 `userId`（`:144`）。
3. `CommentWriteServiceImpl#saveComment`（`:60`）：先 `sensitiveService.contains(...)`（`:61`）；`commentId` 为空走 `addComment`（`:115-147`）：
   - `editionSupport.prepare(req)` 绑定文章版本；
   - `getParentCommentUser` 校验父评论（`:118`）；
   - `commentDao.save(commentDO)`（`:126`）；
   - `userFootWriteService.saveCommentFoot(...)` 写两条足迹（`:133`）；
   - `aiBotTrigger(...)` 触发 @AI 机器人（`:136-138`）；
   - 发布 `NotifyMsgEvent(COMMENT)` 与 `REPLY`（`:141-145`）。
4. Controller 重新渲染评论整块 HTML 返回（`:149-162`），前端整体替换。

**Step 3｜划线 AI 流式回复**

1. `POST /comment/api/highlightAiStream`（`CommentRestController.java:208`），`produces = text/event-stream`，`SseEmitter` 超时 3 分钟（`:212`）。
2. 解析机器人：先看 `req.getBot()`，失败则从文本里找 `@昵称`（`parseAiBotFromContent`，`:458-466`）。
3. 先保存用户划线评论（`saveHighlightUserComment`，`:517-527`），再 `aiBots.triggerStream(...)`（`:263`），增量回调里用 `sentLength` 做「只发增量」（`:278-282`），结束判定 `isAiAnswerFinished`（`:493-497`）。
4. 结束时 `saveAiHighlightReply` 落库机器人回复（`:299`、`:529-545`）。

**Step 4｜点赞/收藏**

1. `GET /article/api/favor?articleId=&type=`（`ArticleRestController.java:174`）或 `GET /comment/api/favor?commentId=&type=`（`CommentRestController.java:708`）。
2. `OperateTypeEnum.fromCode(type)` 解析操作类型，非法直接失败（`ArticleRestController.java:178-181`）。
3. `UserFootServiceImpl#favorArticleComment`（`:91-137`）：
   - 查足迹 → 无则插入、有则按位更新（`setUserFootStat`，`:160`）；
   - 幂等：`dbChanged == false` 直接返回（`:114-117`）；
   - 点赞且 RabbitMQ 开启 → 走 MQ（`CommonConstants.EXCHANGE_NAME_DIRECT` / `QUERE_KEY_PRAISE`，`:128-133`）；否则走 Spring 事件 `MsgNotifyHelper.publish(...)`（`:135`）。
4. 计数更新由 `UserStatisticEventListener` 消费事件，写 Redis Hash（`UserStatisticEventListener.java:42-81`）。

### 8.3 链路三：小程序登录与内容浏览

1. `wx.login()` 拿 `code` → `POST /mini/api/auth/login`（`WxMiniProgramRestController.java:125`）。
2. `WxMiniProgramAuthService#login`（`:88`）调用微信 `code2Session`（`WxMiniCode2SessionRes`，`:396`），本地 mock 受 `PAICODING_WX_MINI_MOCK_ENABLED` 控制（`application-login.yml:17-20`）。
3. 返回 `WxMiniLoginRes`（含 token），后续请求带 `Authorization: Bearer <token>`。
4. 后端 `GlobalInitService#findSessionFromHeader` 仅在 `/mini/api` 前缀下读取该头（`:144-165`），因此 Web Cookie 与小程序 Token 互不干扰。
5. 内容接口：`GET /mini/api/articles`、`/articles/{articleId}`、`/search`、`POST /articles/{articleId}/favor` 等（`WxMiniProgramRestController.java:251`、`:260`、`:299`、`:338`）。
6. 生产环境 fail-fast：`validateProductionConfig()`（`WxMiniProgramAuthService.java:76`）在 pre/prod 校验 AppID/Secret 与 mock 开关。

---

## 9. 数据模型与存储

### 9.1 MySQL 表结构（核心表）

建表脚本演进：`init_schema_221209.sql`（初版 18 张表）→ `init_schema_230414.sql`（重写含 `DATABASECHANGELOG`）→ 后续 30+ 个 `update_schema_*.sql`。全部通过 `liquibase/changelog/000_initial_schema.xml` 以 `sqlFile` 方式挂载（首个 changeSet 见 `000_initial_schema.xml:11`），入口 `liquibase/master.xml:8`。

| 表 | 说明 | 关键字段（据 `init_schema_221209.sql` / `init_data_230415.sql`） |
|---|---|---|
| `article` | 文章主表 | `id`、`user_id`、`article_type`、`title`、`short_title`、`picture`、`summary`、`category_id`、`source`、`source_type`、`status`（`PushStatusEnum`）、`topping_stat`、`cream_stat`、`deleted`、`url_slug`、`current_edition_id` |
| `article_detail` | 文章正文 | `article_id`、`content`、`deleted` |
| `article_edition` | 文章版本（新增） | 见 `update_schema_261113_article_edition.sql:14` |
| `article_tag` | 文章-标签关联 | `article_id`、`tag_id` |
| `article_pay_record` | 文章付费记录 | 见 `update_schema_241029.sql:9` |
| `category` | 分类 | `category_name`、`rank`、`status` |
| `tag` | 标签 | `tag_name`、`tag_type` |
| `column_info` | 专栏/教程 | `column_name`、`author`、`state`（`ColumnStatusEnum`）、`url_slug`、`type` |
| `column_article` | 专栏-文章关系 | `column_id`、`article_id`、`section`、`rank` |
| `column_article_group` | 专栏分组 | 见 `update_schema_241217.sql:2` |
| `comment` | 评论 | `article_id`、`user_id`、`content`、`parent_comment_id`、`top_comment_id`、`deleted`、`highlight_info`、`edition_id`、`article_detail_id` |
| `user` | 用户账号 | `third_account_id`、`user_name`、`password`、`role`、`login_type` |
| `user_info` | 用户资料 | `user_id`、`user_name`、`photo`、`ip`、`region` |
| `user_relation` | 关注关系 | `user_id`、`follow_user_id`、`follow_stat` |
| `user_foot` | 足迹（读/赞/藏/评） | `document_id`、`document_type`、`document_user_id`、`read_stat`、`praise_stat`、`collection_stat`、`comment_stat` |
| `user_ai` | AI 配额与星球信息 | `user_id`、`star_number`、`invite_code`、`star_expire_time`、`state` |
| `user_ai_history` | AI 对话历史 | 见 `update_schema_230626.sql:21` |
| `user_login_audit` | 登录审计（新增） | 见 `update_schema_260423.sql:1` |
| `user_active_session` | 活跃会话（新增） | 见 `update_schema_260423.sql:25` |
| `user_share_risk_account` | 共享账号风控（新增） | 见 `update_schema_260512.sql:1` |
| `config` | 站点配置 | `config_key`、`config_value`、`type`、`extra` |
| `global_conf` | 全局配置（JSON） | 见 `update_schema_230628.sql:1` |
| `dict_common` | 通用字典 | —— |
| `notify_msg` | 站内通知 | `related_id`、`notify_type`、`notify_user_id`、`state` |
| `read_count` | 阅读计数快照 | —— |
| `request_count` | 请求计数（PV/UV） | —— |
| `short_link` / `short_link_record` | 短链与访问记录 | 见 `update_schema_250213.sql:2`、`:14` |
| `image_dimension` | 图片尺寸缓存 | 见 `update_schema_260709.sql:5` |

> 注意：`banner` 表存在于 `init_schema_221209.sql:62`，后续被 `config` + `DictCommon` 方案取代，代码中 `banner` 相关实体已被 `ConfigDO` / `DictCommonDO` 替代。

### 9.2 Elasticsearch 索引

| 项 | 值 | 来源 |
|---|---|---|
| 索引名 | `paicoding_article_v1` | `application-dal.yml:42`、`EsIndexConstant.java:16` |
| 开关 | `elasticsearch.open`（默认 `${PAICODING_ES_OPEN:false}`） | `application-dal.yml:40`、`ElasticsearchConfig.java:36` |
| 地址 | `elasticsearch.hosts`（默认 `127.0.0.1:9200`） | `application-dal.yml:46` |
| 协议 | `elasticsearch.scheme`（默认 `https`） | `application-dal.yml:52` |
| 认证 | `elasticsearch.userName` / `password` | `application-dal.yml:48-50` |
| 8.x 兼容 | `apiCompatibilityMode`（默认 `true`） | `application-dal.yml:54`、`ElasticsearchConfig.java:127-129` |
| 自签证书 | `insecureTrustAllCertificates`（默认 `true`，仅本地） | `application-dal.yml:56`、`ElasticsearchConfig.java:112-122` |
| 检索字段 | `title`/`shortTitle`/`summary`/`content` 及对应 `*Exact` | `EsFieldConstant.java:16-35` |

字段结构由代码在首次使用时通过 `PUT` mapping 创建（`ArticleSearchServiceImpl` 内 `indexChecked` / `indexCoverageChecked` 两个 `AtomicBoolean` 控制，`:78-80`），仓库内**没有** ES mapping 文件。

### 9.3 Redis Key 规范

所有 key 经过 `RedisClient#keyBytes` 自动加 `pai_` 前缀（`RedisClient.java:32`、`:69-73`）。

| 用途 | 逻辑 key | 实际 key | 类型 | 来源 |
|---|---|---|---|---|
| 登录会话 | `user_sessions:{jwt}` → userId | `pai_user_sessions:*` | String + TTL | `UserSessionHelper.java:56`、`:173` |
| 会话元信息 | `session_meta:{jwt}` | `pai_session_meta:*` | String(JSON) + TTL | `UserSessionHelper.java:57`、`:433` |
| 会话活跃 | `session_touch:*` | `pai_session_touch:*` | String | `UserSessionHelper.java:59` |
| 用户统计 | `user_statistic_{userId}` | `pai_user_statistic_*` | Hash（`followCount`/`fansCount`/`praiseCount`/`collectionCount`） | `CountConstants.java:14`、`UserStatisticEventListener.java:51-81` |
| 文章统计 | `article_statistic_{articleId}` | `pai_article_statistic_*` | Hash（`commentCount`/`praiseCount`/`collectionCount`） | `CountConstants.java:18`、`:36-52` |
| 活跃度日榜 | 见 `UserActivityRankServiceImpl` 内部常量 | `pai_*` ZSet | ZSet | `UserActivityRankServiceImpl.java:113-114` |
| 免审作者白名单 | `ARTICLE_WHITE_LIST` | `pai_*` Set | Set | `AuthorWhiteListServiceImpl.java:67` |
| AI 调用配额 | `ChatConstants.getAiRateKey(source)` | `pai_*` Hash | Hash 计数 | `ChatConstants`、`AbsChatService.java:71` |
| ES 索引代际 / 冷启动锁 | `ArticleSearchServiceImpl` 内部 `indexGenerationKey()`、`keywordBootstrapDoneKey(...)` | `pai_*` | String | `ArticleSearchServiceImpl.java:746-812` |

### 9.4 消息与对象存储

| 能力 | 实现 | 开关 / 默认值 |
|---|---|---|
| RabbitMQ | 自研连接池（`core/rabbitmq`）+ `RabbitmqServiceImpl`；仅「点赞通知」走 MQ，其它走 Spring 事件 | `rabbitmq.switchFlag: false`（`application-rabbitmq.yml:7`） |
| Spring 事件 | `SpringUtil.publishEvent` + `@TransactionalEventListener`（文章索引、通知、统计） | 始终启用 |
| 图片存储 | `ImageUploader` 策略：`LocalStorageWrapper`（默认）/ `AliOssWrapper` / `RestOssWrapper` | `image.oss.type: local`（`application-image.yml:7`） |
| 视频点播 | `AliVodServiceImpl`，浏览器直传需 RAM 授权 | `vod.ali.enabled: ${PAICODING_VOD_ENABLED:false}`（`application-vod.yml:3`） |
| 微信支付 | `H5WxPayIntegration` / `JsapiWxPayIntegration` / `NativeWxPayIntegration` | `wx.pay.enable: false`（`application-pay.yml:5`） |

---

## 10. 依赖关系与外部契约

### 10.1 模块依赖矩阵

行=依赖方，列=被依赖方，`✓` 表示 `pom.xml` 中直接声明。

| | api | core | service | ui | web |
|---|---|---|---|---|---|
| **api** | — | | | | |
| **core** | ✓ | — | | | |
| **service** | （传递依赖） | ✓ | — | | |
| **ui** | | | | — | |
| **web** | （传递依赖） | （传递依赖） | ✓ | ✓ | — |

### 10.2 关键第三方依赖

| 依赖 | 版本 | 引入模块 | 用途 |
|---|---|---|---|
| `spring-boot-starter-parent` | 2.7.1 | 根 | 统一版本管理 |
| `mybatis-plus-boot-starter` | 3.5.2 | service、api(provided) | ORM |
| `mysql-connector-java` | 由 Boot 管理 | service、core | JDBC |
| `liquibase-core` | 由 Boot 管理 | web | 建表 |
| `elasticsearch` / `elasticsearch-rest-high-level-client` | 7.17.4 | service | 全文检索 |
| `wechatpay-java` | 0.2.14 | service | 微信支付 |
| `aliyun-sdk-oss` | 3.17.2 | service | 对象存储 |
| `aliyun-java-sdk-vod` | 2.16.32 | service | 视频点播 |
| `java-jwt`（`com.auth0`） | 4.4.0 | service | 会话令牌 |
| `spring-security-crypto` | 由 Boot 管理 | service | 密码哈希 |
| `hutool-all` | 5.8.15 | core、web | 通用工具 |
| `guava` | 31.1-jre | core | 集合/缓存 |
| `caffeine` | 由 Boot 管理 | core | 本地缓存 |
| `sensitive-word` | 0.8.0 | core | 敏感词 |
| `flexmark-all` | 0.62.2 | core | Markdown 渲染 |
| `ip2region` | 2.6.6 | core | IP 归属地 |
| `transmittable-thread-local` | 2.14.5 | core、api | 跨线程上下文传递 |
| `knife4j-openapi2-spring-boot-starter` | 4.5.0 | core | 接口文档 |
| `volcengine-java-sdk-ark-runtime` | 0.1.150 | service | 豆包大模型 |
| `zai-sdk` | 0.3.4 | core | 智谱 SDK |
| `dashscope-sdk-java` | 2.16.2 | core | 阿里通义 SDK |
| `chatgpt`（`com.github.plexpt`） | 4.4.0 | core | OpenAI 客户端 |
| `disruptor` | 3.4.2 | web | 高并发队列 |
| `redisson` | 3.16.4 | web | 分布式锁能力 |
| `sentinel-core` | 1.8.6 | web | 限流 |
| `pinyin4j` | 2.5.1 | web、core | 中文转拼音（slug） |
| `jsoup` | 1.15.3 | web | HTML 解析 |
| `fastexcel`（`cn.idev.excel`） | 1.0.0 | service、core | Excel 导出 |
| `qrcode-plugin` | 3.0.0 | core、web | 二维码 |
| `itextpdf` | 5.5.13.3 | web | PDF |
| `opencv`（`org.openpnp`） | 4.6.0-0 | web | 图片压缩 |

### 10.3 外部服务契约

| 外部服务 | 契约位置 | 关键配置 | 关闭时的降级 |
|---|---|---|---|
| 微信公众号（登录 / 菜单 / 回调） | `front/login/wx/**`、`WxMenuService` | `paicoding.login.wx.appId`、`appSecret`、`loginQrType`（`application-login.yml:10-16`） | 登录页仍可用用户名密码 / 星球；菜单后台接口会失败 |
| 派聪明 / 派简历微信桥 | `front/login/wx/paismart|pairesume/**` | `PAISMART_WECHAT_BRIDGE_*`、`PAIRESUME_WECHAT_BRIDGE_*`（`application.yml:64-80`） | 默认 `enabled: false` |
| 微信小程序 | `front/miniprogram/**` | `PAICODING_WX_MINI_APP_ID`、`..._APP_SECRET`、`..._MOCK_ENABLED` | dev/test 允许 mock 登录 |
| 知识星球 | `front/login/zsxq/**` | `paicoding.login.zsxq.*`（`application-login.yml:3-9`） | 星球登录不可用，其余不受影响 |
| 邮件（SMTP） | `core/util/EmailUtil`、`service/pay/service/integration/email` | `spring.mail.*`、`alarm.user`（`application-email.yml`） | 邮件支付与报警静默失败 |
| 阿里云 OSS | `service/image/oss/impl/AliOssWrapper` | `image.oss.{endpoint,ak,sk,bucket,host}` | `type: local` 时写本地磁盘 |
| 阿里云 VOD | `service/video/service/impl/AliVodServiceImpl` | `vod.ali.*` | 关闭时视频上传接口返回未启用 |
| 微信支付 | `service/pay/service/integration/wx/**` | `wx.pay.{appId,merchantId,privateKey,apiV3Key,payNotifyUrl}` | `enable: false` 时付费文章退化为不可购买 |
| Elasticsearch | `service/article/service/search/**` | `elasticsearch.*` | `open=false` 时 `enabled()` 返回 false，检索走 MySQL `LIKE` 兜底（`ArticleDao.listArticlesByBySearchKey`，`ArticleDao.java:281`） |
| AI 供应商 | `service/chatai/service/impl/**` | `application-ai.yml` 各段 | 各 Key 为空时对应 `AISourceEnum` 不进入 `ai.source` 列表（`application-ai.yml:19-25`） |

---

## 11. 关键配置项

### 11.1 `application.yml`（全局，`paicoding-web/src/main/resources/application.yml`）

| 配置键 | 作用 | 默认值 | 行号 |
|---|---|---|---|
| `server.port` | HTTP 端口 | `8080` | `:2` |
| `server.servlet.session.timeout` | 容器 Session 有效期 | `5m` | `:5` |
| `server.shutdown` | 优雅关闭 | `graceful` | `:9` |
| `server.tomcat.threads.max` / `min-spare` | Tomcat 线程 | `200` / `10` | `:13-14` |
| `spring.config.import` | 串联 10 个配置 | 见 6.2 | `:29` |
| `spring.liquibase.change-log` | 建表入口 | `classpath:liquibase/master.xml` | `:42` |
| `spring.liquibase.enabled` | 是否执行 Liquibase | `true` | `:43` |
| `spring.servlet.multipart.max-file-size` | 单文件上限 | `5MB` | `:47` |
| `security.salt` / `salt-index` | 密码加盐与插入位 | `tech_π` / `3` | `:56-57` |
| `paicoding.login.risk.maxActiveDevices` | 同账号最大活跃设备 | `2` | `:62` |
| `paicoding.login.risk.touchSyncSeconds` | 会话活跃同步间隔 | `300` | `:63` |
| `paicoding.sensitive.enable` | 敏感词总开关 | `true` | `:82` |
| `paicoding.sensitive.deny` / `allow` | 自定义敏感词/白名单 | 空 / 一长串中文 | `:83-84` |
| `paicoding.jwt.issuer` / `secret` / `expire` | 会话 JWT | `pai_coding` / `<redacted>` / `432000000`（30 天） | `:85-88` |
| `paicoding.openapi.app-ids` / `ip-white-list` | 开放平台鉴权 | `test-app` / `0.0.0.0/0` | `:90-91` |
| `database.name` | 业务库名 | **`pai_coding`** | `:96` |
| `mybatis-plus.configuration.map-underscore-to-camel-case` | 下划线转驼峰 | `true` | `:101` |
| `knife4j.enable` / `openapi.title` | 接口文档 | `true` / `技术派` | `:107-113` |
| `management.server.port` / `address` | Actuator 端口与绑定 | `8999` / `127.0.0.1` | `:150-151` |
| `management.endpoints.web.exposure.include` | 暴露所有端点 | `*` | `:155` |
| `management.health.elasticsearch.enabled` | 健康检查里的 ES | `false` | `:160-161` |

### 11.2 环境差异配置（`resources-env/{dev,test,pre,prod}`）

| 文件 | 关键键 | dev 取值 |
|---|---|---|
| `application-web.yml` | `env.name`、`spring.thymeleaf.cache`、`short-link.whitelist` | `dev`、`false`、`localhost, 127.0.0.1:8080,paicoding.com` |
| `application-dal.yml` | `spring.datasource.url/username/password`、`spring.redis.*`、`elasticsearch.*` | `jdbc:mysql://localhost:3306/${database.name}...`、`localhost:6379`、见 9.2 |
| `application-image.yml` | `image.oss.type`、`image.abs-tmp-path`、`spring.web.resources.static-locations` | `local`、`/tmp/storage/` |
| `application-ai.yml` | `ai.source`、各供应商 Key 与模型 | 6 个来源；`chatgpt.main: CHAT_GPT_3_5` |
| `application-login.yml` | `paicoding.login.wx.*`、`wx-mini.*` | `loginQrType: SUBSCRIPTION_ACCOUNT`、`mockEnabled: true` |
| `application-pay.yml` | `wx.pay.*` | `enable: false` |
| `application-rabbitmq.yml` | `rabbitmq.host/port/switchFlag` | `127.0.0.1:5672`、`switchFlag: false` |
| `application-vod.yml` | `vod.ali.enabled` | `false` |

`test` / `pre` / `prod` 目录下文件名与键完全对应，仅取值不同；`prod` 额外有 `application-config.yml`、`application-email.yml` 覆盖。

### 11.3 `.env` / 环境变量（`.env.example`）

| 变量 | 作用 | 示例默认 |
|---|---|---|
| `PAICODING_DB_PASSWORD` | 数据库密码 | 空 |
| `PAICODING_OPENAI_API_KEY` | OpenAI Key | 空 |
| `PAICODING_ZHIPU_API_SECRET_KEY` / `PAICODING_ZHIPU_CODING_API_KEY` | 智谱 Key | 空 |
| `PAICODING_XUNFEI_APP_ID` / `_API_KEY` / `_API_SECRET` / `_API_PASSWORD` | 讯飞星火 | 空 |
| `PAICODING_DEEPSEEK_API_KEY` | DeepSeek | 空 |
| `PAICODING_DOUBAO_API_KEY` / `PAICODING_DOUBAO_ENDPOINT` | 豆包 | 空 |
| `PAICODING_AI_WEB_SEARCH_*` | AI Web 搜索参数 | `search_pro` / `5` / `noLimit` / `high` |
| `PAICODING_WX_APP_SECRET` | 公众号密钥 | 空 |
| `PAICODING_OSS_AK` / `_SK` / `_ENDPOINT` / `_BUCKET` / `_HOST` | OSS | `oss-cn-beijing.aliyuncs.com` |
| `PAICODING_VOD_ENABLED` / `_AK` / `_SK` / `_REGION_ID` / `_USER_ID` / `_STORAGE_LOCATION` / `_CATE_ID` / `_TEMPLATE_GROUP_ID` / `_WORKFLOW_ID` | VOD | `false` / `cn-shanghai` / `paicoding` |
| `PAICODING_ES_OPEN` / `_HOSTS` / `_SCHEME` / `_USERNAME` / `_PASSWORD` / `_API_COMPATIBILITY_MODE` / `_INSECURE_TRUST_ALL_CERTIFICATES` | ES | `false` / `127.0.0.1:9200` / `https` / `elastic` / `true` / `true` |
| `ES_HOME` / `ES_HTTP_PORT` / `ES_TRANSPORT_PORT` / `ES_JAVA_OPTS` | `start-elasticsearch.sh` 用 | `/Users/itwanger/Downloads/elasticsearch-8.10.0` / `9200` / `9300` / `-Xms500M -Xmx500M` |
| `DEPLOY_SERVER_HOST` / `DEPLOY_SERVER_USER` / `DEPLOY_TARGET_DIR` | `deploy.sh` 用（**不在 `.env.example` 中，由 `deploy.sh:31-34` 强制校验**） | 无默认，未设置直接报错退出 |

---

## 12. 运行与验证方式

### 12.1 构建

```bash
# 全量安装（首次或报「本地 0.0.1-SNAPSHOT 模块找不到」时）
./mvnw clean install -DskipTests=true

# 指定环境打包（dev 为默认激活 profile）
./mvnw clean install -DskipTests=true -Pprod

# 只打可执行 jar
cd paicoding-web
mvn clean package spring-boot:repackage -Dmaven.test.skip=true -Pprod
```

- Maven profile 决定 `${env}`，进而决定 `src/main/resources-env/${env}` 是否参与资源过滤（`pom.xml:187-231`）。
- 打包后 jar 名固定为 `paicoding-web-0.0.1-SNAPSHOT.jar`（`launch.sh:4`、`deploy.sh:8`）。
- 主类在 `paicoding-web/pom.xml:256` 显式声明为 `com.github.paicoding.forum.web.QuickForumApplication`。

### 12.2 启动

```bash
# 方式一：Maven 直接跑（开发调试）
./mvnw spring-boot:run -pl paicoding-web

# 方式二：脚本跑 jar（会自动 source .env / .env.local）
./launch.sh start     # 先 git pull + 构建 + 启动
./launch.sh restart   # 仅重启，不重新构建
```

`launch.sh` 细节（`launch.sh:34-70`）：`start` 会 `git pull`、kill 旧 pid（`pid.log`）、`mv` 旧 jar 为 `.bak`、`mvn clean install -Pprod`、复制 jar、`run`；`run` 用 `nohup java -agentlib:jdwp=...（默认 5005） -Xms512m -Xmx2048m -Xmn512m ... -jar` 并写 `logs/startup-prod.log`。

### 12.3 端口与入口

| 入口 | 地址 | 说明 |
|---|---|---|
| 主站点 | `http://localhost:8080/` | dev 下 8080 被占用会自动改用 8000–10000 的空闲端口（`QuickForumApplication.java:97`） |
| 健康探测 | `http://localhost:8080/check` | `HealthServlet`，纯文本 `ok`（`HealthServlet.java:14-23`） |
| 接口文档 | `http://localhost:8080/doc.html` | Knife4j |
| Actuator | `http://127.0.0.1:8999/actuator/**` | 只绑本地（`application.yml:150-151`） |
| 后台接口 | `/api/admin/**`（同时兼容 `/admin/**`） | 供独立的 `paicoding-admin` 管理端调用（前端不在本仓库） |
| WebSocket | STOMP 端点 `/gpt/{id}/{aiType}`、`/notify` | broker 前缀 `/chat`、`/msg`（`WsChatConfig.java:36`、`:55`）；旧版 `/chatgpt` 的 `SimpleWsConfig` 已被注释停用（`SimpleWsConfig.java:15-16`） |

### 12.4 依赖前置条件

| 依赖 | 是否必需 | 缺失表现 | 处理 |
|---|---|---|---|
| MySQL 8（库 `pai_coding`） | **必需** | Liquibase 无法执行，启动失败 | 配 `spring.datasource.url/username/password`（`application-dal.yml:3-6`）；库不存在时由 `ForumDataSourceInitializer` 尝试建库 |
| Redis | **必需** | `RedisClient` 静态 `template` 为 null → NPE；会话无法签发 | 起本地 Redis（`application-dal.yml:32-35`） |
| Elasticsearch | 可选 | 检索退化为 MySQL 查询 | `PAICODING_ES_OPEN=false` 或 `elasticsearch.open=false` |
| RabbitMQ | 可选 | 点赞通知走 Spring 事件 | `rabbitmq.switchFlag: false`（默认） |
| 阿里 OSS / VOD / 微信支付 / 公众号 | 可选 | 相关功能返回未启用 | 保持默认关闭 |
| JDK | 8 | Lombok 注解处理失败（`AGENTS.md:12-16` 明确要求 Java 8，不要用 Java 21 构建） | 强制 `JAVA_HOME` 指向 JDK 8 |

### 12.5 Elasticsearch 本地启动（只读说明，勿在本机实际执行）

`start-elasticsearch.sh` 提供 `start|stop|restart|status|logs|url` 六个子命令（`start-elasticsearch.sh:341-347`）：

```bash
./start-elasticsearch.sh status
./start-elasticsearch.sh start
./start-elasticsearch.sh stop
```

脚本默认只管理本机 ES 进程，不启动 Docker / MinIO / Kafka（`:349`）；依赖 `ES_HOME`/`ES_BIN`、需要 Java 17+（`:229-232`），运行日志写 `.runtime/logs/elasticsearch.log`，pid 写 `.runtime/pids/elasticsearch.pid`。

### 12.6 测试

| 命令 | 范围 |
|---|---|
| `./mvnw test -pl paicoding-core` | core 的 2 个 Markdown 单测（`ImageCaptionTest`、`VideoEmbedTest`） |
| `./mvnw test -pl paicoding-service` | service 的 11 个单测（`TableAiServiceTest`、`UserSessionRevocationTest`、`CountServiceImplTest` 等） |
| `./mvnw test -pl paicoding-web` | web 的 74 个 Java 测试类 + 1 个 Spock 用例（`TestControllerTest.groovy`） |
| `./mvnw test -pl paicoding-web -Dtest=ForumExceptionHandlerTest` | 定向单测 |

测试框架：JUnit 4/5 + Spring Boot Test + Spock 2.1（Groovy 3.0，`paicoding-web/pom.xml:145-164`，`gmavenplus-plugin` 编译 Groovy，`:266-278`）。`paicoding-web/src/test/resources/logback-spring.xml` 是唯一测试资源覆盖。

小程序侧脚本测试（Node/Shell，位于 `scripts/`）：`test-miniapp-*.sh|js`、`check-miniapp-readiness.sh`、`smoke-miniapp-api.sh`。

### 12.7 部署脚本

```bash
./deploy.sh prod      # 打包 + scp jar 与 deploy.sh 到服务器 + 远端启动
./deploy.sh restart   # 服务器上重启
./deploy.sh stop      # 服务器上停止
```

`deploy.sh` 通过 `python3 scripts/read-deploy-settings.py` 读取 `DEPLOY_*` 变量（`deploy.sh:30`），并对 `DEPLOY_SERVER_HOST`、`DEPLOY_SERVER_USER` 做强制非空校验（`:31-32`）。远端使用 `-Xms2048m -Xmx4096m -Xmn1024m`（`:102`）。

### 12.8 常见排障线索

| 现象 | 排查方向 |
|---|---|
| 启动失败、`env.name` 占位符无法解析 | `GlobalInitService` 用 `@Value("${env.name}")`；该值只在 `resources-env/{dev,test,pre,prod}/application-web.yml` 中定义，说明 Maven profile 未激活或资源未复制 |
| 表缺失 / 只有 `DATABASECHANGELOG` | 查 `spring.liquibase.enabled`、`master.xml` 是否包含对应 `sqlFile` |
| 页面 404 但接口正常 | 模板在 `paicoding-ui` 模块，检查视图名是否与 `templates/views/**.html` 对应 |
| 检索无结果 | 先确认 `elasticsearch.open`、索引名 `paicoding_article_v1`、索引是否已由 `ArticleSettingRestController` 的 `search/rebuild` 重建 |
| 端口不是 8080 | dev 下端口被占用会自动漂移，看启动日志「默认端口号8080被占用，随机启用新端口号」 |
| Actuator 访问不通 | 它绑定 `127.0.0.1:8999`，只能本机访问 |

---

## 13. 扩展指南

### 13.1 新增一个接口

以「新增文章阅读进度上报」为例，最小改动路径：

1. **契约**：需要新的请求/响应模型时，在 `paicoding-api` 的 `api/model/vo/article/`（或对应域）新增类；纯内部参数可直接用 `@RequestParam`。
2. **Service**：在 `paicoding-service/.../article/service/ArticleReadService.java` 加方法声明，在 `service/impl/ArticleReadServiceImpl.java` 实现（项目**不强制**单实现抽接口，但文章域已有接口，沿用即可）。
3. **DAO**：需要新 SQL 时，在 `repository/dao/XxxDao.java` 加方法 + `repository/mapper/XxxMapper.java` 声明 + `src/main/resources/mapper/XxxMapper.xml` 写 SQL。**新 DAO 所在包必须已在 `ServiceAutoConfig.java:13-22` 的 `@MapperScan` 列表中**，否则 Mapper 不会被扫描。
4. **Controller**：前台放 `paicoding-web/.../web/front/article/rest/ArticleRestController.java`，类级 `@RequestMapping(path = "article/api")` 之下加方法；需要登录时加 `@Permission(role = UserRole.LOGIN)`（参考 `:205` 的 `post`）。
5. **错误处理**：业务失败抛 `ExceptionUtil.of(StatusEnum.XXX, args...)`，不要自己拼 `ResVo.fail` 之外的错误结构；新增错误码加到 `StatusEnum`（`api/model/vo/constants/StatusEnum.java`）。
6. **验证**：`./mvnw test -pl paicoding-web`；启动后用 `/doc.html` 或 curl 验证；如需前端调用，在对应模板的内联脚本里加 `fetch`/`$.get`（参考 `views/home/index.html:64` 的 `loadMore` 用法）。

### 13.2 新增一个业务域

1. 在 `paicoding-service/.../service/` 下建域包（如 `foo/`），内部按 `repository/{dao,entity,mapper,params}` + `service/{,impl}` + `conveter` 分层，与 `article`、`comment` 一致。
2. 在 `ServiceAutoConfig` 的 `@MapperScan` 追加 `com.github.paicoding.forum.service.foo.repository.mapper`。
3. 需要事件驱动时：事件类放 `api/model/event/`，监听器放 service 的 `*/listener/` 或 `*/service/impl/*Listener`，用 `@TransactionalEventListener(fallbackExecution = true)` + `@Async`（参考 `ArticleSearchSyncListener.java:25`）。
4. 需要在页面注入全局数据时，扩展 `web/global/vo/GlobalVo.java` 与 `GlobalInitService#globalAttr()`（`:66`）。

### 13.3 新增一张表

1. **禁止改历史脚本**：在 `paicoding-web/src/main/resources/liquibase/data/` 新建 `update_schema_<yyyyMMdd>.sql`。
2. 在 `liquibase/changelog/000_initial_schema.xml` 末尾追加 `changeSet`（`id` 递增、`author` 填自己），形如：

   ```xml
   <changeSet id="000000000000XX" author="yourname">
       <sqlFile dbms="mysql" endDelimiter=";" encoding="UTF-8" path="liquibase/data/update_schema_260101.sql"/>
   </changeSet>
   ```

3. 实体放 `paicoding-service/.../<domain>/repository/entity/`，继承 `BaseDO`，`@TableName("xxx")`。
4. 补 `Mapper`（`extends BaseMapper<XxxDO>`）与 `Dao`（`extends ServiceImpl<XxxMapper, XxxDO>`）。
5. 启动应用，确认 `DATABASECHANGELOG` 新增一条记录且表结构正确。

### 13.4 新增一个前端页面

| 客户端 | 步骤 |
|---|---|
| Web（Thymeleaf） | ① 在 `paicoding-ui/src/main/resources/templates/views/<域>/index.html` 建页面，子模块放 `<域>/<模块>/xxx.html`；② 在 `paicoding-web/.../web/front/<域>/view/` 加 `@Controller` 返回视图名（参考 `IndexController.java:22`）；③ 样式放 `static/css/views/<域>.css`，脚本放 `static/js/biz/`；④ 页面需登录时在方法上加 `@Permission(role = UserRole.LOGIN)`；⑤ 需要全局变量直接用 `${global.*}`。 |
| 小程序 | ① `paicoding-miniapp/pages/<name>/` 建 `index.js|json|wxml|wxss`；② 在 `app.json` 的 `pages` 数组注册；③ 接口调用统一走 `utils/` 的请求封装，地址在 `utils/config.js`；④ 需要 AI 可调用能力时在 `skills/` 下新增子包并在 `app.json` 的 `subPackages`/`agent.skills` 登记。 |

---

## 14. 已知边界与维护注意事项

### 14.1 代码中真实存在的 TODO / FIXME（抽样）

| 位置 | 内容 | 影响 |
|---|---|---|
| `ArticleWriteServiceImpl.java:235` | `fixme 待补充文章的历史版本支持：若文章处于审核状态，则直接更新上一条记录；否则新插入一条记录` | 版本管理与「审核中更新」的语义尚未完全统一 |
| `ArticleWriteServiceImpl.java:214` | `todo 事件发布这里可以进行优化，一次发送多个事件？` | 发布文章会连续发 2~3 个事件，MDB 场景下有放大风险 |
| `UserFootServiceImpl.java:92-94` | `fixme 这里没有做并发控制…可能出现查询出来的数据与 db 中不一致` | 高并发点赞可能计数偏差，作者明确表示「影响不大，留待有缘人」 |
| `GlobalViewInterceptor.java:95` | `fixme 对于异常重定向到 /error 时，会导致登录信息丢失，待解决` | 错误页可能显示未登录 |
| `ForumExceptionHandler.java:31` | 注释说明「还可以使用 ControllerAdvice 注解方式」 | 当前是 `HandlerExceptionResolver` 方案，与 `GlobalExceptionHandler`（`@RestControllerAdvice`）并存 |
| `PaiWebConfig.java:101` | `fixme 返回数据类型的配置…` | 内容协商配置较重，新增 MediaType 需同步维护 |
| `application-dal.yml:4`、`application-pay.yml:1` | `fixme` 提示本地库账号密码/小程序信息需替换 | **示例凭据直接写在仓库里**，上线前必须替换 |

### 14.2 README / 文档与代码不一致处（以代码为准）

| 文档说法 | 代码事实 | 依据 |
|---|---|---|
| 技术栈包含 **MongoDB** | **没有任何 MongoDB 依赖或代码**，仅在 `knife4j` 描述文案里被提及 | `pom.xml` 全文无 mongo；`application.yml:112` 仅为文案 |
| 默认数据库名 `paicoding` | 实际为 `pai_coding` | `application.yml:96` |
| README「组织结构」只列 5 个模块，未提 `paicoding-miniapp` | 仓库确有 `paicoding-miniapp`，但它不是 Maven 模块 | 根 `pom.xml:6-12` vs 目录 |
| README「技术选型」列出 **mybatis PageHelper** 分页插件 | 全部 `pom.xml` 中**没有** PageHelper 依赖；分页是 `PageParam` 计算 offset 后在 Mapper XML 里手写 `LIMIT` | README 技术选型表 vs `PageParam.java`、`ArticleMapper.xml` |
| README「开发环境」表要求 Elasticsearch **8.0.0+** | 客户端依赖固定 7.17.4，通过 `apiCompatibilityMode: true` 兼容 8.x | `pom.xml:47`、`application-dal.yml:54`、`ElasticsearchConfig.java:127-129` |
| README「RabbitMQ 用于消息队列」 | MQ 仅承载「点赞通知」一条路径，其余走 Spring 事件；默认 `switchFlag: false` 关闭 | `UserFootServiceImpl.java:127-136`、`application-rabbitmq.yml:7` |

### 14.3 遗留物与工程卫生

| 项 | 说明 |
|---|---|
| `launch.sh.bak` | 与 `launch.sh` 内容几乎一致的旧版本备份（前 30 行完全一致），未被任何脚本引用，属可清理遗留物；**建议保留原状或在明确授权后删除** |
| `paicoding-ui/src/main/resources/static/editormd/**` | 完整引入第三方 Editor.md（含 docs/examples/tests），体积大且与业务无关 |
| `paicoding-web/.../web/javabetter/**`、`.../web/leetcode/**` | 大量教学示例类（`Main003`、`Solution0xxxx`、`TcpServer` 等）与生产业务无关，但会被编译进 jar |
| `paicoding-web/.../web/front/test/rest/TestController.java` | `/test/**` 调试接口（发邮件、发告警、切数据源、导出 Excel）未加 `@Permission`，生产需在网关层屏蔽 |
| `paicoding-miniapp/evidence/`、`skills/` | 小程序侧的验收证据与 AI skill 资产，会随仓库一起提交，注意不要放敏感信息 |
| `paicoding-web/target/`、`paicoding-service/target/` | 工作区存在构建产物（含 MapStruct 生成的 `*MapperImpl.java`），不应手动修改 |
| `GlobalExceptionHandler` 与 `ForumExceptionHandler` 并存 | 前者只处理 `ForumAdviceException`，后者处理其余全部异常；新增异常类型要确认落在哪个分支 |

### 14.4 安全与运维红线（来自代码事实）

1. `application.yml:86-88` 的 JWT `secret: <redacted>` 是明文弱密钥，生产必须替换。
2. `application-dal.yml:5-6`、`:13-14`、`:30-31` 明文写了本地库账号密码；`application-pay.yml` 写了占位商户号与密钥。
3. `paicoding.jwt.*` 与 `security.salt` 都在仓库配置中，部署时应通过环境变量或 `application-private` 覆盖。
4. `.env` / `.env.local` 由 `DotenvUtil.load()` 加载（`QuickForumApplication.java:84`），脚本也会 `source`（`launch.sh:8-22`、`deploy.sh:46-60`）；**不要提交这两个文件**。
5. `management.endpoints.web.exposure.include: "*"` 且仅靠 `127.0.0.1` 绑定兜底，容器化部署时注意网络命名空间。

---

## 15. 附录：关键文件索引

索引分两段：15.1 是 53 个「改动前必读」的文件（工程骨架、启动、接入层、配置），15.2 是其余按需查阅的文件。

### 15.1 工程骨架、启动与接入层（必读）

| 路径 | 说明 |
|---|---|
| `pom.xml` | 根 POM：模块声明、依赖版本、4 个 profile、资源过滤规则 |
| `paicoding-api/pom.xml` | 契约模块依赖（lombok、mybatis-plus provided、knife4j provided、TTL） |
| `paicoding-core/pom.xml` | 底座依赖（Redis、Caffeine、Flexmark、ip2region、各 AI SDK） |
| `paicoding-service/pom.xml` | 业务依赖（MyBatis-Plus、MySQL、ES 7.17.4、OSS、VOD、微信支付、MapStruct） |
| `paicoding-ui/pom.xml` | 仅 thymeleaf 依赖 |
| `paicoding-web/pom.xml` | 装配依赖 + `mainClass` + Spock/gmavenplus 配置 |
| `README.md` | 项目介绍、技术选型表、环境搭建入口（含与代码不一致处，见 14.2） |
| `AGENTS.md` | JDK 8 构建约束、模块依赖图、Liquibase 约定 |
| `CLAUDE.md` | 架构速览、常用命令、配置目录说明 |
| `.env.example` | 全部可注入环境变量清单 |
| `launch.sh` | 本地/服务器构建 + 启动脚本（JDWP 5005） |
| `launch.sh.bak` | 上述脚本的旧备份（遗留物） |
| `deploy.sh` | 远程部署脚本（scp + ssh 远端启动） |
| `start-elasticsearch.sh` | 本机 ES 进程管理（start/stop/restart/status/logs/url） |
| `sync-static-to-oss.sh` | 静态资源同步到 OSS |
| `deploy-vod-cert.sh` | VOD 证书部署辅助脚本 |
| `scripts/read-deploy-settings.py` | 为 `deploy.sh` 输出 `KEY\nVALUE` 形式的部署配置 |
| `scripts/preflight-miniapp.sh` | 小程序发布前静态检查 + 可选 API 冒烟 |
| `scripts/run-miniapp-local-e2e.sh` | 本地后端 + `/mini/api` smoke 一键脚本 |
| `scripts/run-miniapp-release-gates.sh` | 小程序发布门禁集合 |
| `paicoding-web/src/main/java/.../web/QuickForumApplication.java` | 启动类：拦截器、异常解析器、端口漂移、host 同步 |
| `paicoding-web/src/main/java/.../web/hook/filter/ReqRecordFilter.java` | 请求上下文构建、登录态、traceId、设备指纹、PV/UV |
| `paicoding-web/src/main/java/.../web/hook/interceptor/GlobalViewInterceptor.java` | `@Permission` 鉴权 + 全局模型注入 |
| `paicoding-web/src/main/java/.../web/global/GlobalInitService.java` | 全局属性、登录态解析（Cookie / Bearer） |
| `paicoding-web/src/main/java/.../web/global/ForumExceptionHandler.java` | 全局异常兜底（JSON / 错误页） |
| `paicoding-web/src/main/java/.../web/global/GlobalExceptionHandler.java` | `ForumAdviceException` 的 `@RestControllerAdvice` 处理 |
| `paicoding-web/src/main/java/.../web/config/PaiWebConfig.java` | 消息转换器（Long→String）、内容协商、Session 模式 |
| `paicoding-web/src/main/java/.../web/config/GlobalViewConfig.java` | `view.site.*` 站点信息绑定 |
| `paicoding-web/src/main/java/.../web/config/init/ForumDataSourceInitializer.java` | 首次启动建库 |
| `paicoding-web/src/main/java/.../web/config/init/DbChangeSetLoader.java` | 解析 Liquibase changelog 中的 `sqlFile` 列表 |
| `paicoding-web/src/main/java/.../web/front/home/IndexController.java` | 首页视图 |
| `paicoding-web/src/main/java/.../web/front/home/helper/IndexRecommendHelper.java` | 首页数据聚合 |
| `paicoding-web/src/main/java/.../web/front/home/SiteMapController.java` | sitemap / robots / llms.txt |
| `paicoding-web/src/main/java/.../web/front/article/rest/ArticleRestController.java` | 文章详情、发布、删除、点赞、分类标签接口 |
| `paicoding-web/src/main/java/.../web/front/article/rest/ArticleListRestController.java` | 分类/标签分页（返回 HTML 片段） |
| `paicoding-web/src/main/java/.../web/front/article/rest/ColumnRestController.java` | 专栏列表与目录 |
| `paicoding-web/src/main/java/.../web/front/article/rest/ArticlePayRestController.java` | 文章付费下单/轮询/回调 |
| `paicoding-web/src/main/java/.../web/front/article/view/ArticleViewController.java` | 详情页、编辑页、slug 301 |
| `paicoding-web/src/main/java/.../web/front/article/view/ColumnViewController.java` | 专栏首页/详情/章节路由 |
| `paicoding-web/src/main/java/.../web/front/comment/rest/CommentRestController.java` | 评论 CRUD、划线、SSE AI 回复 |
| `paicoding-web/src/main/java/.../web/front/login/pwd/LoginRestController.java` | 用户名密码登录/注册/登出/星球跳转 |
| `paicoding-web/src/main/java/.../web/front/login/wx/controller/WxLoginController.java` | 微信公众号登录 |
| `paicoding-web/src/main/java/.../web/front/miniprogram/rest/WxMiniProgramRestController.java` | 小程序 REST 端点（`/mini/api/**`） |
| `paicoding-web/src/main/java/.../web/front/miniprogram/service/WxMiniProgramAuthService.java` | 小程序 code2Session / Token 校验 |
| `paicoding-web/src/main/java/.../web/front/user/rest/UserRestController.java` | 用户资料、关注、文章列表 |
| `paicoding-web/src/main/java/.../web/front/rank/RankController.java` | 活跃度排行榜页 |
| `paicoding-web/src/main/java/.../web/front/chat/stomp/WsChatConfig.java` | STOMP WebSocket 端点与 broker |
| `paicoding-web/src/main/java/.../web/admin/rest/ArticleSettingRestController.java` | 后台文章与版本管理 |
| `paicoding-web/src/main/java/.../web/admin/rest/ColumnSettingRestController.java` | 后台专栏/分组/排序 |
| `paicoding-web/src/main/java/.../web/admin/rest/UserSettingRestController.java` | 后台用户、禁言、会话、共享风控 |
| `paicoding-web/src/main/java/.../web/common/image/rest/ImageRestController.java` | 图片上传与二维码 |
| `paicoding-web/src/main/java/.../web/common/video/rest/VideoRestController.java` | VOD 上传鉴权 |
| `paicoding-web/src/main/java/.../web/front/test/rest/HealthServlet.java` | `/check` 健康探测 |

### 15.2 配置、契约、领域实现与前端（按需查阅）

| 路径 | 说明 |
|---|---|
| `paicoding-web/src/main/resources/application.yml` | 主配置（端口、Liquibase、JWT、Actuator） |
| `paicoding-web/src/main/resources/application-config.yml` | `view.site.*` 站点信息 |
| `paicoding-web/src/main/resources/application-email.yml` | SMTP 与报警邮箱 |
| `paicoding-web/src/main/resources/logback-spring.xml` | 日志配置 |
| `paicoding-web/src/main/resources/liquibase/master.xml` | Liquibase 总入口 |
| `paicoding-web/src/main/resources/liquibase/changelog/000_initial_schema.xml` | 全部 changeSet 清单 |
| `paicoding-web/src/main/resources/liquibase/data/init_schema_221209.sql` | 初版建表脚本 |
| `paicoding-web/src/main/resources/liquibase/data/update_schema_261113_article_edition.sql` | 文章版本表 |
| `paicoding-web/src/main/resources-env/dev/application-dal.yml` | 数据集与 ES 配置（dev） |
| `paicoding-web/src/main/resources-env/dev/application-web.yml` | `env.name`、Thymeleaf、短链白名单（dev） |
| `paicoding-web/src/main/resources-env/dev/application-ai.yml` | 6 个 AI 供应商配置（dev） |
| `paicoding-web/src/main/resources-env/dev/application-login.yml` | 微信/星球/小程序登录配置（dev） |
| `paicoding-web/src/main/resources-env/dev/application-pay.yml` | 微信支付配置（dev，默认关闭） |
| `paicoding-web/src/main/resources-env/dev/application-rabbitmq.yml` | RabbitMQ 配置（dev，默认关闭） |
| `paicoding-web/src/main/resources-env/dev/application-vod.yml` | 阿里云 VOD 配置（dev，默认关闭） |
| `paicoding-web/src/main/resources-env/dev/application-image.yml` | 图片存储与静态资源映射（dev） |
| `paicoding-api/src/main/java/.../api/model/vo/ResVo.java` | 统一响应包装 |
| `paicoding-api/src/main/java/.../api/model/vo/Status.java` | 状态码模型 |
| `paicoding-api/src/main/java/.../api/model/vo/constants/StatusEnum.java` | 错误码字典 |
| `paicoding-api/src/main/java/.../api/model/context/ReqInfoContext.java` | 请求上下文（TTL） |
| `paicoding-api/src/main/java/.../api/model/entity/BaseDO.java` | 实体基类 |
| `paicoding-api/src/main/java/.../api/model/event/ArticleMsgEvent.java` | 文章事件 |
| `paicoding-core/src/main/java/.../core/ForumCoreAutoConfig.java` | core 自动装配、Caffeine、RedisClient 注册 |
| `paicoding-core/src/main/java/.../core/cache/RedisClient.java` | Redis 静态门面（`pai_` 前缀） |
| `paicoding-core/src/main/java/.../core/permission/Permission.java` | 权限注解 |
| `paicoding-core/src/main/java/.../core/permission/UserRole.java` | 角色与判定 |
| `paicoding-core/src/main/java/.../core/autoconf/DynamicConfigContainer.java` | 运行时配置热更新 |
| `paicoding-core/src/main/java/.../core/dal/DataSourceConfig.java` | 主从数据源装配 |
| `paicoding-core/src/main/java/.../core/util/DotenvUtil.java` | `.env` 加载 |
| `paicoding-core/src/main/java/.../core/util/SpringUtil.java` | 静态 Bean/事件工具 |
| `paicoding-core/src/main/java/.../core/util/MarkdownConverter.java` | Markdown 渲染 |
| `paicoding-core/src/main/java/.../core/senstive/SensitiveService.java` | 敏感词校验 |
| `paicoding-service/src/main/java/.../service/ServiceAutoConfig.java` | service 扫描与 `@MapperScan` |
| `paicoding-service/src/main/java/.../service/article/service/impl/ArticleWriteServiceImpl.java` | 文章写入主流程 |
| `paicoding-service/src/main/java/.../service/article/service/impl/ArticleReadServiceImpl.java` | 文章读取与列表 |
| `paicoding-service/src/main/java/.../service/article/repository/dao/ArticleDao.java` | 文章 DAO |
| `paicoding-service/src/main/java/.../service/article/service/search/impl/ArticleSearchServiceImpl.java` | ES 检索与索引同步 |
| `paicoding-service/src/main/java/.../service/article/service/search/ArticleSearchSyncListener.java` | 文章事件 → 索引同步 |
| `paicoding-service/src/main/java/.../service/comment/service/impl/CommentWriteServiceImpl.java` | 评论写入 |
| `paicoding-service/src/main/java/.../service/user/service/user/LoginServiceImpl.java` | 登录/注册 |
| `paicoding-service/src/main/java/.../service/user/service/help/UserSessionHelper.java` | JWT 会话与 Redis 存储 |
| `paicoding-service/src/main/java/.../service/user/service/userfoot/UserFootServiceImpl.java` | 点赞/收藏/足迹 |
| `paicoding-service/src/main/java/.../service/chatai/bot/AiBots.java` | AI 机器人统一入口 |
| `paicoding-service/src/main/java/.../service/config/es/ElasticsearchConfig.java` | ES 客户端 Bean |
| `paicoding-service/src/main/java/.../service/constant/EsIndexConstant.java` | 索引名常量 |
| `paicoding-service/src/main/java/.../service/statistics/constants/CountConstants.java` | 统计 Hash key 前缀 |
| `paicoding-service/src/main/resources/mapper/ArticleMapper.xml` | 文章复杂 SQL |
| `paicoding-service/src/main/resources/mapper/UserFootMapper.xml` | 足迹 SQL |
| `paicoding-ui/src/main/resources/templates/views/home/index.html` | 首页模板 |
| `paicoding-ui/src/main/resources/templates/views/article-detail/index.html` | 详情页模板 |
| `paicoding-ui/src/main/resources/templates/components/layout/header.html` | 公共 head / 全局 CSS 引入 |
| `paicoding-ui/src/main/resources/static/js/biz/loadMore.js` | 无限滚动分页 |
| `paicoding-ui/src/main/resources/static/js/biz/highlightcomment.js` | 划线评论交互 |
| `paicoding-miniapp/app.json` | 小程序页面、tabBar、AI skills 声明 |
| `paicoding-miniapp/README.md` | 小程序本地开发与上线检查 |
| `paicoding-miniapp/utils/config.js` | 小程序 API 基地址 |
| `paicoding-miniapp/skills/article-search/` | 小程序 AI 技能（搜索/详情） |
| `docs/前端工程结构说明.md` | 模板与 CSS/JS 目录约定 |
| `docs/安装环境.md`、`docs/服务器启动教程.md`、`docs/本地开发环境配置教程.md` | 部署与本地环境文档 |
| `paicoding-web/src/test/java/.../web/global/ForumExceptionHandlerTest.java` | 全局异常单测 |
| `paicoding-web/src/test/groovy/.../TestControllerTest.groovy` | 唯一 Spock 用例 |

---

### 附：文档自检说明

- 本文所有 `行号` 均对应当前工作区文件实际内容；若后续提交移动了代码，请以「类名 + 方法名」为准重新定位。
- 「未在代码中确认」的场景只有一处：Elasticsearch 索引的 `mappings` 与 `settings` 由代码运行时创建，仓库内无静态文件，故正文只描述字段常量（`EsFieldConstant`）而未给出完整 mapping。
- 与 `README.md`、`CLAUDE.md`、`AGENTS.md` 冲突时，本文以源码与 `application*.yml` 为唯一事实来源，差异已列于 14.2。
