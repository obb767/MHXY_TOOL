# 梦幻工具（MHXY Tool）

一款开箱即用、纯本地运行的《梦幻西游》实用工具，自带运行环境，双击启动后在后台静默运行，打开浏览器访问 `http://localhost:8080` 即可使用。

> 当前版本：**v1.0.0**

## 核心功能

- **慈心渡鬼（善恶棋盘）**：智能推演最优落子、宝箱标注与自动下棋、自定义战斗喜好、东海湾/大唐国境/长寿郊外坐标标点
- **捉鬼标点**：23 张场景底图实时识别坐标标点、大小鬼双槽自动清理、防重计数统计
- **智能导航**：59 张全场景地图 + 154 条跨图路线 + 关联旗子背包最优路线规划、挖宝/师门/打图坐标识别
- **降妖伏魔（铃铛）**：旗子背包管理、驿站智能路线、怯弱妖逃跑提醒
- **跑商助手**：五大主城 15 种商品比价、多角色进价与盈亏统计、刷新倒计时
- **自动答题**：16,000+ 科举/师门/看图题库、战斗中自动暂停
- **角色状态监测**：人物血蓝/专注/愤怒监测、召唤兽血蓝、自动战斗剩余回合、验证弹窗声音提醒
- **体活监控 / 计时日程 / 物价收益 / 摊位扫描 / 笔记待办**：所有配置与记录均安全保存在本地

## 下载与使用

前往本仓库 **[Releases](https://github.com/obb767/MHXY_TOOL/releases)** 页面下载对应系统安装包：

- **Windows 安装版 (x64)**：`MhxyWebService-1.0.0-windows-x64.exe`
- **Windows 绿色免安装 (x64)**：`MhxyWebService-1.0.0-windows-x64.zip`
- **macOS Apple 芯片 (M1/M2/M3/M4)**：`MhxyWebService-1.0.0-macos-arm64.dmg`
- **macOS Intel 芯片**：`MhxyWebService-1.0.0-macos-x64.dmg`
- **Linux (x64)**：`MhxyWebService-1.0.0-linux-x64.tar.gz`

### 本机启动

1. 安装或解压后直接双击运行 `MhxyWebService`（后台静默启动，无黑框窗口）。
2. 打开浏览器访问 **`http://localhost:8080`** 即可使用；Windows 右键系统托盘图标可快速打开页面或退出后台服务。

## 简易局域网使用

可将「梦幻工具」部署在局域网内任意一台**服务设备**（如闲置电脑、Mac、小主机等）上集中提供服务；运行《梦幻西游》的**游戏设备**无需安装任何程序，直接通过浏览器访问即可使用。

### 网络拓扑图

```mermaid
flowchart LR
    subgraph SERVER["服务设备（Windows / macOS / Linux）"]
        APP["梦幻工具服务<br/>监听端口 :8080"]
    end

    ROUTER(("局域网路由器 / Wi-Fi"))

    subgraph GAME["游戏设备（运行《梦幻西游》）"]
        BROWSER["浏览器直连<br/>http://192.168.x.x:8080"]
    end

    subgraph OTHER["手机 / 平板（可选）"]
        MOBILE["浏览器查看看板<br/>http://192.168.x.x:8080"]
    end

    APP <--> ROUTER
    ROUTER <--> BROWSER
    ROUTER <--> MOBILE
```

### 使用步骤

1. **启动服务设备**：在提供服务的设备上双击运行 `MhxyWebService`（默认监听 `8080` 端口）。
2. **查看服务设备局域网 IP**：
   - **Windows**：按 `Win + R` 输入 `cmd` 回车，执行 `ipconfig`，查看「IPv4 地址」（例如 `192.168.1.100`）。
   - **macOS**：打开「系统设置 → 网络」查看当前 IP 地址。
   - **Linux**：终端执行 `hostname -I`。
3. **游戏设备浏览器访问**：在运行《梦幻西游》的设备上打开浏览器，访问 `http://<服务设备IP>:8080`（例如 `http://192.168.1.100:8080`）即可直接使用。

> **小提示**
> - 若游戏设备无法打开页面，请在服务设备的系统防火墙中放行 `8080` 端口（TCP 入站），并确认设备处于同一局域网下。
> - 在游戏设备通过局域网 IP 使用**屏幕捕获**类功能（如捉鬼标点、自动答题、状态监测等）时，若浏览器提示无法调用录屏，请在 Chrome / Edge 地址栏打开 `chrome://flags/#unsafely-treat-insecure-origin-as-secure`（Edge 为 `edge://flags/#unsafely-treat-insecure-origin-as-secure`），填入 `http://<服务设备IP>:8080` 并设为 **Enabled**，重启浏览器即可正常捕获。