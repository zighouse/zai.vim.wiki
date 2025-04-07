# 在 Windows 上使用 zai.vim 插件

## 依赖项

### Vim/GVim 8+

Zai.Vim 在 Windows 上依赖于 Vim 8+ 或者 GVim 8+，可以从 [gvim-download](https://www.vim.org/download.php) 下载。当前的版本是 gvim_9.1.0，安装好之后可以在 vim\vim91 目录中找到 gvim.exe 应用程序。

### python 3+

Zai.Vim 依赖于 [python3](https://www.python.org/downloads/)，以及如下一组 python 模块：

- appdirs
- chardet
- openai

可以使用 pip install 来安装它们。

```
pip3 install openai chardet appdirs
```

### 安装 git

Zai.Vim 并不需要 git 来完成功能，但是安装 Zai.Vim 需要用到 git，下载[Git for Win](https://git-scm.com/downloads/win)并安装。如果没有安装 git 并且不想或者不能安装，也可以通过[下载 zip 包](https://github.com/zighouse/zai.vim/archive/refs/heads/main.zip) 来安装。

## 安装 zai.vim

### 从 vim-plug 等安装

如果已经为你的 gvim 安装过 vim-plug 或者类似的 vim 插件管理工具的话，可以用来安装 zai.vim。（如果还没有的话，也不必安装特意去安装这些工具了。）

使用 vim-plug 安装 zai.vim 的方法是配置 \_vimrc 使之包含如下内容：

```
call plug#begin('~/.vim/plugged')
Plug 'zighouse/zai.vim'
call plug#end()
```

然后退出 gvim 之后再次打开，并执行 `:PlugInstall zai.vim` 操作。


### 手动安装

在 Vim 8+ 之后就原生带有插件管理功能，所以即使没有 vim-plug 等也没关系，在 %VIMRUNTIME%\pack\plugins\start 目录下使用 git clone [zai.vim](https://github.com/zighouse/zai.vim) 就好了。

打开 GVim 窗口后可以使用 `:ter` 命令打开一个内嵌在 GVim 中的 dos 终端命令窗口。在 GVim 的内嵌 dos 终端命令窗口内执行如下命令：

```dos
cd /d %VIMRUNTIME%
md pack\plugins\start
cd pack\plugins\start
git clone -n --depth=1 https://github.com/zighouse/zai.vim.git
```

上面当 git clone 成功之后，就把 Zai.Vim 插件的最新版本下载并安装到了 Vim。可以使用 `exit` 命令结束内嵌的 Dos 终端命令窗口了。

验证方法：在 Gvim 窗口中使用 Vim 的命令：

```
:help zai
```

如果在 \_vimrc 中设置了 helplang=cn（手动设置也一样），上述命令即可打开中文帮助手册。

* 如果没有写 %VIMRUNTIME%\pack\plugins\start 目录的权限，也可以放到 C:\Users\YourProfile\vimfiles\pack\plugins\start 下。
* 如果没有安装 git，也可以通过下载 zip 包解开放到这个目录下就行了。

## 配置 Zai.Vim

### 默认日志路径

建议通过 \_vimrc 配置修改默认的日志路径。Zai.Vim 的默认日志路径放到了 AppData\Local 下，是 Windows 系统隐藏的路径，并不方便应用程序的外部访问。修改默认日志路径的方法是在 \_vimrc 中设置 `g:zai_log_dir` 变量，例如我下面把 Zai.Vim 的日志路径设置成了 `D:\zighouse\zai-vim\logs`。

```
let g:zai_log_dir="D:\zighouse\zai-vim\logs"
```

### 默认的 DeepSeek / OpenAI 服务配置

可以使用 Zai.Vim 访问 DeepSeek / OpenAI 的 API 服务，需要在 \_vimrc 中配置如下参数：
- `g:zai_base_url` 待访问的大模型 API 服务入口地址 (base-url)
- `g:zai_api_key_name` 访问 base-url 所需的访问令牌的环境变量名称
- `g:zai_default_model` 默认使用的大模型

通过使用上面的三个参数可以配置可以使用各种文本生成型的 AI 服务，并不限于 DeepSeek 的开源模型，只要是 OpenAI 接口可以访问的 API 服务都可以通过 Zai.Vim 来访问。比如，可以访问火山引擎的豆包模型等。