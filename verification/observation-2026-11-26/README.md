# 2026 年 11 月 26 日至 12 月 5 日自然运行审计

2026 年 12 月 28 日补交。上次本地汇总只覆盖前三天。本次从主机日志、Git 版本、GitHub Actions 作业及其发布和浏览器制品回查原定十天。按北京时间工作流实际创建日分组。未手动触发或重跑行情任务。

**未达到连续十天成功更新。** 10 天都有本机 08:15 调用，7 天有新快照上线，6 天至少有一次所有来源抓取成功。48 次更新工作流中，14 次部署且公网回读和桌面、手机检查通过，14 次跳过更新和部署，20 次在取数前的计算与页面校验步骤失败。14 次部署中，6 次来源抓取完成，8 次铜来源失败。来源抓取完成仍需逐项查看行情日期。

| 北京日期 | 部署次数 | 失败次数 | 跳过次数 | 08:15 本机任务结果 |
|---|---:|---:|---:|---|
| 2026-11-26 | 1 | 0 | 3 | [08:17:33 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45727380733) |
| 2026-11-27 | 4 | 0 | 2 | [08:17:30 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45915631383) |
| 2026-11-28 | 1 | 0 | 3 | [08:17:41 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46086868263) |
| 2026-11-29 | 1 | 0 | 3 | [08:17:56 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46205474873) |
| 2026-11-30 | 2 | 0 | 3 | [08:17:51 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46327762923) |
| 2026-12-01 | 1 | 0 | 0 | [08:18:01 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46543623567) |
| 2026-12-02 | 4 | 2 | 0 | [08:17:53 部署完成](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46777215841) |
| 2026-12-03 | 0 | 6 | 0 | [校验失败](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/47001702083) |
| 2026-12-04 | 0 | 6 | 0 | [校验失败](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/47234649360) |
| 2026-12-05 | 0 | 6 | 0 | [校验失败](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/47452980082) |

11 月 27 日的 08:15、08:45、10:15 三次本机任务均遇到铜源 HTTP 错误。恢复来自 [GitHub 原生定时 45967511300](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45967511300)，计划表达式为 UTC `15 0 * * *`。该运行北京时间 16:40:34 创建，16:41:19 生成快照，16:43:14 完成部署，[浏览器验证 45967860824](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45967860824)通过。由此能确定首次观测到恢复的运行，无法确定上游恢复的精确时刻。

12 月 2 日凌晨有三次原生定时到达，均计入当天。08:15 的本机任务发布了窗口内最后一份快照，铜源仍失败。该快照两项利差均已通过 11 月 30 日的同日核验。自 [08:45 的更新](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46781523746) 起，页面测试读取真实快照却固定要求显示“尚未完成”，导致更新在取数前退出。12 月 3 日至 5 日没有新快照、部署或实际浏览器验收。失败任务可能上传上一次的源记录，本表只认与当次运行匹配的新快照。

[逐次证据](evidence.json)保留本机时段、运行 ID 和链接、步骤结论、生成时间、SHA-256、源状态与指标日期、部署和浏览器报告。每份快照按 Git 原始字节重算 SHA-256 并与该提交的 `data/source_evidence.json` 核对。浏览器报告按实际读取的更新链接与触发信息关联，跳过的检查不计通过。下表时间为北京时间。

| 生成时间 | 来源 | 抓取状态 | 快照版本 | 更新运行 | 浏览器运行 |
|---|---|---|---|---|---|
| 2026-11-26 08:15:39 | 本机 | ok | [ee520a8](https://github.com/weixb1818-cmyk/global-market-monitor/blob/ee520a8ba90bb97cccfb919f07f0c18b4b7f2c2b/data/snapshot.json) | [45727380733](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45727380733) | [45727688184](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45727688184) |
| 2026-11-27 08:15:52 | 本机 | partial | [9a180c0](https://github.com/weixb1818-cmyk/global-market-monitor/blob/9a180c0603155d44a9b3635419adc5bbbb098254/data/snapshot.json) | [45915631383](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45915631383) | [45915871566](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45915871566) |
| 2026-11-27 08:45:54 | 本机 | partial | [184e70c](https://github.com/weixb1818-cmyk/global-market-monitor/blob/184e70caece03a32d0216421e64a267811f6b876/data/snapshot.json) | [45918548558](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45918548558) | [45918799025](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45918799025) |
| 2026-11-27 10:15:58 | 本机 | partial | [f913ac7](https://github.com/weixb1818-cmyk/global-market-monitor/blob/f913ac7e4cad0875de6e6b1f87a9940b440e88be/data/snapshot.json) | [45927208552](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45927208552) | [45927491554](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45927491554) |
| 2026-11-27 16:41:19 | GitHub 定时 | ok | [b7835c6](https://github.com/weixb1818-cmyk/global-market-monitor/blob/b7835c62e713a36a4b4bb8ca4288ccf8c888241c/data/snapshot.json) | [45967511300](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45967511300) | [45967860824](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/45967860824) |
| 2026-11-28 08:15:55 | 本机 | ok | [d342736](https://github.com/weixb1818-cmyk/global-market-monitor/blob/d3427369d60a58c9c9911b15a053dd8313a614da/data/snapshot.json) | [46086868263](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46086868263) | [46087117556](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46087117556) |
| 2026-11-29 08:15:40 | 本机 | ok | [5a930d8](https://github.com/weixb1818-cmyk/global-market-monitor/blob/5a930d812472f58d49f430631af4c682c97232e6/data/snapshot.json) | [46205474873](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46205474873) | [46205709712](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46205709712) |
| 2026-11-30 08:15:54 | 本机 | partial | [c75c174](https://github.com/weixb1818-cmyk/global-market-monitor/blob/c75c1742d51d21ee3da0a72f0b97b8e7a31bdc6f/data/snapshot.json) | [46327762923](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46327762923) | [46328043709](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46328043709) |
| 2026-11-30 08:45:38 | 本机 | ok | [7bf5aaa](https://github.com/weixb1818-cmyk/global-market-monitor/blob/7bf5aaa73889f72629b1ab1cb461741f340deaf8/data/snapshot.json) | [46330758319](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46330758319) | [46330991898](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46330991898) |
| 2026-12-01 08:15:58 | 本机 | ok | [768c4a6](https://github.com/weixb1818-cmyk/global-market-monitor/blob/768c4a6132935117cb5deddf50b9ba5aaa540791/data/snapshot.json) | [46543623567](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46543623567) | [46544049741](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46544049741) |
| 2026-12-02 00:11:15 | GitHub 定时 | partial | [ca322a6](https://github.com/weixb1818-cmyk/global-market-monitor/blob/ca322a68397e5fe3cd394b2c32f0f7a793611db8/data/snapshot.json) | [46687937872](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46687937872) | [46688611281](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46688611281) |
| 2026-12-02 00:41:58 | GitHub 定时 | partial | [2178a84](https://github.com/weixb1818-cmyk/global-market-monitor/blob/2178a841250a7fe1f16e4391235e180df2563d5b/data/snapshot.json) | [46694186834](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46694186834) | [46694765334](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46694765334) |
| 2026-12-02 03:10:35 | GitHub 定时 | partial | [3e4becc](https://github.com/weixb1818-cmyk/global-market-monitor/blob/3e4becced37a1767ea2f0499a7d1acc6484f2a95/data/snapshot.json) | [46723135197](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46723135197) | [46723672140](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46723672140) |
| 2026-12-02 08:15:55 | 本机 | partial | [7cd9664](https://github.com/weixb1818-cmyk/global-market-monitor/blob/7cd9664ce3a99b21917ae7dc1b0e94a03b45a774/data/snapshot.json) | [46777215841](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46777215841) | [46777643615](https://github.com/weixb1818-cmyk/global-market-monitor/actions/runs/46777643615) |
