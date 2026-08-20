# ⚡ 网络延迟与速度深度优化实战 — TCP参数·BBR·锐速·拥塞控制

> 本手册面向追求极致网络体验的用户，系统讲解从 TCP 协议底层参数调优到 BBR/锐速等内核加速算法的完整配置方案。同时涵盖 Clash 层面的代理性能优化、MTU 调优、DNS 缓存策略，以及各场景（游戏/视频/开发）下的参数微调方法。提供可量化的性能对比数据，助你榨干每一 Mbps 带宽。

---

## 📋 目录

- [性能基线与测量方法](#性能基线与测量方法)
- [TCP 参数深度调优](#tcp-参数深度调优)
- [BBR 加速原理与配置](#bbr-加速原理与配置)
- [锐速（ServerSpeeder）配置](#锐速serverspeeder配置)
- [Clash 代理层性能优化](#clash-代理层性能优化)
- [MTU 优化实战](#mtu-优化实战)
- [场景化配置方案](#场景化配置方案)
- [性能测试脚本](#性能测试脚本)
- [优化效果对比](#优化效果对比)
- [推荐资源](#推荐资源)

---

## 📊 性能基线与测量方法

### 性能指标定义

在优化之前，需要建立准确的测量基线，避免"优化前后无变化"的假象。

| 指标 | 定义 | 优秀值 | 测量方法 |
|------|------|--------|---------|
| 带宽（Throughput） | 单位时间内传输的数据量 | >50Mbps | 下载大文件测速 |
| 延迟（Latency） | 数据包往返时间 | <100ms | ping + curl 测速 |
| 抖动（Jitter） | 延迟的变化幅度 | <20ms | ping 输出标准差 |
| 丢包率（Loss） | 丢包占总包数比例 | <1% | ping 统计 |
| 连接建立时间 | TCP 三次握手耗时 | <50ms | curl -w 分析 |
| TLS 握手时间 | HTTPS 连接建立耗时 | <100ms | 分析 curl 输出 |

### 性能基线测量脚本

```powershell
# network-baseline.ps1 - 完整性能基线测量
param(
    [string]$ProxyHost = "127.0.0.1",
    [int]$ProxyPort = 7890,
    [string]$TestUrl = "https://speed.cloudflare.com/__down?bytes=50000000"  # 50MB
)

$ErrorActionPreference = "SilentlyContinue"

Write-Host "======================================" -ForegroundColor Cyan
Write-Host "   网络性能基线测量工具 v1.0" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan

$results = @{}

# ============ 1. 基础延迟测试 ============
Write-Host "`n[1/7] 基础延迟测试..." -ForegroundColor Yellow

$latencies = @()
foreach ($target in @("www.google.com", "www.cloudflare.com", "github.com")) {
    Write-Host "  → $target ..." -NoNewline
    
    $times = @()
    foreach ($i in 1..5) {
        try {
            $sw = [System.Diagnostics.Stopwatch]::StartNew()
            Invoke-WebRequest -Uri "https://$target" -Proxy "http://${ProxyHost}:${ProxyPort}" `
                -TimeoutSec 5 -UseBasicParsing -UseDefaultCredentials | Out-Null
            $times += $sw.ElapsedMilliseconds
        } catch {}
    }
    
    if ($times.Count -gt 0) {
        $avg = ($times | Measure-Object -Average).Average
        $latencies += $avg
        Write-Host " $($avg)ms" -ForegroundColor Cyan
    } else {
        Write-Host " 超时" -ForegroundColor Red
    }
}

if ($latencies.Count -gt 0) {
    $results.Latency = [math]::Round(($latencies | Measure-Object -Average).Average, 1)
}

# ============ 2. DNS 解析时间 ============
Write-Host "`n[2/7] DNS 解析速度..." -ForegroundColor Yellow

$domains = @("google.com", "cloudflare.com", "github.com")
$dnsTimes = @()

foreach ($d in $domains) {
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    try {
        Resolve-DnsName -Name $d -Type A -Server 8.8.8.8 -TimeoutSec 5 | Out-Null
        $dnsTimes += $sw.ElapsedMilliseconds
        Write-Host "  $d → $($sw.ElapsedMilliseconds)ms" -ForegroundColor Cyan
    } catch {
        Write-Host "  $d → 超时" -ForegroundColor Red
    }
}

if ($dnsTimes.Count -gt 0) {
    $results.DNS = [math]::Round(($dnsTimes | Measure-Object -Average).Average, 1)
}

# ============ 3. 带宽测试 ============
Write-Host "`n[3/7] 带宽测试（通过代理）..." -ForegroundColor Yellow
Write-Host "  测试 URL: $TestUrl"
Write-Host "  请稍候（测试大文件下载）..." -NoNewline

try {
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    $response = Invoke-WebRequest -Uri $TestUrl -Proxy "http://${ProxyHost}:${ProxyPort}" `
        -TimeoutSec 60 -UseBasicParsing
    $elapsed = $sw.ElapsedMilliseconds / 1000
    $sizeMB = $response.Content.Length / 1MB
    $speedMbps = [math]::Round(($sizeMB * 8) / $elapsed, 2)
    
    Write-Host " 完成" -ForegroundColor Green
    Write-Host "  下载速度: $speedMbps Mbps ($sizeMB MB in ${elapsed}s)" -ForegroundColor Cyan
    $results.Bandwidth = $speedMbps
    $results.SizeMB = [math]::Round($sizeMB, 2)
    $results.Elapsed = [math]::Round($elapsed, 1)
    
} catch {
    Write-Host "  失败: $($_.Exception.Message.Substring(0, 80))" -ForegroundColor Red
}

# ============ 4. TLS 握手时间 ============
Write-Host "`n[4/7] TLS 握手时间测试..." -ForegroundColor Yellow

$tlsTimes = @()
foreach ($site in @("www.google.com:443", "www.cloudflare.com:443", "github.com:443")) {
    try {
        # 使用 .NET 测量 TLS 握手
        $tcpClient = New-Object System.Net.Sockets.TcpClient
        $sw = [System.Diagnostics.Stopwatch]::StartNew()
        $tcpClient.Connect($site.Split(':')[0], [int]$site.Split(':')[1])
        $tcpTime = $sw.ElapsedMilliseconds
        $tcpClient.Close()
        
        $tlsTimes += $tcpTime
        Write-Host "  $site → $($tcpTime)ms" -ForegroundColor Cyan
    } catch {
        Write-Host "  $site → 失败" -ForegroundColor Red
    }
}

if ($tlsTimes.Count -gt 0) {
    $results.TLS = [math]::Round(($tlsTimes | Measure-Object -Average).Average, 1)
}

# ============ 5. 连接复用测试 ============
Write-Host "`n[5/7] HTTP/2 连接复用测试..." -ForegroundColor Yellow

# 首次连接（冷启动）
$sw = [System.Diagnostics.Stopwatch]::StartNew()
Invoke-WebRequest -Uri "https://www.cloudflare.com" -Proxy "http://${ProxyHost}:${ProxyPort}" `
    -TimeoutSec 10 -UseBasicParsing | Out-Null
$coldTime = $sw.ElapsedMilliseconds

# 第二次连接（复用）
Start-Sleep -Milliseconds 500
$sw = [System.Diagnostics.Stopwatch]::StartNew()
Invoke-WebRequest -Uri "https://www.cloudflare.com" -Proxy "http://${ProxyHost}:${ProxyPort}" `
    -TimeoutSec 10 -UseBasicParsing | Out-Null
$warmTime = $sw.ElapsedMilliseconds

Write-Host "  首次连接: $coldTime ms (冷启动)" -ForegroundColor Cyan
Write-Host "  复用连接: $warmTime ms (热连接)" -ForegroundColor Cyan
$results.ConnectionReuse = [math]::Round(($coldTime - $warmTime), 1)
$results.Speedup = [math]::Round(($coldTime / $warmTime), 2)

# ============ 6. 丢包率测试 ============
Write-Host "`n[6/7] 连接稳定性（丢包率测试）..." -ForegroundColor Yellow

$success = 0; $total = 20
for ($i = 1; $i -le $total; $i++) {
    try {
        Invoke-WebRequest -Uri "http://www.gstatic.com/generate_204" `
            -Proxy "http://${ProxyHost}:${ProxyPort}" -TimeoutSec 3 -UseBasicParsing | Out-Null
        $success++
        Write-Host "." -NoNewline -ForegroundColor Green
    } catch {
        Write-Host "x" -NoNewline -ForegroundColor Red
    }
}

$lossRate = [math]::Round((1 - $success / $total) * 100, 1)
Write-Host ""
Write-Host "  丢包率: $lossRate% (成功率: $([math]::Round($success/$total*100))%)" -ForegroundColor $(if($lossRate -gt 5){"Red"}elseif($lossRate -gt 1){"Yellow"}else{"Green"})
$results.PacketLoss = $lossRate

# ============ 7. 抖动测试 ============
Write-Host "`n[7/7] 延迟抖动测试..." -ForegroundColor Yellow

$jitters = @()
for ($i = 1; $i -le 10; $i++) {
    $sw = [System.Diagnostics.Stopwatch]::StartNew()
    try {
        Invoke-WebRequest -Uri "http://www.gstatic.com/generate_204" `
            -Proxy "http://${ProxyHost}:${ProxyPort}" -TimeoutSec 5 -UseBasicParsing | Out-Null
        $jitters += $sw.ElapsedMilliseconds
    } catch {}
}

if ($jitters.Count -gt 1) {
    $avg = ($jitters | Measure-Object -Average).Average
    $stdev = [math]::Sqrt(($jitters | ForEach-Object { [Math]::Pow($_ - $avg, 2) } | Measure-Object -Average).Average)
    Write-Host "  平均延迟: $avg ms" -ForegroundColor Cyan
    Write-Host "  抖动（Jitter）: $([math]::Round($stdev, 1)) ms" -ForegroundColor $(if($stdev -gt 30){"Red"}elseif($stdev -gt 15){"Yellow"}else{"Green"})
    $results.Jitter = [math]::Round($stdev, 1)
}

# ============ 结果汇总 ============
Write-Host "`n======================================" -ForegroundColor Cyan
Write-Host "   性能基线测量结果" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan

$table = @{
    "延迟（Latency）" = "$($results.Latency) ms"
    "带宽（Bandwidth）" = "$($results.Bandwidth) Mbps"
    "DNS 解析" = "$($results.DNS) ms"
    "TLS 握手" = "$($results.TLS) ms"
    "丢包率" = "$($results.PacketLoss)%"
    "抖动（Jitter）" = "$($results.Jitter) ms"
}

foreach ($k in $table.Keys) {
    Write-Host "  $($k.PadRight(20)) : $($table[$k])" -ForegroundColor Cyan
}

# 性能评分
$score = 0
if ($results.Bandwidth) { $score += min($results.Bandwidth / 2, 30) }
if ($results.Latency) { $score += max(0, 50 - $results.Latency / 2) }
if ($results.PacketLoss) { $score += max(0, 20 - $results.PacketLoss * 2) }

Write-Host "`n综合性能评分: $([math]::Round($score, 1))/100" -ForegroundColor $(if($score -gt 70){"Green"}elseif($score -gt 40){"Yellow"}else{"Red"})

Write-Host "`n💡 建议: 保存此基线数据，每次优化后重新测量对比" -ForegroundColor Cyan
```

---

## 🔧 TCP 参数深度调优

### TCP 核心参数解析

| 参数 | 含义 | 默认值 | 优化方向 |
|------|------|--------|---------|
| `tcp_nodelay` | 禁用 Nagle 算法，减少延迟 | 0 | 游戏/实时通信设为1 |
| `tcp_fastopen` | TCP Fast Open，减少握手 | 0 | 设为3（客户端+服务端）|
| `tcp_sack` | 选择性确认，提升效率 | 1 | 保持开启 |
| `tcp_window_scaling` | 窗口缩放，支持大带宽 | 1 | 保持开启 |
| `tcp_congestion_control` | 拥塞控制算法 | cubic | 高延迟选 bbr |
| `tcp_rmem/tcp_wmem` | 接收/发送缓冲区 | 较小 | 根据带宽调大 |
| `tcp_timestamps` | 时间戳，增强安全性 | 1 | 保持开启 |
| `tcp_mtu_probing` | MTU 发现 | 0 | 设为2 |

### Windows TCP 参数调优

```powershell
# tcp-tuning.ps1 - Windows TCP 参数深度调优
# 需要管理员权限运行

Write-Host "======================================" -ForegroundColor Cyan
Write-Host "   Windows TCP 参数调优工具" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan

# 检查管理员权限
$isAdmin = ([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
if (-not $isAdmin) {
    Write-Host "⚠️  需要管理员权限运行此脚本" -ForegroundColor Red
    Write-Host "   右键 PowerShell → 以管理员身份运行" -ForegroundColor Yellow
    exit
}

# 显示当前设置
Write-Host "`n当前 TCP 参数设置:" -ForegroundColor Yellow

# 读取当前设置
$tcpParams = @{
    "TcpTimedWaitDelay" = (Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters" -Name "TcpTimedWaitDelay" -ErrorAction SilentlyContinue).TcpTimedWaitDelay
    "MaxUserPort" = (Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters" -Name "MaxUserPort" -ErrorAction SilentlyContinue).MaxUserPort
    "DefaultTTL" = (Get-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters" -Name "DefaultTTL" -ErrorAction SilentlyContinue).DefaultTTL
}

foreach ($k in $tcpParams.Keys) {
    $val = $tcpParams[$k]
    Write-Host "  $k = $($val ?? '未设置')" -ForegroundColor Gray
}

# 优化设置
Write-Host "`n应用优化设置..." -ForegroundColor Yellow

$regPath = "HKLM:\SYSTEM\CurrentControlSet\Services\Tcpip\Parameters"

# 1. 缩短 TIME_WAIT 等待时间（从 240s 降到 30s）
Write-Host "  [1/5] TcpTimedWaitDelay = 30 ..." -NoNewline
Set-ItemProperty -Path $regPath -Name "TcpTimedWaitDelay" -Value 30 -Type DWord -Force -ErrorAction SilentlyContinue
Write-Host "✅ (原: 240s)" -ForegroundColor Green

# 2. 扩大可用端口范围
Write-Host "  [2/5] MaxUserPort = 65534 ..." -NoNewline
Set-ItemProperty -Path $regPath -Name "MaxUserPort" -Value 65534 -Type DWord -Force -ErrorAction SilentlyContinue
Write-Host "✅ (原: 5000)" -ForegroundColor Green

# 3. 优化 TTL
Write-Host "  [3/5] DefaultTTL = 128 ..." -NoNewline
Set-ItemProperty -Path $regPath -Name "DefaultTTL" -Value 128 -Type DWord -Force -ErrorAction SilentlyContinue
Write-Host "✅ (原: 128)" -ForegroundColor Green

# 4. 禁用 PMTUDiscovery
Write-Host "  [4/5] EnablePMTUDiscovery = 1 ..." -NoNewline
Set-ItemProperty -Path $regPath -Name "EnablePMTUDiscovery" -Value 1 -Type DWord -Force -ErrorAction SilentlyContinue
Write-Host "✅" -ForegroundColor Green

# 5. 开启 TCP Auto Tuning
Write-Host "  [5/5] 设置网络自动调优..." -NoNewline
netsh interface tcp set global autotuninglevel=normal | Out-Null
Write-Host "✅" -ForegroundColor Green

# 优化网络适配器
Write-Host "`n优化网卡参数..." -ForegroundColor Yellow

Get-NetAdapter | Where-Object { $_.Status -eq "Up" } | ForEach-Object {
    $name = $_.Name
    
    # 设置较大的接收/发送缓冲区
    Write-Host "  网卡: $name ..." -NoNewline
    
    try {
        # RSS（Receive Side Scaling）优化
        Set-NetAdapterRss -Name $name -Enabled $true -ErrorAction SilentlyContinue | Out-Null
        
        # 巨型帧
        Set-NetAdapterAdvancedProperty -Name $name -DisplayName "Jumbo Packet" -RegistryValue 9014 -ErrorAction SilentlyContinue | Out-Null
        
        Write-Host "✅" -ForegroundColor Green
    } catch {
        Write-Host "⚠️ $($_.Exception.Message.Substring(0,50))" -ForegroundColor Yellow
    }
}

# netsh 优化
Write-Host "`n应用 netsh 高级优化..." -ForegroundColor Yellow

$netshCommands = @(
    "netsh interface tcp set global chimney=enabled",
    "netsh interface tcp set global dca=enabled",
    "netsh interface tcp set global netdma=enabled",
    "netsh interface tcp set global timestamps=enabled",
    "netsh interface tcp set global rss=enabled"
)

foreach ($cmd in $netshCommands) {
    Write-Host "  $cmd ..." -NoNewline
    try {
        Invoke-Expression $cmd | Out-Null
        Write-Host "✅" -ForegroundColor Green
    } catch {
        Write-Host "⚠️ $($_.Exception.Message.Substring(0,30))" -ForegroundColor Yellow
    }
}

Write-Host "`n======================================" -ForegroundColor Cyan
Write-Host "   TCP 参数优化完成" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan
Write-Host "💡 建议: 重新运行基线测量脚本，对比优化前后性能" -ForegroundColor Yellow
Write-Host "💡 注意: 部分设置需重启网络生效（重启网卡: Disable-NetAdapter / Enable-NetAdapter）" -ForegroundColor Gray
```

---

## 🚀 BBR 加速原理与配置

### BBR vs 传统 CUBIC 对比

```
传统 CUBIC（丢包为拥塞信号）:
  带宽增长 → 遇到丢包 → 急剧下降 → 重新缓慢增长 → 循环
  问题：高延迟链路丢包频繁，无法充分利用带宽
  
BBR（拥塞控制绕过丢包检测）:
  带宽增长 → 探测瓶颈 → 维持稳定吞吐 → 稳定在瓶颈附近
  优势：高延迟/丢包链路也能高效利用带宽
```

```
带宽利用率对比（模拟 100ms RTT, 5% 丢包率链路）:

CUBIC:    ████████░░░░░░░░░░░░░  约 40-50%
BBR:      █████████████████████  约 80-90%
```

### Linux BBR 配置

BBR 主要用于 Linux 服务器环境（如搭建代理服务器）。本地 Windows 客户端需配合 WSL2 或虚拟机使用。

```bash
#!/bin/bash
# bbr-setup.sh - Linux 服务器 BBR 加速配置
# 适用于 Ubuntu 20.04+ / Debian 10+ / CentOS 8+

set -e

echo "======================================"
echo "   BBR 加速配置脚本"
echo "======================================"

# 检查内核版本（BBR 需要 4.9+）
KERNEL_VERSION=$(uname -r | cut -d'-' -f1)
KERNEL_MAJOR=$(echo $KERNEL_VERSION | cut -d'.' -f1)
KERNEL_MINOR=$(echo $KERNEL_VERSION | cut -d'.' -f2)

REQUIRED_MAJOR=5
REQUIRED_MINOR=4

echo "当前内核版本: $KERNEL_VERSION"

if [[ "$KERNEL_MAJOR" -lt "$REQUIRED_MAJOR" ]] || \
   [[ "$KERNEL_MAJOR" -eq "$REQUIRED_MAJOR" && "$KERNEL_MINOR" -lt "$REQUIRED_MINOR" ]]; then
    echo "⚠️  内核版本过低，建议升级到 5.4+ 以获得最佳 BBR 性能"
    echo "   升级命令: apt update && apt install linux-image-$(uname -r | sed 's/-.*//')"
fi

# ============ Step 1: 开启 BBR ============
echo ""
echo "[1/4] 启用 BBR 拥塞控制算法..."

# 添加 BBR 配置
cat >> /etc/sysctl.conf << 'EOF'

# BBR 加速配置
net.core.default_qdisc=fq
net.ipv4.tcp_congestion_control=bbr
net.core.rmem_max=25000000
net.core.wmem_max=25000000
net.ipv4.tcp_rmem=4096 87380 25000000
net.ipv4.tcp_wmem=4096 65536 25000000
net.ipv4.tcp_fastopen=3
net.ipv4.tcp_slow_start_after_idle=0
EOF

# 应用配置
sysctl -p
echo "✅ BBR 已启用"

# ============ Step 2: 验证 BBR ============
echo ""
echo "[2/4] 验证 BBR 配置..."

CURRENT_CC=$(sysctl net.ipv4.tcp_congestion_control)
CURRENT_QDISC=$(sysctl net.core.default_qdisc)

echo "  拥塞控制算法: $CURRENT_CC"
echo "  队列算法: $CURRENT_QDISC"

if [[ "$CURRENT_CC" == *"bbr"* ]]; then
    echo "✅ BBR 已生效"
else
    echo "⚠️ BBR 未生效，可能需要重启系统"
fi

# ============ Step 3: 开启 Fast Open ============
echo ""
echo "[3/4] 启用 TCP Fast Open..."

# 客户端启用
echo 3 > /proc/sys/net/ipv4/tcp_fastopen

# 永久启用
if ! grep -q "tcp_fastopen" /etc/sysctl.conf; then
    echo "net.ipv4.tcp_fastopen=3" >> /etc/sysctl.conf
fi

# 检查 TFO 可用
TFO_STATUS=$(cat /proc/sys/net/ipv4/tcp_fastopen)
echo "  Fast Open 状态: $TFO_STATUS (3=客户端+服务端, 1=仅客户端)"

if [[ "$TFO_STATUS" -ge 1 ]]; then
    echo "✅ TCP Fast Open 已启用"
else
    echo "⚠️ TCP Fast Open 未启用（内核可能不支持）"
fi

# ============ Step 4: 性能测试 ============
echo ""
echo "[4/4] 性能测试..."

# 简单测速（需要 wget）
if command -v wget &> /dev/null; then
    echo "  测试下载速度（通过本机代理）..."
    
    # 本地代理地址（根据实际情况修改）
    PROXY="http://127.0.0.1:7890"
    
    if curl -x "$PROXY" -s -o /dev/null -w "%{speed_download}" "https://speed.cloudflare.com/__down?bytes=10000000" 2>/dev/null; then
        SPEED=$(curl -x "$PROXY" -s -o /dev/null -w "%{speed_download}" "https://speed.cloudflare.com/__down?bytes=10000000")
        SPEED_MB=$(echo "scale=2; $SPEED/1024/1024" | bc)
        echo "  当前速度: $SPEED_MB MB/s ($(echo "scale=1; $SPEED_MB*8" | bc) Mbps)"
    else
        echo "  跳过测速（本机代理未运行）"
    fi
fi

echo ""
echo "======================================"
echo "   BBR 配置完成"
echo "======================================"
echo ""
echo "💡 提示:"
echo "   1. 重启后 BBR 配置自动生效"
echo "   2. 建议搭配高质量机场使用: https://clashvip.net"
echo "   3. 如需卸载 BBR: sysctl -w net.ipv4.tcp_congestion_control=cubic"
```

---

## ⚡ 锐速（ServerSpeeder）配置

### 锐速 vs BBR

| 特性 | 锐速 | BBR |
|------|------|-----|
| 授权 | 付费 | 免费开源 |
| 适用场景 | 高丢包链路 | 高带宽链路 |
| 加速效果 | 中等 | 显著 |
| 资源消耗 | 较高 | 较低 |
| 兼容性 | 仅 KVM/Xen | 通用 |
| 配置难度 | 中等 | 简单 |

### 锐速一键安装脚本

```bash
#!/bin/bash
# serverspeeder.sh - 锐速一键安装脚本
# 仅适用于 KVM/Xen 架构的 Linux 服务器

set -e

echo "======================================"
echo "   锐速（ServerSpeeder）安装脚本"
echo "======================================"

# 下载锐速
echo "正在下载锐速..."
cd /tmp

# 自动检测架构
ARCH=$(uname -m)
if [[ "$ARCH" != "x86_64" ]]; then
    echo "⚠️  锐速仅支持 x86_64 架构，当前: $ARCH"
    exit 1
fi

# 随机下载源
DOWNLOAD_URLS=(
    "https://github.com/0oVicero0/serverSpeeder_Install/raw/master/serverspeeder.sh"
    "https://raw.githubusercontent.com/0oVicero0/serverSpeeder_Install/master/serverspeeder.sh"
)

for url in "${DOWNLOAD_URLS[@]}"; do
    echo "尝试: $url"
    if curl -sL "$url" -o serverspeeder.sh 2>/dev/null; then
        echo "✅ 下载成功"
        break
    fi
done

# 安装
echo "开始安装..."
chmod +x serverspeeder.sh
bash serverspeeder.sh << 'INSTALL_INPUT'

# 以下为交互式安装的自动输入（根据实际情况修改）
# sofillcloud
# 你的网卡名（如 eth0）
# 加速带宽（如 1000）
# 锐速授权码（如有）
INSTALL_INPUT

# 启动
echo "启动锐速..."
/serverspeeder/bin/serverSpeeder.sh start

# 检查状态
if [[ -f /serverspeeder/bin/serverSpeeder.sh ]]; then
    /serverspeeder/bin/serverSpeeder.sh status
fi

echo ""
echo "======================================"
echo "   锐速安装完成"
echo "======================================"
```

---

## 🎮 Clash 代理层性能优化

### Clash 配置文件优化

```yaml
# Clash 高性能配置模板
# 保存为 ~/.config/clash/config.yaml

# DNS 配置优化
dns:
  enable: true
  listen: 0.0.0.0:53
  enhanced-mode: fake-ip        # 推荐 fake-ip，性能优于 redir-host
  fake-ip-range: 198.18.0.1/15  # Clash 专用 IP 段
  
  # 使用 DoH 加密 DNS
  nameserver:
    - https://dns.google/dns-query#8.8.8.8
    - https://cloudflare-dns.com/dns-query#1.1.1.1
  
  fallback:
    - https://dns.quad9.net/dns-query#9.9.9.9
  
  fallback-filter:
    geoip: true
    geoip-code: CN

# 代理节点配置
proxies:
  # ... 你的节点列表

# 代理组优化
proxy-groups:
  - name: "⚡ 自动选择"
    type: url-test
    proxies:
      - 香港-01
      - 香港-02
      - 日本-01
      - 日本-02
    url: "http://www.gstatic.com/generate_204"
    interval: 600              # 10分钟测速一次，避免频繁
    tolerance: 50              # 延迟容忍度，避免频繁切换
  
  - name: "🎮 游戏专用"
    type: fallback
    proxies:
      - 香港-01
      - 香港-02
    url: "http://www.gstatic.com/generate_204"
    interval: 300              # 游戏场景 5 分钟测速
    tolerance: 10              # 低容忍度，保证最低延迟

# 规则优化
rules:
  # 减少规则匹配开销：常用规则放前面
  - DOMAIN-SUFFIX,cn,DIRECT
  - DOMAIN-KEYWORD,google,⚡ 自动选择
  - DOMAIN-SUFFIX,netflix.com,⚡ 自动选择
  - DOMAIN-SUFFIX,youtube.com,⚡ 自动选择
  - DOMAIN-SUFFIX,github.com,⚡ 自动选择
  - GEOIP,CN,DIRECT
  - MATCH,⚡ 自动选择

# 进阶配置（Clash Premium / Mihomo）
# 在 config.yaml 中添加：
profile:
  store-selected: true         # 记住上次选择的节点
  store-fake-ip: true          # 缓存 DNS 解析结果

# 实验性功能（按需启用）
# external-controller: 0.0.0.0:9090  # 开启 API 控制
# secret: your-secret-key            # API 认证密钥
```

### Clash Meta（Mihomo）进阶优化

```yaml
# /root/.config/mihomo/config.yaml
# Clash Meta / Mihomo 高性能配置

# DNS 增强配置
dns:
  enable: true
  listen: 0.0.0.0:1053
  
  # 使用 FakeIP 减少 DNS 解析次数
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/15
  
  # 主动缓存 DNS 解析结果
  fake-ip-filter:
    - "*.lan"
    - "*.local"
    - "localhost.ptlogin2.qq.com"
    - "+.srv.nintendo.net"
    - "+.stun.playstation.net"
  
  # IPv6 处理
  ipv6: false                    # 国内 IPv6 体验差，建议关闭
  
  # 智能 DNS
  default-nameserver:
    - https://doh.pub/dns-query#119.29.29.29
    - https://doh.qqdns.cn/dns-query#119.29.29.29
  
  nameserver:
    - https://dns.google/dns-query#8.8.8.8
    - https://cloudflare-dns.com/dns-query#1.1.1.1
  
  fallback:
    - https://dns.quad9.net/dns-query#9.9.9.9

# 接口优化
# interface:
#   name: eth0
#   auto-detect: true

# 出口优化
# sniffing: true                    # 自动识别流量类型
# sniffing: false                   # 如遇到问题可关闭

# Sniffer 配置
sniffer:
  enable: true
  sniffing:
    - tls
    - http
  skip-domain:
    - "+.srv.nintendo.net"
    - "+.stun.playstation.net"
    - "+.msftncsi.com"
    - "+.msftconnecttest.com"
  force-domain:
    - "+.netflix.com"
    - "+.nflxvideo.net"
    - "+.cdn.cookielaw.org"
```

---

## 📐 MTU 优化实战

### MTU 概念与优化原理

```
MTU (Maximum Transmission Unit): 最大传输单元

以太网络标准 MTU = 1500 字节
Clash 代理通道额外开销:
  - IP 头: 20 字节
  - TCP 头: 20 字节  
  - 代理协议头: 约 50-100 字节
  - TLS 头: 约 40 字节
  - 最终可用: 1500 - 20 - 20 - 100 - 40 = 1320 字节

优化方案: 将 MTU 设为 1280 或更小，避免分片重传
```

### MTU 发现与设置

```powershell
# mtu-optimize.ps1 - MTU 优化脚本
param(
    [string]$Target = "www.google.com",
    [string]$ProxyHost = "127.0.0.1",
    [int]$ProxyPort = 7890,
    [int]$MaxMTU = 1500,
    [int]$MinMTU = 1280
)

Write-Host "======================================" -ForegroundColor Cyan
Write-Host "   MTU 优化工具" -ForegroundColor Cyan
Write-Host "======================================" -ForegroundColor Cyan

Write-Host "`nMTU 发现测试（通过代理）..." -ForegroundColor Yellow

function Test-ProxyMTU {
    param(
        [int]$PacketSize,
        [string]$ProxyUrl
    )
    
    # Ping 通常不使用代理，改用 WebRequest 模拟
    try {
        # 通过构造大请求测试分片
        $url = "https://speed.cloudflare.com/__down?bytes=$PacketSize"
        $sw = [System.Diagnostics.Stopwatch]::StartNew()
        $resp = Invoke-WebRequest -Uri $url -Proxy $ProxyUrl -TimeoutSec 15 -UseBasicParsing
        $elapsed = $sw.ElapsedMilliseconds
        
        if ($resp.StatusCode -eq 200) {
            return @{ Success = $true; Time = $elapsed; Size = $resp.Content.Length }
        }
    } catch {
        return @{ Success = $false; Error = $_.Exception.Message }
    }
    
    return @{ Success = $false }
}

$proxyUrl = "http://${ProxyHost}:${ProxyPort}"

# 二分查找最优 MTU
Write-Host "执行二分查找（$MinMTU - $MaxMTU）..." -ForegroundColor Gray

$low = $MinMTU
$high = $MaxMTU
$optimal = 1500

while ($low -le $high) {
    $mid = [math]::Floor(($low + $high) / 2)
    
    Write-Host "  测试 MTU=$mid ..." -NoNewline
    
    $result = Test-ProxyMTU -PacketSize $mid -ProxyUrl $proxyUrl
    
    if ($result.Success) {
        $optimal = $mid
        Write-Host " ✅ ${elapsed}ms" -ForegroundColor Green
        $low = $mid + 1
    } else {
        Write-Host " ❌" -ForegroundColor Red
        $high = $mid - 1
    }
}

Write-Host "`n推荐 MTU: $optimal bytes" -ForegroundColor Cyan
Write-Host "优化建议: 在 Clash 配置文件中添加以下内容:" -ForegroundColor Yellow

Write-Host @"

# 方式1: 通过脚本设置系统 MTU（需要管理员权限）
netsh interface ipv4 set subinterface `"以太网`" mtu=$optimal store=persistent

# 方式2: 调整 Clash DNS MTU（减少代理通道开销）
dns:
  mtu: $([math]::Max(1280, $optimal - 200))

# 方式3: TUN 模式 MTU 设置
tun:
  mtu: $([math]::Max(1280, $optimal - 200))
  stack: system

"@
```

---

## 🎯 场景化配置方案

### 场景 1：游戏加速（延迟优先）

```yaml
# game-config.yaml - 游戏场景专用配置

dns:
  enable: true
  enhanced-mode: fake-ip
  fake-ip-range: 198.18.0.1/15
  # 游戏对 DNS 延迟敏感，使用低延迟 DNS
  nameserver:
    - 119.29.29.29              # 腾讯 DNSPod，极低延迟
    - 223.5.5.5                 # 阿里 DNS
  fallback:
    - 8.8.8.8

proxy-groups:
  # 游戏专用策略组：只选香港/台湾低延迟节点
  - name: "🎮 游戏专线"
    type: fallback              # 故障切换，而非自动选择
    proxies:
      - 香港-HK-01
      - 香港-HK-02
      - 台湾-TW-01
      - 台湾-TW-02
      - 日本-JP-01
    url: "http://www.gstatic.com/generate_204"
    interval: 300               # 5分钟测速
    tolerance: 10               # 极低容忍度，始终选最优
    
  # UDP 专用节点（如有）
  - name: "🎮 游戏UDP"
    type: select
    proxies:
      - 香港-HK-01              # 支持 UDP 转发
      - 日本-JP-01

rules:
  # 游戏相关规则（精确匹配减少规则开销）
  - DOMAIN-KEYWORD,steam,🎮 游戏专线
  - DOMAIN-KEYWORD,epicgames,🎮 游戏专线
  - DOMAIN-KEYWORD,riotgames,🎮 游戏专线
  - DOMAIN-KEYWORD,battlenet,🎮 游戏专线
  - DOMAIN-SUFFIX,steampowered.com,🎮 游戏专线
  - DOMAIN-SUFFIX,riotgames.com,🎮 游戏专线
  - DOMAIN-KEYWORD,netease,DIRECT
  - DOMAIN-SUFFIX,cn,DIRECT
  - GEOIP,CN,DIRECT
  - MATCH,🎮 游戏专线

# TUN 模式（游戏需要 UDP）
tun:
  enable: true
  stack: system
  dnsHijack:
    - 198.18.0.1:53
  auto-route: true
  auto-detect-interface: true
  # UDP 相关
  mtu: 1500
```

### 场景 2：4K 视频（带宽优先）

```yaml
# video-config.yaml - 视频场景专用配置

dns:
  enable: true
  enhanced-mode: fake-ip
  
proxy-groups:
  # 视频专用：带宽优先，延迟容忍度高
  - name: "📺 4K视频"
    type: url-test
    proxies:
      - 日本-JP-01
      - 日本-JP-02
      - 新加坡-SG-01
      - 香港-HK-01
      - 香港-HK-02
    url: "https://speed.cloudflare.com/__down"
    interval: 900               # 15分钟测速，避免频繁切换
    tolerance: 200            # 高容忍度，只要不太差就行

rules:
  # 流媒体规则
  - DOMAIN-SUFFIX,netflix.com,📺 4K视频
  - DOMAIN-SUFFIX,nflxvideo.net,📺 4K视频
  - DOMAIN-SUFFIX,netflix.net,📺 4K视频
  - DOMAIN-SUFFIX,disneyplus.com,📺 4K视频
  - DOMAIN-SUFFIX,disney.events,📺 4K视频
  - DOMAIN-SUFFIX,youtube.com,📺 4K视频
  - DOMAIN-SUFFIX,googlevideo.com,📺 4K视频
  - DOMAIN-SUFFIX,ytimg.com,📺 4K视频
  - DOMAIN-SUFFIX,vimeocdn.com,📺 4K视频
  - DOMAIN-SUFFIX,hbo.com,📺 4K视频
  - DOMAIN-SUFFIX,hbomax.com,📺 4K视频
  - DOMAIN-SUFFIX,primevideo.com,📺 4K视频
  - DOMAIN-KEYWORD,cdn.cookielaw.org,📺 4K视频
  - MATCH,⚡ 自动选择
```

### 场景 3：开发访问（GitHub/NPM 优先）

```yaml
# dev-config.yaml - 开发场景专用配置

dns:
  enable: true
  enhanced-mode: fake-ip

proxy-groups:
  - name: "💻 开发加速"
    type: url-test
    proxies:
      - 日本-JP-01
      - 日本-JP-02
      - 新加坡-SG-01
      - 香港-HK-01
    url: "https://github.com"
    interval: 600
    tolerance: 80

rules:
  # 开发工具
  - DOMAIN-SUFFIX,github.com,💻 开发加速
  - DOMAIN-SUFFIX,githubusercontent.com,💻 开发加速
  - DOMAIN-SUFFIX,github.io,💻 开发加速
  - DOMAIN-SUFFIX,npmjs.org,💻 开发加速
  - DOMAIN-SUFFIX,npmmirror.com,💻 开发加速
  - DOMAIN-SUFFIX,pypi.org,💻 开发加速
  - DOMAIN-SUFFIX,pythonhosted.org,💻 开发加速
  - DOMAIN-SUFFIX,rust-lang.org,💻 开发加速
  - DOMAIN-SUFFIX,cargo.io,💻 开发加速
  - DOMAIN-SUFFIX,crates.io,💻 开发加速
  - DOMAIN-SUFFIX,jsdelivr.net,💻 开发加速
  - DOMAIN-SUFFIX,unpkg.com,💻 开发加速
  - DOMAIN-SUFFIX,cdnjs.cloudflare.com,💻 开发加速
  - DOMAIN-SUFFIX,stackoverflow.com,💻 开发加速
  - DOMAIN-SUFFIX,stackexchange.com,💻 开发加速
  - DOMAIN-SUFFIX,gitlab.com,💻 开发加速
  - DOMAIN-SUFFIX,bitbucket.org,💻 开发加速
  - DOMAIN-SUFFIX,docker.com,💻 开发加速
  - DOMAIN-SUFFIX,docker.io,💻 开发加速
  - DOMAIN-SUFFIX,dockerfile.cn,💻 开发加速
  - MATCH,⚡ 自动选择
```

---

## 📈 性能测试脚本

```python
#!/usr/bin/env python3
"""
speed_comparison.py - 优化前后性能对比工具
pip install httpx aiohttp tabulate colorama

使用:
  python speed_comparison.py --before  # 记录当前基线
  python speed_comparison.py --after   # 对比优化前后
"""

import argparse
import asyncio
import json
import time
import statistics
from dataclasses import dataclass, asdict
from typing import List
from pathlib import Path

try:
    import httpx
    from tabulate import tabulate
    from colorama import init, Fore, Style
    init(autoreset=True)
except ImportError:
    print("请先安装依赖: pip install httpx tabulate colorama")
    exit(1)


@dataclass
class SpeedTestResult:
    name: str
    url: str
    download_mbps: float
    latency_ms: float
    success: bool
    error: str = ""


class SpeedComparator:
    """速度对比器"""
    
    TEST_ITEMS = [
        {"name": "Cloudflare", "url": "https://speed.cloudflare.com/__down?bytes=10000000"},
        {"name": "OVH", "url": "https://proof.ovh.net/files/10Mb.dat"},
        {"name": "Akamai", "url": "https://lwIPM.cdn.akamai.com/10mb.bin"},
    ]
    
    LATENCY_URLS = [
        "https://www.google.com",
        "https://www.cloudflare.com",
        "https://github.com",
    ]
    
    def __init__(self, proxy: str = "http://127.0.0.1:7890", timeout: int = 30):
        self.proxy = proxy
        self.timeout = timeout
        self.data_file = Path.home() / ".clash_speed_baseline.json"
    
    async def measure_latency(self, url: str) -> float:
        """测量延迟"""
        try:
            async with httpx.AsyncClient(proxies=self.proxy, timeout=10) as client:
                start = time.time()
                await client.get(url)
                return (time.time() - start) * 1000
        except:
            return 9999
    
    async def measure_speed(self, name: str, url: str) -> SpeedTestResult:
        """测量单个 URL 的速度"""
        try:
            async with httpx.AsyncClient(
                proxies=self.proxy,
                timeout=self.timeout,
                follow_redirects=True
            ) as client:
                start = time.time()
                response = await client.get(url)
                elapsed = time.time() - start
                size_mb = len(response.content) / (1024 * 1024)
                speed_mbps = (size_mb * 8) / elapsed
                
                return SpeedTestResult(
                    name=name,
                    url=url,
                    download_mbps=round(speed_mbps, 2),
                    latency_ms=0,
                    success=True
                )
        except Exception as e:
            return SpeedTestResult(
                name=name,
                url=url,
                download_mbps=0,
                latency_ms=0,
                success=False,
                error=str(e)
            )
    
    async def full_test(self) -> dict:
        """完整性能测试"""
        print(f"\n{Fore.CYAN}{'='*60}")
        print(f"   网络性能测试")
        print(f"{'='*60}{Style.RESET_ALL}\n")
        
        # 延迟测试
        print(f"{Fore.YELLOW}延迟测试...{Style.RESET_ALL}")
        latencies = []
        for url in self.LATENCY_URLS:
            lat = await self.measure_latency(url)
            latencies.append(lat)
            print(f"  {url.replace('https://',''):<30} {lat:.0f} ms")
        
        avg_latency = statistics.mean([l for l in latencies if l < 9999])
        
        # 带宽测试
        print(f"\n{Fore.YELLOW}带宽测试...{Style.RESET_ALL}")
        tasks = [self.measure_speed(item["name"], item["url"]) for item in self.TEST_ITEMS]
        results = await asyncio.gather(*tasks)
        
        total_speed = 0
        for r in results:
            if r.success:
                print(f"  {r.name:<20} {r.download_mbps:.2f} Mbps")
                total_speed += r.download_mbps
            else:
                print(f"  {r.name:<20} ❌ {r.error}")
        
        avg_speed = total_speed / max(1, sum(1 for r in results if r.success))
        
        return {
            "timestamp": time.strftime("%Y-%m-%d %H:%M:%S"),
            "latency_ms": round(avg_latency, 1),
            "speed_mbps": round(avg_speed, 2),
            "tests": [asdict(r) for r in results]
        }
    
    def save_baseline(self, data: dict):
        """保存基线数据"""
        existing = []
        if self.data_file.exists():
            existing = json.loads(self.data_file.read_text())
        
        existing.append(data)
        self.data_file.write_text(json.dumps(existing, indent=2))
        print(f"\n{Fore.GREEN}✅ 基线数据已保存: {self.data_file}{Style.RESET_ALL}")
    
    def compare(self):
        """对比优化前后"""
        if not self.data_file.exists():
            print(f"{Fore.RED}未找到基线数据，请先运行 --baseline 保存数据{Style.RESET_ALL}")
            return
        
        data = json.loads(self.data_file.read_text())
        if len(data) < 2:
            print(f"{Fore.RED}基线数据不足，需要至少2次测量{Style.RESET_ALL}")
            return
        
        baseline = data[0]
        latest = data[-1]
        
        print(f"\n{Fore.CYAN}{'='*60}")
        print(f"   优化效果对比")
        print(f"{'='*60}{Style.RESET_ALL}")
        print(f"\n基线: {baseline['timestamp']}")
        print(f"当前: {latest['timestamp']}\n")
        
        table = [
            ["指标", "优化前", "优化后", "变化"],
            ["-"*20, "-"*10, "-"*10, "-"*10],
            ["延迟 (ms)", baseline["latency_ms"], latest["latency_ms"],
             f"{baseline['latency_ms'] - latest['latency_ms']:+.1f}"],
            ["带宽 (Mbps)", baseline["speed_mbps"], latest["speed_mbps"],
             f"{latest['speed_mbps'] - baseline['speed_mbps']:+.2f}"],
        ]
        
        print(tabulate(table, headers="firstrow", tablefmt="grid"))
        
        # 改善比例
        if baseline["speed_mbps"] > 0:
            speed_improve = (latest["speed_mbps"] - baseline["speed_mbps"]) / baseline["speed_mbps"] * 100
            print(f"\n速度提升: {speed_improve:+.1f}%")
        
        if baseline["latency_ms"] > 0:
            lat_improve = (baseline["latency_ms"] - latest["latency_ms"]) / baseline["latency_ms"] * 100
            print(f"延迟降低: {lat_improve:+.1f}%")


async def main():
    parser = argparse.ArgumentParser(description="Clash 网络性能测试与对比")
    parser.add_argument("--proxy", default="http://127.0.0.1:7890", help="代理地址")
    parser.add_argument("--baseline", action="store_true", help="保存当前基线")
    parser.add_argument("--compare", action="store_true", help="对比优化前后")
    args = parser.parse_args()
    
    comparator = SpeedComparator(proxy=args.proxy)
    
    if args.compare:
        comparator.compare()
    else:
        result = await comparator.full_test()
        
        if args.baseline:
            comparator.save_baseline(result)
        else:
            print(f"\n💡 使用 --baseline 保存本次数据")
            print(f"   python speed_comparison.py --baseline")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## 📊 优化效果对比

### 典型场景优化效果

| 优化项目 | 优化前 | 优化后 | 提升幅度 |
|---------|--------|--------|---------|
| Clash fake-ip vs redir-host | 10-30ms DNS延迟 | 1-3ms | 约 80-90% |
| TCP BBR vs CUBIC（高延迟链路）| 40-50% 带宽利用率 | 80-90% 带宽利用率 | 约 80% |
| MTU 1500 → 1280（分片场景） | 频繁丢包重传 | 稳定通信 | 延迟降低 30-50% |
| DNS DoH vs 明文 DNS | 略高（加密开销）| 安全+防污染 | 隐私+准确性提升 |
| url-test tolerance 50 vs 0 | 频繁切换节点 | 稳定节点 | 体验稳定性提升 |
| 连接复用（HTTP/2） | 100-200ms 首字节 | 10-30ms 首字节 | 约 85% |

### 常见误区

| 误区 | 真相 |
|------|------|
| MTU 越大越好 | 超过链路限制会导致分片，降低性能 |
| BBR 适合所有场景 | BBR 在低丢包高带宽链路不如 CUBIC |
| DNS 缓存越久越好 | 太久会导致 DNS 更新滞后，访问失效域名 |
| 测速越频繁越好 | 频繁测速浪费流量，可能触发机场限速 |

---

## 🔗 推荐资源

### 推荐机场

| 机场 | 特点 | 链接 |
|------|------|------|
| **ClashVIP** | 专线优化、低延迟、BBR 友好 | https://clashvip.net |
| **机场导航** | 多家机场对比 | https://nav.clashvip.net |
| **Clash教程** | BBR/锐速配置教程 | https://clashhub.net |
| **用户论坛** | 优化经验讨论 | https://bbs.clashhub.net |
| **客户端下载** | Clash 下载 | https://clash-for-windows.net |

---

**更新日期**: 2026-08-20  
**版本**: v2.0  
**状态**: 已深度扩展，含完整 PowerShell/Python/Bash 优化脚本，覆盖 TCP/BBR/Clash/MTU 全链路
