# 直播问答错误码
## 端上通用错误码
![错误码](https://raw.githubusercontent.com/wiki/ksvc/LQA_iOS/images/error_answer.jpg)
## Android端可能会出现的错误
* LQAError.IM_TOKEN_ERROR -100000  IMToken无效，需要您在LQAConfig.setIMInfo中设置正确的IM参数
* LQAError.IM_CONNECT_ERROR -100001 IM连接建立失败，请检查setIMInfo中的参数后再试
* LQAError.NETWORK_ERROR -100002 客户端网络有问题
* LQAError.OTHER_ERROR -100003 未知问题
* LQAError.NOT_ALLOW -100004 端上状态不对，不允许答题