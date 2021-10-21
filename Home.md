### explorer-device-rtc SDK 自定义音频数据
#### 1. 启用音频自定义采集模式
> 调用TRTCCloud的`enableCustomAudioCapture(boolean enable)`方法即可开启音频自定义采集模式

> 开启该模式后，SDK不再运行原有的音频采集流程，即不再继续从麦克风采集音频数据，而是只保留音频编码和发送能力。您需要通过`sendCustomAudioData`不断地向 SDK 发送自己采集的音频数据。

#### 2. 发送自定义音频数据
调用TRTCCloud的`sendCustomAudioData(TRTCCloudDef.TRTCAudioFrame frame)`

参数`TRTCAudioFrame`推荐下列填写方式（其他字段不需要填写）：
* audioFormat：音频数据格式，仅支持 TRTCAudioFrameFormatPCM。
* data：音频帧 buffer。音频帧数据只支持 PCM 格式，支持[5ms ~ 100ms]帧长，推荐使用 20ms 帧长，长度计算方法：【48000采样率、单声道的帧长度：48000 × 0.02s × 1 × 16bit = 15360bit = 1920字节】。
* sampleRate：采样率，支持：16000、24000、32000、44100、48000。
* channel：声道数（如果是立体声，数据是交叉的），单声道：1； 双声道：2。
* timestamp：时间戳，单位为毫秒（ms），请使用音频帧在采集时被记录下来的时间戳（可以在采集到一帧音频帧之后，通过调用TRTCCloud的`generateCustomPTS`方法获取时间戳）。

***

其中`generateCustomPTS()`生成自定义采集时的时间戳，该方法返回 时间戳（单位：ms）
> 本接口仅适用于自定义采集模式，用于解决音视频帧的采集时间（capture time）和投送时间（send time）不一致所导致的音画不同步问题。 当您通过`sendCustomAudioData`接口进行自定义视频或音频采集时，请按照如下操作使用该接口：

> 首先，在采集到一帧视频或音频帧时，通过调用本接口获得当时的 PTS 时间戳。之后可以将该视频或音频帧送入您使用的前处理模块（如第三方美颜组件，或第三方音效组件）。在真正调用sendCustomAudioData进行投送时，请将该帧在采集时记录的`PTS`时间戳赋值给 TRTCAudioFrame 中的 timestamp 字段。

#### 3. 代码示例
```
TRTCCloudDef.TRTCAudioFrame trtcAudioFrame = new TRTCCloudDef.TRTCAudioFrame();
trtcAudioFrame.data = data;
trtcAudioFrame.sampleRate = sampleRate;
trtcAudioFrame.channel = channel;
trtcAudioFrame.timestamp = timestamp;
mTRTCCloud.sendCustomAudioData(trtcAudioFrame);
```

参考文档：[自定义采集](https://cloud.tencent.com/document/product/647/34066) [接口API](https://cloud.tencent.com/document/product/647/32267#.E8.87.AA.E5.AE.9A.E4.B9.89.E9.87.87.E9.9B.86.E5.92.8C.E8.87.AA.E5.AE.9A.E4.B9.89.E6.B8.B2.E6.9F.93)