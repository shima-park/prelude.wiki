Welcome to the prelude wiki!

## 1. 新增个人配置
vim .emacs.d/personal/preload/golang.el
```
; go跳回定义快捷键
(global-set-key (kbd "C-c C-b") #'pop-tag-mark)

(setq gofmt-command "goimports")
(add-hook 'before-save-hook 'gofmt-before-save)
(add-hook 'go-mode-hook (lambda ()
                          (local-set-key (kbd "C-c C-r") 'go-remove-unused-imports)))

; emacs主题设置，刚安装好的emacs没有atom-one-dark，会引起出错 需要去package-list-packages中寻找主题安装
(setq prelude-theme 'atom-one-dark)

; emacs字体设置，需要系统中安装对应字体
(set-frame-font "-*-Source Code Variable-light-normal-normal-*-13-*-*-*-m-0-iso10646-1")

; emacs滚动速度调节
(setq mouse-wheel-scroll-amount '(1 ((shift) . 1))) ;; one line at a time

(setq mouse-wheel-progressive-speed nil) ;; don't accelerate scrolling

(setq mouse-wheel-follow-mouse 't) ;; scroll window under mouse

(setq scroll-step 1) ;; keyboard scroll one line at a time

(provide 'mygolang)
```

## 2. 编辑init.el 
init.el中加入golang工具链的执行目录，防止在emacs中出现godef could not found这些错误
```
(setq exec-path (append exec-path '("/Users/liuxingwang/go/bin")))
```

## 3. 配置module
从sample/prelude-modules.el copy一份到.emacs.d下，并去除prelude-go前的注释, 按需配置
```
-;; (require 'prelude-go)
+(require 'prelude-go)
```

## 4. 配置主题和字体
### 主题： 
M-x package-list-packages RET atom-one-dark-theme RET

### 字体：
去https://github.com/adobe-fonts/source-code-pro/releases下载，mac下安装ttf字体集
配置中(set-frame-font "-*-Source Code Variable-light-normal-normal-*-13-*-*-*-m-0-iso10646-1")

## 5. 代码补全
目前在go module下可用的gocode，推荐是用gopls
go get -u -v github.com/stamblerre/gocode

emacs中安装auto-complete
M-x package-install RET auto-complete RET
