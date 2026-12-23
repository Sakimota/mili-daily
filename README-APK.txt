米粒的日常 Android 项目

已加入：月历查看每日记录、完成任务动画、合成汤圆动画；每日三项任务各奖励一颗米粒；舞蹈每周目标2次；每10颗米粒合成一碗汤圆。数据保存在手机本地。

云端构建 APK：
1. 将本文件夹内的全部内容上传到新建 GitHub 仓库的根目录。
2. 在 GitHub 仓库 Actions 中启用工作流。
3. 运行 “Build Android APK”。
4. 完成后在该次运行页面的 Artifacts 下载 mili-daily-apk，解压得到 app-debug.apk。
5. 将 APK 传到 Android 手机安装；首次安装可能需允许“安装未知应用”。

也可用 Android Studio 打开本项目，执行 Build > Build APK(s)。
说明：当前运行环境没有 Android SDK/Gradle，不能直接编译出 APK。提供的是可构建的 Android Studio 项目与 GitHub Actions 自动构建配置。生成的是个人测试用 debug APK；正式上架需另行配置签名。
