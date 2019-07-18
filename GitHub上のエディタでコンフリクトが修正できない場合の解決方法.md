# 概要
プルリクの際にコンフリクトが起きてしまい修正をしようとした場合に、
```
These conflicts are too complex to resolve in the web editor.  
（これらの競合はWebエディタで解決するには複雑すぎます）
```
というメッセージが出てしまい、コンフリクトが修正できない場合の解決方法を以下に記す。

# 今回扱うコンフリクトの例  
|![](http://drive.google.com/uc?export=view&id=1VncBHkLa9sLOWKTyGSEIZxvMlSg0pFFW)|
|:-:|
  
今回の例では`test1`というブランチでプルリクを出した際にコンフリクトが起きてしまっている。

# 解決方法
## 1. コンフリクトが起きたブランチにmasterをマージする  
|![](http://drive.google.com/uc?export=view&id=1qP6WMJNgE97IXvLb7l6gxHjQhkIOS2La)|
|:-:|  

SourceTree上のマージをクリックすると、今までのコミットの一覧が表示されるので  
**"最後にmasterにマージされたコミット"** を選択してコンフリクトを起こした`test1`にマージする。

## 2. コンフリクト（競合）を解決する
|![](http://drive.google.com/uc?export=view&id=10qtt1oXWXcwPr-z3c_xswTmpwG_5BqnX)|
|:-:|  

|![](http://drive.google.com/uc?export=view&id=1lrWzoQYPk71pbpJyuulWcnrF2TQC35RW)|
|:-:|  

masterをマージすると、コンフリクトが起きたことを表すメッセージが表示されるので、SourceTree上でコンフリクトを解決する。

## 3. 再度プルリクエストを出す
|![](http://drive.google.com/uc?export=view&id=1Bv1p-uo8AQO2qukJChcn-LDLeZt5sFC2)|
|:-:|  

コンフリクトが解決したら、その旨を書いて再度プルリクエストを出せばOK！

# 参考
[GitHub – プルリク出してコンフリクトが Too complex な時](https://kei178.me/programming/235/)