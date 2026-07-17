在自动化运维里，Shell 和 Python 并不是替代关系，而是分工协作。Shell 适合做“胶水层”：串联命令、处理管道、快速批量执行；Python 更适合做“业务层”：处理复杂逻辑、异常重试、结构化日志和接口交互。我的经验是，简单任务优先用 Shell，涉及解析、判断、状态回滚时优先用 Python，这样脚本更可维护，也更容易排查问题。

一个常见场景是服务巡检与自动拉起。下面这段 Python 脚本会检查 `nginx` 状态，若服务异常则尝试重启，并输出执行结果，适合放入 `cron` 或 `systemd timer` 中周期执行：

```python
#!/usr/bin/env python3
import subprocess
import sys

SERVICE = "nginx"

def run(cmd):
    return subprocess.run(cmd, capture_output=True, text=True)

status = run(["systemctl", "is-active", SERVICE])
if status.returncode == 0:
    print(f"{SERVICE} is running")
    sys.exit(0)

print(f"{SERVICE} is down, restarting...")
restart = run(["sudo", "systemctl", "restart", SERVICE])
if restart.returncode != 0:
    print(restart.stderr.strip() or "restart failed")
    sys.exit(1)

check = run(["systemctl", "is-active", SERVICE])
print(f"{SERVICE} restart result: {check.stdout.strip()}")
sys.exit(check.returncode)
```

最佳实践上，运维脚本要做到三点：一是幂等，重复执行不应产生副作用；二是可观测，日志、退出码、告警要清晰；三是可配置，避免把环境信息硬编码到脚本里。Shell 负责快速编排，Python 负责可靠控制，两者结合能显著提升自动化运维的稳定性与效率。

相关技术资源与扩展阅读
- https://about-ayx-app.com.cn
- https://index-ayx-app.com.cn
- https://home-ayx-app.com.cn
- https://go-ayx-app.com.cn
