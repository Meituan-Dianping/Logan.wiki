# 关于Logan的Demo使用

首先clone项目，Android版本Demo请在Android Studio中打开Logan-Android项目，iOS版本Demo请在Xcode中打开Logan-iOS项目。

## Android Demo

请确认NDK版本不要高于**16.1.4479499**。运行Logan-Android项目，打开后可以看到三个按钮：

- 测试LOGAN写入
- 测试LOGAN上报
- 查看所有日志文件信息

首先点击第一个按钮测试LOGAN写入，如需要测试上报，请依次执行以下三条命令：

- `cd Example/Logan-Server`
- `npm install`
- `node server.js`

确保看到`Logan demo server listening on port 3000!`字样后，将本机ip填写在测试LOGAN上报按钮右边的输入框中，然后点击按钮即可。上报内容会以txt文件的形式解析并保存在Example/Logan-Server文件夹下。