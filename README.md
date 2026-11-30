<div align="center">
  <img src="https://cdn.jsdelivr.net/gh/borechr-star/borechr-star@main/assets/banner.png" alt="不解风吹 / borechr-star" width="100%" />
</div>

<div align="center">
  <img src="https://img.shields.io/badge/FOCUS-WINDOWS%20DESKTOP%20%C2%B7%20AUDIO%20DSP-6d5efc?style=flat-square&labelColor=0b1020" alt="focus" />
  <img src="https://img.shields.io/badge/STACK-PYTHON%20%C2%B7%20C%20%C2%B7%20WIN32-a48cff?style=flat-square&labelColor=0b1020" alt="stack" />
  <img src="https://komarev.com/ghpvc/?username=borechr-star&color=6d5efc&style=flat-square&label=PROFILE%20VIEWS" alt="views" />
</div>

<br />

## 关于我

Windows 桌面工具开发者。习惯从系统底层一路写到界面：用 Win32 / WASAPI 处理设备与音频流，用 Python 负责逻辑和交互，需要贴近硬件的地方交给 C。

做东西的三条习惯：

- **先跑通真实链路再谈体验** —— 在真机上验证信号与流程，之后才打磨界面
- **能本地闭环就不联网** —— 工具优先做成离线可用、行为可解释
- **不读内存、不注入** —— 需要拿数据时优先走公开的系统接口

<br />

## 技术栈

<div align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="python" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="c" />
  <img src="https://img.shields.io/badge/Windows%20API-0078D6?style=flat-square&logo=windows&logoColor=white" alt="win32" />
  <img src="https://img.shields.io/badge/WASAPI-6d5efc?style=flat-square&logo=windows&logoColor=white" alt="wasapi" />
  <img src="https://img.shields.io/badge/Tkinter-FFD43B?style=flat-square&logo=python&logoColor=black" alt="tkinter" />
  <img src="https://img.shields.io/badge/PyInstaller-2B2B2B?style=flat-square&logo=python&logoColor=white" alt="pyinstaller" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="powershell" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="git" />
</div>

<br />

## 精选项目

### FootstepBoost · PUBG 脚步声增强

> 车声压下去，脚步浮上来。

抓取游戏进程的音频流，把脚步放大、枪声与载具压低，处理完再送回耳机。全程只经过系统音频接口 —— **不读游戏内存 · 不注入进程 · 不修改游戏文件**。

<div align="center">
  <a href="https://github.com/borechr-star/footstepboost">
    <img src="https://cdn.jsdelivr.net/gh/borechr-star/FootstepBoost@main/docs/preview.png" alt="FootstepBoost 界面" width="64%" />
  </a>
</div>

<div align="center">
  <a href="https://github.com/borechr-star/footstepboost/releases/latest"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%9C%80%E6%96%B0%E7%89%88%20%C2%B7%20WINDOWS%20X64-6d5efc?style=for-the-badge&logo=windows&logoColor=white&labelColor=0b1020" alt="download" /></a>
</div>

<div align="center">
  <img src="https://img.shields.io/github/v/release/borechr-star/footstepboost?color=6d5efc&label=release&style=flat-square&labelColor=0b1020" alt="release" />
  <img src="https://img.shields.io/github/downloads/borechr-star/footstepboost/total?color=a48cff&label=downloads&style=flat-square&labelColor=0b1020" alt="downloads" />
  <img src="https://img.shields.io/badge/license-MIT-4c9e6a?style=flat-square&labelColor=0b1020" alt="license" />
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-0078D6?style=flat-square&labelColor=0b1020" alt="platform" />
</div>

<details>
<summary><b>它是怎么工作的</b></summary>

<br />

```
游戏进程音频  →  WASAPI 进程回环（只抓目标进程）
              →  分频：低 / 中 / 高
              →  检测：脚步瞬态 · 枪声爆发 · 载具持续低频
              →  增益：脚步抬升 · 枪声与载具压制
              →  限幅  →  输出设备
```

检测路径比播放路径提前 21.3 ms，枪声在被播放出去之前就已压掉，不会爆音也不会削顶。

</details>

<br />

## GitHub 数据

<div align="center">
  <img height="168" src="https://github-readme-stats.vercel.app/api?username=borechr-star&show_icons=true&hide_border=true&bg_color=0B1020&title_color=A48CFF&text_color=C8D3E8&icon_color=6D5EFC&include_all_commits=true&count_private=false" alt="stats" />
  <img height="168" src="https://github-readme-stats.vercel.app/api/top-langs/?username=borechr-star&layout=compact&hide_border=true&bg_color=0B1020&title_color=A48CFF&text_color=C8D3E8&langs_count=6" alt="langs" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com?user=borechr-star&hide_border=true&background=0B1020&stroke=232A45&ring=6D5EFC&fire=A48CFF&currStreakNum=C8D3E8&sideNums=C8D3E8&currStreakLabel=A48CFF&sideLabels=8E9AB8&dates=6B7590" alt="streak" />
</div>

<br />

## 正在做

- **FootstepBoost** —— 持续迭代，补齐代码签名与分发链路
- **桌面端音频 / 设备类小工具** —— 凡是手动操作重复三次以上的，就写成工具
- **逆向与安全研究** —— 读二进制、拆协议，顺手攒自己的工具链

<br />

<div align="center">
  <sub>把复杂的东西留给自己，把能用的东西交出去。</sub>
  <br />
  <sub><i>Keep the complexity in, ship the usability out.</i></sub>
</div>
