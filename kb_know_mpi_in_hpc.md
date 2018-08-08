参见：http://mpitutorial.com/tutorials/mpi-hello-world/


# 建立mpi环境

https://www.slothparadise.com/how-to-setup-mpi-on-centos-7-2-connected-virtual-machines-part-2/
 
准备两台机器

yum install -y mpich-3.2   mpich-3.2-devel

mpich-3.2提供mpirun ,libmpi.so 
mpich-3.2-devel 提供mpicc ,编译代码



## 机器之间相互ssh互信


## 都关闭防火墙



## 共享磁盘
把代码或者程序放在共享磁盘之上，因为运行的时候是在每个机器上启动进程
如：/data/

# build and run "hello world" 

## build 
```bash
cd /data/

git clone https://github.com/wesleykendall/mpitutorial
cd mpitutorial/tutorials/mpi-hello-world/code

[root@ose0 code]# make
/usr/lib64/mpich-3.2/bin/mpicc -o mpi_hello_world mpi_hello_world.c
```

## run
```bash
[root@ose0 tutorials]# cat main.sh 
export PATH=/usr/lib64/mpich-3.2/bin:$PATH
export LD_LIBRARY_PATH="/usr/lib64/mpich-3.2/lib:$LD_LIBRARY_PATH"
export MPIRUN=/usr/lib64/mpich-3.2/bin/mpirun
export MPI_HOSTS=host_file
./run.py mpi_hello_world

[root@ose0 tutorials]# cat host_file 
ose0:2
ose1:4


[root@ose0 tutorials]# ./main.sh 
/usr/lib64/mpich-3.2/bin/mpirun -n 4 -f host_file ./mpi-hello-world/code/mpi_hello_world
Hello world from processor ose0.cloud.genomics.cn, rank 0 out of 4 processors
Hello world from processor ose0.cloud.genomics.cn, rank 2 out of 4 processors
Hello world from processor ose1.cloud.genomics.cn, rank 1 out of 4 processors
Hello world from processor ose1.cloud.genomics.cn, rank 3 out of 4 processors
```