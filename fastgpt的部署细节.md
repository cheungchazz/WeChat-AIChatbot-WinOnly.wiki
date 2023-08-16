![image](https://github.com/chazzjimel/WeChat-AIChatbot-WinOnly/assets/126439838/9eaa3722-5c96-4861-9d5c-a2fce77ae699)\n

**# 项目主目录下的参数说明：**\n
open_ai_api_key：使用fastgpt的key，格式是：fastgpt-key-appid\n
model：使用fastgpt的时候，这个模型无用处，随便填即可\n
open_ai_api_base：填写fastgpt的接口地址，尾部记得加上/v1\n
voice_openai_api_key：使用openai语音识别功能需要单独配置，不然会报错，因为fastgpt不支持语音识别接口\n
voice_openai_api_base：同上\n
\n
![image](https://github.com/chazzjimel/WeChat-AIChatbot-WinOnly/assets/126439838/c458c2f7-f0ce-4bfe-9afb-5b4221e8f86d)\n
fast_gpt：使用真假值，以让项目使用合适的请求方式\n
fastgpt_list：键值对，可以配置每个群id对应一个appid，实现每个群都不同的知识库，wework的群ID格式是R:*******，wechat的群ID格式是：478******@chatroom\n

![image](https://github.com/chazzjimel/WeChat-AIChatbot-WinOnly/assets/126439838/1a32ade9-1398-4627-9276-9f9ddd286020)\n
fastgpt后台要记得配置好知识库，fastgpt具体使用技巧和教程自行谷歌\n


