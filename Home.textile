安装cuda：

nvidia版本过低时，运行cuda会报错：cudaErrorInsufficientDriver

卸载旧版本：
sudo apt-get remove --^Crge nvidia*
ctrl+alt+f1 进入到命令行界面
关闭图形界面：
sudo service lightdm stop
安装新版驱动：
./NVIDIA-Linux-x86_64-352.21.run

重新运行cuda的用例：
cd /home/bond/NVIDIA_CUDA-7.0_Samples/bin/x86_64/linux/release 
./mergeSort
 Starting...
GPU Device 0: "GeForce GTX 660" with compute capability 3.0
Allocating and initializing host arrays...

Allocating and initializing CUDA arrays...

Initializing GPU merge sort...
Running GPU merge sort...
Time: 36.640999 ms




