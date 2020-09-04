## 准备  
ubuntu系统  

Qt-4.7.3

v3d_external压缩文件 

vaa3d_tools压缩文件

## 一 安装Qt-4.7.3  

#### 1.将qt-4.7.3.linux64.tar.gz文件解压到本地  

#### 2.执行以下命令将解压的文件复制到/usr/local,复制完成后目录为/usr/local/Trolltech//Qt-4.7.3/bin/qmake  

    sudo cp -r  /home/bingoo/Downloads/Vaa3D/qt-4.7.3.linux64/Trolltech   /usr/local  

#### 3.回到主目录，设置启动项  

    cd  

    sudo gedit .bashrc 
  
在.bashrc文件中添加如下文字  

    export PATH="/usr/local/Trolltech/Qt-4.7.3/bin:$PATH"  

使更改的内容立即生效

    source ~/.bashrc 

#### 4.查看是否安装好  

    qmake --version
如果安装好了，会显示下图内容  
![qmake version](https://github.com/BingooYang/Build-Vaa3d-on-Ubuntu/blob/master/Picture/p2.png)

## 二  安装相关软件  


#### 1.安装指令  

    sudo apt-get install gcc-4.8  

    sudo apt-get install g++-4.8  

    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 40 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8  

#### 2.确认是否安装好  

    sudo apt-get install mesa-common-dev  

    sudo apt-get install libglu1-mesa-dev 
![确认是否安装好](https://github.com/BingooYang/Build-Vaa3d-on-Ubuntu/blob/master/Picture/p3.png) 

#### 3.安装 libhdf5-dev  

    sudo apt-get install libhdf5-dev  

## 三 安装Vaa3D  

#### 1.解压  

将v3d_external.rar和vaa3d_tools.rar解压到本地  

如果出现parsing filters is unsupported错误  

则sudo apt-get install unrar  

    sudo apt-get install unar  

#### 2.移动到home文件夹路径下
  
#### 3.修改build.linux文件

打开v3d_external中的build.lunux文件，在文件中添加(如果已经添加则忽略不计)
    QT4=/usr/local/Trolltech/Qt-4.7.3
    PATH=$QT4/bin:$PATH
    QMAKESPEC=$QT4/mkspecs/linux-g++

#### 3.建立链接  

    cd vaa3d_tools  

    ln -s ../v3d_external/v3d_main v3d_main  

    ln -s ../v3d_external/bin bin  

    cd ../v3d_external  

    ln -s ../vaa3d_tools/released_plugins released_plugins_more  

#### 4.编译  

#### 1.先给/v3d_external目录下的build.linux授权(也可以忽略这一步)  

    sudo chmod 777 build.linux  

然后编译  

    ./build.linux -j4
#### 2.出现下图问题  
![problem](https://github.com/BingooYang/Build-Vaa3d-on-Ubuntu/blob/master/Picture/p1.png)

## 四 其他

https://blog.csdn.net/DOGIMA/article/details/89671537