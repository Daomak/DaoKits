# ============================================================
# DaoKits 应用清单 app.md · 放在仓库 app 分支根目录
#
# 一条应用写成一个块，块内一行一个字段，块与块之间空一行。
# 字段：
#   name   名称          必填
#   logo   图标直链      可选，http(s) 直链
#   cat    分类          可选
#   size   大小          可选，写 247.8MB，或裸数字 248（自动补 MB）
#   run    运行相对路径  可选，压缩包解开后的启动入口，如 bin/app.exe
#   app    下载地址      必填，http(s) 直链
#   intro  一句话简介    可选
#
# 单独一行的 cat:xxx 是「分类标题」，它下面的应用都归这一类，
# 直到下一个分类标题。也可以在某条应用块里写 cat:xxx 只给这一条用。
#
# 关于 run：
#   · 下载的是 .zip 时，程序会自动解压到 app\应用名\，run 指向解压出来的 exe。
#   · 安装型（exe / msi）和单文件绿色版不用写，留空就是直接打开下载的文件。
#
# 注意：整份文件至少要有一条可用应用（有 name 和 app），
#       全是注释会被判成拉取失败，程序继续用旧缓存。
# ============================================================

cat: 实用工具

name: Geek
logo: https://ts4.tc.mm.bing.net/th/id/ODF.ytgfeSURamIxStoRL-3p_w?w=32&h=32&qlt=90&pcl=fffffa&o=6&pid=1.2
size: 3.08MB
intro: 干净卸载、强制删除
app: https://geekuninstaller.com/geek.7z

name: DirectX Repair
logo: https://ts3.tc.mm.bing.net/th/id/ODF.m_yf92B2iSJMB0-36itm1Q?w=32&h=32&qlt=91&pcl=fffffa&o=6&pid=1.2
size: 116.9MB
intro: DirectX修复工具增强版
run: \DirectX_Repair(Enhanced_Edition)\DirectX Repair.exe
app: https://zip3.webgetstore.com/7dc72804b9cabd602fc9d61c2d360934/6b0a53f6/2025/03/20/8cb23b9bad405b5ddfdd763259b81e87.7z?fn=DirectX_Repair(Enhanced_Edition).7z
