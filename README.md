# 长江雨课堂课件下载 CLI

这个目录里的是一个本地命令行工具，用来微信扫码登录长江雨课堂，并批量下载当前账号能访问课堂里的“课件”页，合成为 PDF。工具只调用课件相关接口：

请只用于下载本人账号有权限访问的课程资料，并遵守学校、平台和任课教师对课程资料的使用要求。

- `/api/v3/classroom-report/student/lesson-info`
- `/api/v3/classroom-report/student/ppt`
- 教师身份时会兜底尝试对应的 `/api/v3/classroom-report/...`

不会调用课堂回顾、回放、直播下载接口。

## 使用

克隆并进入目录：

```bash
git clone https://github.com/IoneVesper/changjiang-yuketang-cli.git
cd changjiang-yuketang-cli
```

微信扫码登录：

```bash
python3 changjiang-yuketang-cli.py login
```

检查登录态：

```bash
python3 changjiang-yuketang-cli.py status
```

列出可访问课堂：

```bash
python3 changjiang-yuketang-cli.py list-courses
```

下载所有当前课堂的课件：

```bash
python3 changjiang-yuketang-cli.py download
```

同时扫描归档/待归档课堂：

```bash
python3 changjiang-yuketang-cli.py download --include-archived
```

只下载某个课堂：

```bash
python3 changjiang-yuketang-cli.py download --classroom-id 23919405
```

从课堂报告 URL 下载：

```bash
python3 changjiang-yuketang-cli.py download --from-url 'https://changjiang.yuketang.cn/v2/web/student-lesson-report/23919405/1648955379876988672/31258160'
```

先预览将下载哪些课件：

```bash
python3 changjiang-yuketang-cli.py download --dry-run
```

默认会跳过名称里带“考勤/签到/点名”的课堂记录，避免把签到页当课件。确实需要下载这些记录时：

```bash
python3 changjiang-yuketang-cli.py download --include-checkin
```

## 输出位置

默认输出到：

```text
./课件下载
```

结构大致是：

```text
课件下载/
  课程名/
    班级名/
      课堂名.pdf
```

登录态保存在当前目录：

```text
.ykt-cookies.txt
.ykt-session.json
```

课件图片缓存保存在：

```text
.cache/images/
```

## 备用登录方式

如果扫码登录接口临时不可用，也可以从浏览器复制 Cookie 后导入：

```bash
YKT_COOKIE='sessionid=...; csrftoken=...' python3 changjiang-yuketang-cli.py import-cookie
```
