(施工中)
[参考链接](https://jrmeyer.github.io/kaldi/2016/12/15/DNN-AM-Kaldi.html)

## 1 介绍
必要条件GMM-HMM
DNN是一个工具，输入输出
EM算法align，此时不需要
初始值由语音的帧，对比神经网络和真实的音素，通过loss function 和 backpropigation不停训练
得到最佳的权值和偏置

## 2 训练DNN
以`kaldi/egs/wsj/s5/local/online/run_nnet2_baseline.sh`为例子修改的

整体流程
### 2.1 DNN训练前的准备
### 2.2 进行训练
#### 2.2.1 总述
#### 2.2.2 检查文件
要提前先GMM-HMM并align
需要至少有以下的文件
* $data_dir/feats.scp 
* $lang_dir/topo 
* $ali_dir/ali.1.gz 
* $ali_dir/final.mdl 
* $ali_dir/tree 
* $ali_dir/num_jobs;
用于提取参数
#### 2.2.3 LDA transform
怎样执行程序
要获取到什么参数
* feat_dim
* lda_dim
* lda_mat
#### 2.2.4 Training Examples
获取到训练样例
#### 2.2.5 配置文件
nnet.config
* SpliceComponent
* FixedAffineComponent
* AffineCompoent
* TanhCompoent
* AffineCompoent
* SoftmaxComponet
hidden.config
* AffineComponent
* TanhComponent
#### 2.2.6 初始化
nnet-am-init
生成0.mdl
nnet-am-transition
初始化trainsition
#### 2.2.7 不停循环
训练，接近参数值
nnet-train-parallel
### 2.3 decode解码检查
