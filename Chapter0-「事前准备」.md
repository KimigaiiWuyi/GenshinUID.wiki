## Python环境的安装

### 确认Pyhon

1. 打开CMD（Windows）或者终端（Linux）
2. 键入`python -V`（根据安装的区别也有可能是`python3.10 -V`）
3. 如果输出形如`Python 3.10.x`的反馈即为成功。

### Windows

1. 确保你的网络正常
2. 进入Python的[官网](https://www.python.org/downloads/)
3. 下载并安装Python，别忘了最后勾选`Add To Path`
4. 重启

### Linux

#### 使用`dnf`安装（CentOS/RHEL 8 & Fedora）

```shell
sudo dnf install python3.10
```

#### 编译（CentOS）

```shell
sudo yum update -y
wget https://www.python.org/ftp/python/3.10.0/Python-3.10.0.tgz
tar -xvf Python-3.10.0.tgz

sudo yum -y install bzip2-devel libffi-devel openssl-devel sqlite-devel

cd Python-3.10.0
sudo ./configure --enable-optimizations

#nproc
sudo make -j 2

sudo make altinstall
python3.10 --version

success!!

wget https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py
pip3 -V
```
