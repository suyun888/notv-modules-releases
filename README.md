# Notv Modules Releases

> 发布规则：模块源码只保存在私密仓库 suyun888/notv-modules；本公开仓库只发布打包后的 .notvmodule 文件、索引和校验值，不存放源码目录。


Notv tvOS 模块的公开更新包仓库。模块源码仍在私有仓库维护，这里只发布已打包的模块文件，供 Notv 自动更新使用。

## 更新方式

模块清单里的 update.url 指向对应文件：

- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/bilibili.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/hongguo.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/huangguo.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/hentaimama.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/huya.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/madou.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/mytv.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/tencent.notvmodule
- https://raw.githubusercontent.com/suyun888/notv-modules-releases/main/packages/ai-pet.notvmodule

index.json 包含每个模块的 id、版本、文件路径、大小和 SHA-256。

哔哩哔哩 1.0.7 与腾讯视频 1.0.9 随包携带 CA 根证书，修复 tvOS 上嵌入 Python 校验证书失败导致的「无法连接网络」。哔哩哔哩会员最高清晰度（1080P+/4K）通过模块本机 HLS 代理输出，播放拉取并发调整为 4 路；腾讯视频自动选择片源最高可用清晰度，并在模块内通过本机 MP4 中转按 4 路并发拉取，同一秒的弹幕按亚秒级依次滑入。两个模块的账号检测遇到短暂网络故障时自动重试，并回退到 24 小时内最近一次成功状态。腾讯视频 QQ 与微信登录二维码遇到短暂网络故障或服务端异常时自动重试；哔哩哔哩登录二维码放宽单次等待，沿用已缓存的访客 Cookie，遇到风控拒绝时补取访客 Cookie 重试，并把连接中断类协议错误纳入重试。更新后请重新进入模块或重新导入。

## 当前版本

| 模块 | 文件 | 版本 |
| --- | --- | --- |
| 哔哩哔哩 | packages/bilibili.notvmodule | 1.0.7 |
| 红果短剧 | packages/hongguo.notvmodule | 1.0.2 |
| 黄果短剧 | packages/huangguo.notvmodule | 1.1.0 |
| Hentaimama | packages/hentaimama.notvmodule | 1.0.1 |
| 虎牙直播 | packages/huya.notvmodule | 1.3.0 |
| 麻豆社 | packages/madou.notvmodule | 1.0.3 |
| myTV SUPER | packages/mytv.notvmodule | 1.0.1 |
| 腾讯视频 | packages/tencent.notvmodule | 1.0.9 |
| 口水包（豆包） | packages/ai-pet.notvmodule | 0.2.7 |
| XPTV 点播 | packages/xptv.notvmodule | 1.1.0 |

.notvmodule 为 UTF-8 JSON 包，内含模块清单与可读的模块源码文本；请勿把 Cookie、令牌或个人订阅地址放进模块包。
