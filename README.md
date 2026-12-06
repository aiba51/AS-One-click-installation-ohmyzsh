# AS-One-click-installation-ohmyzsh
Altare Sandbox · Ubuntu一键安装ohmyzsh
#### 使用说明
```
git clone git@github.com:aiba51/AS-One-click-installation-ohmyzsh.git
cd AS-One-click-installation-ohmyzsh
chmod +x AS一键安装ohmyzsh.sh
./AS一键安装ohmyzsh.sh
```

#### 特别注意
需要在~/.bashrc或~/.bash_profile末尾加一句：
```
# 如果不在 zsh 里，就启动 zsh
if [ -z "$ZSH_VERSION" ] && [ -t 1 ]; then
  exec zsh
fi
```

不添加会安装失败！

可以修改短主机名，但是只能使用默认主题，修改成其他主题会无法使用，原因未知！修改起来麻烦，未作测试。
如需修改以下作为代替，请在`~/.zshrc`末尾添加以下:
```
# 简单好看的提示符，带颜色, "sbx" 为要显示的主机名
PROMPT='%F{green}%n@sbx%f:%F{blue}%~%f%# '
```
