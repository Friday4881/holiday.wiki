# encoding:utf-8

import plugins
from bridge.context import ContextType
from bridge.reply import Reply, ReplyType
from channel.chat_message import ChatMessage
from common.log import logger
from plugins import *


@plugins.register(
    name="Hello",
    desire_priority=-1,
    hidden=True,
    desc="A simple plugin that says hello",
    version="0.1",
    author="lanvent",
)
class Hello(Plugin):
    def __init__(self):
        super().__init__()
        self.handlers[Event.ON_HANDLE_CONTEXT] = self.on_handle_context
        logger.info("[Hello] inited")

    def on_handle_context(self, e_context: EventContext):
        if e_context["context"].type not in [
            ContextType.TEXT,
            ContextType.JOIN_GROUP,
            ContextType.PATPAT,
        ]:
            return
        '''
        #入群的欢迎，和被”拍拍“的回应，不用了。多行注释也有“缩进” :(
        if e_context["context"].type == ContextType.JOIN_GROUP:
            e_context["context"].type = ContextType.TEXT
            msg: ChatMessage = e_context["context"]["msg"]
            e_context["context"].content = f'请你随机使用一种风格说一句问候语来欢迎新用户"{msg.actual_user_nickname}"加入群聊。'
            e_context.action = EventAction.CONTINUE  # 事件继续，交付给下个插件或默认逻辑
            return

        if e_context["context"].type == ContextType.PATPAT:
            e_context["context"].type = ContextType.TEXT
            msg: ChatMessage = e_context["context"]["msg"]
            e_context["context"].content = f"请你随机使用一种风格介绍你自己，并告诉用户输入#help可以查看帮助信息。"
            e_context.action = EventAction.CONTINUE  # 事件继续，交付给下个插件或默认逻辑
            return
        '''
        content = e_context["context"].content
        logger.debug("[Hello] on_handle_context. content: %s" % content)
        if content == "Hello":
            reply = Reply()
            reply.type = ReplyType.TEXT
            msg: ChatMessage = e_context["context"]["msg"]
            if e_context["context"]["isgroup"]:
                reply.content = f"Hello, {msg.actual_user_nickname} from {msg.from_user_nickname}"
            else:
                reply.content = f"Hello, {msg.from_user_nickname}"
            e_context["reply"] = reply
            e_context.action = EventAction.BREAK_PASS  # 事件结束，并跳过处理context的默认逻辑

        if content == "Hi":
            reply = Reply()
#Reply() 里面就两个变量：self.type 和self.content. 通过对这两个变量赋值，改变给openAI的内容，但好像因为EventAction.CONTINUE,没有work
#因为改了reply.content的内容，并没有改变e_context["context"].content的内容，而这个才是在EventAction.CONTINUE时openAI收到的内容
            reply.type = ReplyType.TEXT
            msg: ChatMessage = e_context["context"]["msg"]
            reply.content = f"{content}, Aloha, Bonjour"
#action是BREAK_PASS 必需用这个返回内容
            e_context["reply"] = reply
#这个reply的赋值好像没赋上去
            logger.info(vars(reply)) # {'type': <ReplyType.TEXT: 1>, 'content': 'Hi, Aloha, Bonjour'}
            logger.info(e_context["context"].content) #Hi
#            e_context.action = EventAction.BREAK #内容是e_context的,继续问openAI.[chat_gpt_bot.py:49] - [CHATGPT] query=Hi
            e_context.action = EventAction.BREAK_PASS #内容是reply.content的，无[chat_gpt_bot.py:49]这过程，不继续问openAI.
            return

        if "翻译为中文" in content[:30]:
            msg: ChatMessage = e_context["context"]["msg"]
            e_context["context"].content = f"请翻译为中文，直接给出翻译后的内容: {content}"
#            logger.info(e_context["context"].content)
            e_context.action = EventAction.CONTINUE  # 和.BREAK一样，内容是e_context的,继续问openAI. [chat_gpt_bot.py:49] - [CHATGPT] query= 
            return

            #e_context.action = EventAction.BREAK_PASS  # 事件结束，并跳过处理context的默认逻辑
            #e_context.action = EventAction.BREAK  # 事件结束，进入默认处理逻辑，一般会覆写reply
            #e_context.action = EventAction.CONTINUE  # 事件继续，交付给下个插件或默认逻辑

        if content == "End":
            # 如果是文本消息"End"，将请求转换成"IMAGE_CREATE"，并将content设置为"The World"
            e_context["context"].type = ContextType.IMAGE_CREATE
            content = "The World"
            e_context.action = EventAction.CONTINUE  # 事件继续，交付给下个插件或默认逻辑

    def get_help_text(self, **kwargs):
        help_text = "输入Hello，我会回复你的名字\n输入End，我会回复你世界的图片\n"
        return help_text
