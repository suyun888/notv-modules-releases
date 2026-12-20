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

## 当前版本

| 模块 | 文件 | 版本 |
| --- | --- | --- |
| 哔哩哔哩 | packages/bilibili.notvmodule | 1.0.0 |
| 红果短剧 | packages/hongguo.notvmodule | 1.0.1 |
| 黄果短剧 | packages/huangguo.notvmodule | 1.1.0 |
| Hentaimama | packages/hentaimama.notvmodule | 1.0.0 |
| 虎牙直播 | packages/huya.notvmodule | 1.2.2 |
| 麻豆社 | packages/madou.notvmodule | 1.0.2 |
| myTV SUPER | packages/mytv.notvmodule | 1.0.0 |
| 腾讯视频 | packages/tencent.notvmodule | 1.0.0 |
| AI宠物（豆包） | packages/ai-pet.notvmodule | 0.2.4 |

.notvmodule 为 UTF-8 JSON 包，内含模块清单与可读的模块源码文本；请勿把 Cookie、令牌或个人订阅地址放进模块包。
