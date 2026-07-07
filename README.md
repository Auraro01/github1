# 水文监测站基础环境搭建手册
## 一、用户与用户组规划
1. 共享业务组：hydro
2. 主管理员：asdf（系统部署、文档总维护）
3. 运维账号：operator（设备采集、现场运维操作）
4. 分析账号：analyst（水文数据解析、报表统计）

## 二、共享目录配置规范
目录路径：/data/hydro
属主：asdf，属组：hydro
权限：775，已开启SGID，目录内新建文件自动归属hydro组，组内用户互相读写。
部署命令：
groupadd hydro
usermod -aG hydro asdf
useradd -m -G hydro operator
useradd -m -G hydro analyst
mkdir -p /data/hydro
chown asdf:hydro /data/hydro
chmod 775 /data/hydro
chmod g+s /data/hydro

## 三、Git版本管理配置
仓库路径：/data/hydro
主用户asdf本地仓库签名：
user.name=asdf
user.email=asdf@hydro.monitor
其他用户登录后自行执行本地配置：
# operator
git config --local user.name "operator"
git config --local user.email "operator@hydro.monitor"
# analyst
git config --local user.name "analyst"
git config --local user.email "analyst@hydro.monitor"

## 四、团队协作规范
1. asdf：整体环境搭建、手册框架维护、权限调整
2. operator：补充采集程序、硬件运维章节
3. analyst：补充数据处理、统计脚本相关内容
4. 提交备注格式：[用户名] 修改内容简述示例：
[asdf] 完善目录权限部署步骤

## 五、operator 硬件运维实操步骤
1. 水位传感器上电自检流程
2. 采集程序启动/停止命令
3. 故障日志查看路径 /data/hydro/log
4. 传感器线路故障排查清单
