# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

读取离线同步的人工复核列表后，调用方只修改了返回条目的状态和载荷字节；再次读取列表时，缓冲区中的失败条目也变成了修改后的内容。请调查并给出准确根因和实际证据，先不要修改代码，并保持目标仓库零改动。

## 含 Bug 版本

- 仓库：vance1028/emberline-06
- 仓库地址：https://github.com/vance1028/emberline-06.git
- parent SHA：de147bfb76d728f3a603c89fd7a0e1e904531d2f

## 复现步骤

```bash
git clone -- https://github.com/vance1028/emberline-06.git bug-repro
cd bug-repro
git checkout --detach de147bfb76d728f3a603c89fd7a0e1e904531d2f
go test ./internal/dispatch -run TestManualReviewReadDoesNotExposeBufferedEntry -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/dispatch -run TestManualReviewReadDoesNotExposeBufferedEntry -count=1 -v
=== RUN   TestManualReviewReadDoesNotExposeBufferedEntry
    service_test.go:387: manual review entry was mutated through read result: &{ID:bad-1 Type:checkin Timestamp:2026-08-17 11:34:31.90413775 +0000 UTC m=+0.000212667 Payload:[120 110 111 116 45 106 115 111 110] Status:synced}
--- FAIL: TestManualReviewReadDoesNotExposeBufferedEntry (0.00s)
FAIL
FAIL	github.com/hualong/dispatch/internal/dispatch	0.002s
FAIL

```

stderr：

```text
(empty)
```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/dispatch -run TestManualReviewReadDoesNotExposeBufferedEntry -count=1 -v
=== RUN   TestManualReviewReadDoesNotExposeBufferedEntry
    service_test.go:387: manual review entry was mutated through read result: &{ID:bad-1 Type:checkin Timestamp:2026-08-17 11:36:57.603793041 +0000 UTC m=+0.022003840 Payload:[120 110 111 116 45 106 115 111 110] Status:synced}
--- FAIL: TestManualReviewReadDoesNotExposeBufferedEntry (0.01s)
FAIL
FAIL	github.com/hualong/dispatch/internal/dispatch	0.091s
FAIL

```

stderr：

```text
(empty)
```

## 通过条件

准确定位人工复核读取结果污染缓冲区的 Go 文件、具体符号和完整因果机制，并用定向复现证据支持；调查结束时生产代码、测试和配置保持零改动。
