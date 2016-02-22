1.安装cuda、opencv

https://github.com/shuimulinxi/Install-OpenCV/blob/master/Centos%206.5.sh

https://github.com/shuimulinxi/centos6.5_cuda7.5/wiki/CentOS%E4%B8%AD%E7%A6%81%E7%94%A8nouveau%E9%A9%B1%E5%8A%A8


2.安装boost

$ tar -xvf ./boost_1_55_0.tar.bz2

$ cd boost_1_55_0

$ ./bootstrap.sh

$ ./b2 toolset=gcc

$ ./b2 install --prefix=/usr/local


3.安装atlas、snappy

$ yum install atlas-devel snappy-devel boost-devel


4.安装protobuf

$ cd ~/caffe 

$ tar –xvf protobuf-2.5.0.tar.gz 

$ cd protobuf-2.5.0 

$ ./configure --prefix=/usr/local

$ make 

$ make install


5.安装leveldb

$ cd ~/caffe 

$ tar –xvf leveldb-1.7.0.tar.gz 

$ cd leveldb-1.7.0 

$ make

$ cp libleveldb* /usr/lib/

$ cp –r include/leveldb /usr/local/include



6.安装hdf5

$ cd ~/caffe 

$ tar –xvf hdf5-1.8.8.tar.bz2 

$ cd hdf5-1.8.8 

$ ./configure --prefix=/usr/local

$ make 

$ make install


7.安装glog

$ cd ~/caffe 

$ tar –xvf glog-0.3.3.tar.gz 

$ cd glog-0.3.3 

$ ./configure 

$ make

$ make install


8.安装gflags

$ cd ~/caffe 

$ unzip master.zip 

$ cd gflags-master 

$ mkdir build

$ cd build 

$ export CXXFLAGS=”-fPIC” 

$ cmake .. 

$ make

$ make install


9.安装lmdb

$ wget https://codeload.github.com/LMDB/lmdb/tar.gz/LMDB_0.9.15

$ tar -xvf LMDB_0.9.15.tar.gz

$ make

$ make install