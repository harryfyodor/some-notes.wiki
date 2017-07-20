在学习使用Kaldi的过程中，为了更好地理解，对整个流程需要有个整体的把握。朋友推荐了这个不错的教程[教程链接](https://www.eleanorchodroff.com/tutorial/kaldi/kaldi-intro.html)，本文将会简单把教程中有用的部分记录下来。主要是作为自己的笔记。如果有幸有读者，能帮到你是我最大的荣幸。

教程的核心部分分为两个部分，一个部分是概念流程，一个是具体流程。前面虽然有介绍到一些路径相关的东西，但是由于太简单，于是不在这里说了。教程主要是带着我们一起走了一遍使用Kaldi的过程，每一个步骤都非常清晰。看完之后可以选择跟着教程走一遍，或者直接去运行一个egs下面的例子。后者可能会更快一点。

## 1 概念流程
这一个部分会比较“虚”地讲解Kaldi的整体流程，让人有一个总体的了解。
1. 获取一份有关语音数据的文本信息。
2. Kaldi要求用户使用的语音信息有特定的格式。比如说要有对应的说话人ID，分割的语音编号，路径等等。
3. 从语音中提取特征。这里的特征主要是MFCC。这是语音识别常用的特征。
4. 训练monophone模型。monophone是单音素模型，即与上下文无关。这个模型用于构建triphone模型。这里会估计一个GMM/HMM模型。
5. 使用语音模型进行对齐。这样做可以很好地优化。这里使用维特比算法（相关的还有前向算法和EM）不停地优化模型。
6. 训练triphone模型。triphone是三音素模型，即与前面以及后面的音素相关。这里会构建一个语音决策树（phonetic decision tree），减少参数量。
7. 再次使用模型进行对齐，并对模型进行再训练。涉及到的算法包括delta+delta-delta训练，LDA-MLLT和SAT，三种训练算法；Speaker independent aligment和fMLLR两种对齐算法。

## 2 具体流程
### 2.1 路径准备
前期需要有一些路径上的准备。在根目录上，要引入steps和utils两个工具，并且复制一份path.sh过来。
在根目录下面有exp文件夹，用于存放结果;有conf文件夹，用于存放配置文件；data文件夹，用于存放生成的一些文件。
有关data文件夹和local文件夹，或者train文件夹的相关内容，可以看我的[另一个笔记](https://github.com/harryfyodor/harry_blog/wiki/Kaldi-%E6%95%B0%E6%8D%AE%E5%87%86%E5%A4%87)。
### 2.2 data/train文件夹，data/local/dict文件夹data/lang文件夹
在教程中，详细介绍了以上三个文件夹的文件以及作用，非常简明。由于这一部分的内容和我的[另一个笔记](https://github.com/harryfyodor/harry_blog/wiki/Kaldi-%E6%95%B0%E6%8D%AE%E5%87%86%E5%A4%87)重合度太高，所以在这里就不再赘述。如果选择看原文的教程，有一个需要注意的地方。虽然教程中新建的文件夹是data/local/lang，但是根据官网，使用data/local/dict会更加清晰一点。（因为在后续可能会用到data/local/lang做临时路径）
### 2.3 并行计算
设置并行计算，加快运行程序的速度。在根目录下面新建一个文件cmd.sh。里面根据需要可以设置不同的计算方法。
* run.pl 在本机上运行的时候使用
* queue.pl 允许使用Sun Grid Engine进行Grid Computing。
* slurm.pl 允许使用其他的Grid Engine进行Grid Computing。
例子如下：
```
train_cmd="queue.pl"
decode_cmd="queue.pl --mem 2G"
```
### 2.4 mfcc.conf
文件主要是配置两个参数，是否使用能量采样，以及采样的频率。
```
--use-energy=false
--sample-frequency=16000
```
### 2.5 特征提取
这一个步骤用于提取特征。特征主要是MFCC特征。同时还要做CMVN进行归一化。正如下面例子代码所示。--nj用于输入线程数目。
```
mfccdir=mfcc
x=data/train
steps/make_mfcc.sh --cmd "$train_cmd" --nj 16 $x exp/make_mfcc/$x $mfccdir
steps/compute_cmvn_stats.sh $x exp/make_mfcc/$x $mfccdir
```
### 2.6 单音素模型的训练和对齐
单因素模型的训练分为了下面的几个步骤：提取子样本 -> 进行训练 -> 进行对齐。
#### 提取子样本
提取子样本需要执行下面的程序。从头到尾，在data/train文件夹里面提取出10k份放到data/train_10k文件夹里。
```
utils/subset_data_dir.sh --first data/train 10000 data/train_10k
```
#### 进行训练
--nj设置工作数，这里是10。--cmd设置使用什么工具进行运算，详情见2.3。然后需要两个输入参数路径和一个输出参数路径。
```
steps/train_mono.sh --boost-silence 1.25 --nj 10 --cmd "$train_cmd" \
data/train_10k data/lang exp/mono_10k
```
#### 进行对齐
```
```
### 2.7 三音素模型的训练和对齐