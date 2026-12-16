# douyin-post-queue

抖音发布队列。`tasks/<任务ID>/` 下放待发布视频和 `manifest.json`（每条视频的文件名和标题）。
发布端定时拉取，处理 `status=pending` 的任务，逐条发布到 manifest 指定的抖音账号。
