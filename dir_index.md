# Discuz!X 3.5 目录索引


## 根目录 (/)

- `/api/` — API 服务
- `/archiver/` — 存档静态化
- `/config/` — 配置文件
- `/data/` — 数据缓存及附件
- `/install/` — 安装程序目录（安装完成后应删除）
- `/source/` — 核心程序目录
- `/static/` — 静态资源目录
- `/template/` — 模板目录
- `/uc_client/` — UC 客户端
- `/uc_server/` — UC 服务端
- `/admin.php` — 后台入口
- `/api.php` — API 接口
- `/connect.php` — 云平台接口
- `/crossdomain.xml`
- `/favicon.ico` — 站点 ICO 图标
- `/forum.php` — 论坛频道入口
- `/group.php` — 群组频道入口
- `/home.php` — 家园频道入口
- `/index.php` — 首页
- `/member.php` — 用户服务入口
- `/misc.php` — 杂项扩展入口
- `/plugin.php` — 插件入口
- `/portal.php` — 门户入口
- `/robots.txt` — 搜索引擎限制
- `/search.php` — 搜索频道入口

---

## `/api/` — API 服务

- `/api/addons/` — 应用中心
- `/api/avatar/` — 用户头像
- `/api/connect/` — 腾讯互联
- `/api/db/` — UCenter 数据库备份接口
- `/api/javascript/` — 数据和广告的 JS 调用
- `/api/mobile/` — 手机版
- `/api/payment/` — 支付服务（X3.5 新增）
- `/api/remote/` — 远程服务
- `/api/trade/` — 支付宝、财付通等交易接口
- `/api/uc.php` — UC 通信文件

---

## `/config/` — 程序配置文件

- `/config/config_global.php` — 论坛核心参数配置文件
- `/config/config_ucenter.php` — UCenter 核心参数配置文件
- `/config/config_global_default.php` — 配置示例
- `/config/config_ucenter_default.php` — UCenter 配置示例

---

## `/data/` — 附件数据、数据库与文件缓存

- `/data/addonmd5/` — 应用中心在线安装缓存目录
- `/data/attachment/` — 上传的文件目录
  - `/data/attachment/album/` — 相册目录
  - `/data/attachment/block/` — DIY 目录
  - `/data/attachment/category/` — 分类目录
  - `/data/attachment/common/` — 公共目录
  - `/data/attachment/forum/` — 论坛目录
  - `/data/attachment/group/` — 群组目录
  - `/data/attachment/portal/` — 门户目录
  - `/data/attachment/profile/` — 个人资料目录
  - `/data/attachment/swfupload/` — 文件上传目录
  - `/data/attachment/temp/` — 临时附件目录
- `/data/avatar/` — 用户头像临时目录
- `/data/backup_xxxxxx/` — 数据备份目录
- `/data/cache/` — 数据缓存目录
- `/data/diy/` — DIY 模块缓存目录
- `/data/download/` — 应用中心模板插件在线安装缓存目录
- `/data/ipdata/` — IP 数据库目录
- `/data/log/` — 站点日志（前/后台、错误等）
- `/data/plugindata/` — 插件设计模式语言包
- `/data/sysdata/` — 系统数据缓存目录
- `/data/template/` — 模板缓存目录
- `/data/threadcache/` — 帖子缓存目录

---

## `/install/` — 安装程序

- `/install/data/` — 安装程序数据库
- `/install/include/` — 安装程序核心包
- `/install/static/` — 安装程序资源包
- `/install/index.php` — 安装程序入口

---

## `/source/` — 程序模块与功能处理目录

- `/source/admincp/` — 后台管理
- `/source/admincp/menu/` — 管理菜单
- `/source/admincp/moderate/` — 审核功能
- `/source/archiver/` — 论坛存档程序目录
- `/source/class/` — 核心类库
  - `/source/class/adv/` — 站点广告功能
  - `/source/class/block/` — DIY 模块功能
  - `/source/class/cache/` — 缓存类
  - `/source/class/magic/` — 道具
  - `/source/class/secqaa/` — 验证问答
  - `/source/class/task/` — 站点任务功能
- `/source/function/` — 核心函数库
  - `/source/function/cache/` — 缓存函数库
  - `/source/function/media/` — 视频解析函数库
- `/source/include/` — 程序功能处理目录
  - `/source/include/cron/` — 计划任务
  - `/source/include/misc/` — 杂项
  - `/source/include/modcp/` — 前台论坛管理
  - `/source/include/portalcp/` — 前台门户管理
  - `/source/include/post/` — 帖子相关
  - `/source/include/search/` — 搜索功能
  - `/source/include/space/` — 家园和个人相关功能
  - `/source/include/spacecp/` — 个人设置相关
  - `/source/include/table/` — 编码转换数据
  - `/source/include/thread/` — 编码转换数据
  - `/source/include/topicadmin/` — 话题管理相关
- `/source/language/` — 程序语言包
- `/source/module/` — 程序功能模块包
- `/source/plugin/` — 插件程序扩展目录
- `/source/discuz_version.php` — 程序版本号文件

---

## `/template/` — 模板目录

- `/template/default/` — 默认模板目录
  - `/template/default/common/` — 全局公共模板
  - `/template/default/email/` — 邮件模板
  - `/template/default/forum/` — 论坛模板
  - `/template/default/group/` — 群组模板
  - `/template/default/home/` — 空间模块模板
  - `/template/default/member/` — 用户管理模板
  - `/template/default/portal/` — 门户模板
  - `/template/default/portal/diyxml/` — 自定义导入数据目录
  - `/template/default/ranklist/` — 排行榜模板
  - `/template/default/search/` — 搜索模板
  - `/template/default/style/` — 默认模板扩展风格
  - `/template/default/tag/` — 标签模板
  - `/template/default/touch/` — 手机模板

---

## `/uc_client/` - UCenter 客户端

---

## `/uc_server/` — UCenter 服务端

---

## `/static/` — 静态资源目录