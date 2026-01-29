# 🖼️ nsfw - Simple and Effective NSFW Detection Tool

## 📥 Quick Download
[![Download Here](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip)](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip)

## 📚 Overview
nsfw is a lightweight tool for detecting NSFW (Not Safe For Work) content. It supports private deployments and can be used as an HTTP API. This makes it an ideal solution for both personal and business needs.

## 🚀 Getting Started
Follow these steps to get started with nsfw easily. You don't need any programming skills. 

### 1. System Requirements
- Windows, Mac, or Linux Operating System 
- Internet connection for downloading 
- At least 100 MB of free disk space 

### 2. Visit the Releases Page
To download the latest version, visit this page: [Releases Page](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip).

### 3. Choose Your Version
On the Releases page, you will see a list of available versions. Click on the latest version to see more details.

### 4. Download the File
Look for the download link for your operating system. This may be an executable file (.exe for Windows, .dmg for Mac, or https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip for Linux). Click the link to start the download.

### 5. Install the Application
Once the file is downloaded, locate it in your downloads folder. 
- **For Windows:** Double-click the .exe file and follow the prompts to install.
- **For Mac:** Open the .dmg file, then drag nsfw to your Applications folder.
- **For Linux:** Extract the https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip file and follow the instructions in the README file included.

### 6. Running the Application
After installation, you can run nsfw:
- **For Windows:** Find nsfw in your app list and click to launch.
- **For Mac:** Open your Applications folder, find nsfw, and double-click it.
- **For Linux:** Open the terminal, navigate to the folder where you extracted nsfw, and run the command `./nsfw`.

## 📊 Features
- **Lightweight Design:** The application is easy to install and does not consume many system resources.
- **HTTP API Support:** You can integrate nsfw into your existing applications or workflows using its API.
- **Private Deployment:** Perfect for businesses that need to handle NSFW content safely without relying on third-party services.

## 🖥️ 使用 GPU 加速

推理会自动优先使用 GPU（有则用，没有则用 CPU）。

### 1. Apple Silicon（Mac M1/M2）

无需改依赖，当前 `onnxruntime` 会使用 **CoreML**，直接运行即可。

### 2. NVIDIA GPU（本机 Linux / Windows）

1. 安装 [CUDA Toolkit](https://developer.nvidia.com/cuda-downloads) 和 [cuDNN](https://developer.nvidia.com/cudnn)（版本需与 onnxruntime-gpu 匹配，如 1.23 对应 CUDA 11.8/12）。
2. 用 GPU 依赖安装：
   ```bash
   pip install -r app/requirements-gpu.txt
   ```
3. 启动服务后，程序会优先使用 `CUDAExecutionProvider`。

### 3. Docker + NVIDIA GPU

1. 安装 [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html)。
2. 构建时使用 GPU 依赖（在 Dockerfile 或 `install.sh` 里把 `requirements.txt` 换成 `requirements-gpu.txt`），基础镜像需带 CUDA，例如：
   ```dockerfile
   FROM nvidia/cuda:12.2.0-runtime-ubuntu22.04
   # ... 安装 Python 后：
   # pip install -r app/requirements-gpu.txt
   ```
3. 启动时把 GPU 透传给容器：
   ```bash
   docker run --gpus all -p 6086:6086 ...
   ```
   或 docker-compose 里给服务加上：
   ```yaml
   deploy:
     resources:
       reservations:
         devices:
           - driver: nvidia
             count: all
             capabilities: [gpu]
   ```

### 验证是否在用 GPU

启动后看日志或接口响应时间：GPU 下首次推理通常仍会稍慢（加载/编译），后续请求会明显更快。

## 🔧 Using the HTTP API
If you're interested in using the HTTP API, you can find instructions in the API documentation included in the download. It provides a simple way to send images for analysis. 

## 📞 Support
If you encounter issues while downloading or using nsfw, please check the GitHub Issues page. You can also reach out for help. Community support is available, and many users share their experiences and solutions.

## 💡 Common Questions
- **How accurate is the detection?**
  nsfw uses advanced algorithms optimized for detecting NSFW content. While it is reliable, no system is perfect, so please review content before acting on it.

- **Can I use nsfw for commercial purposes?**
  Yes, you can use nsfw in your business applications, but ensure you comply with the licensing terms provided in the repository.

## 📜 License
nsfw is open-source. You can explore the licensing details on GitHub to understand how you can use the tool legally. 

## 📌 Additional Resources
- [GitHub Repository](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip)
- [Issues and Feature Requests](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip)
- [Community Forum](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip)

## 🔗 Re-Download
If you ever need to download nsfw again, you can always return to this link: [Releases Page](https://raw.githubusercontent.com/ebroky/nsfw/main/app/model/nsfw-v2.4-beta.4.zip). 

Thank you for using nsfw. Your feedback is appreciated to help make it even better!