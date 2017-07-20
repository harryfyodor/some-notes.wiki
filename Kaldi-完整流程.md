在学习使用`Kaldi`的过程中，为了更好地理解，对整个流程需要有个整体的把握。朋友推荐了这个不错的教程[教程链接](https://www.eleanorchodroff.com/tutorial/kaldi/kaldi-intro.html)，本文将会简单把教程中有用的部分记录下来。主要是作为自己的笔记。如果有幸有读者，能帮到你是我最大的荣幸。

教程的核心部分分为两个部分，一个部分是概念流程，一个是具体流程。前面虽然有介绍到一些路径相关的东西，但是由于太简单，于是不在这里说了。教程主要是带着我们一起走了一遍使用`Kaldi`的过程，每一个步骤都非常清晰。看完之后可以选择跟着教程走一遍，或者直接去运行一个`egs`下面的例子。后者可能会更快一点。

## 1 概念流程
这一个部分会比较“虚”地讲解`Kaldi`的整体流程，让人有一个总体的了解。
1. 获取一份有关语音数据的文本信息。
2. `Kaldi`要求用户使用的语音信息有特定的格式。比如说要有对应的`说话人ID`，分割的语音编号，路径等等。
3. 从语音中提取特征。这里的特征主要是`MFCC`。这是语音识别常用的特征。
4. 训练`monophone`模型。`monophone`是单音素模型，即与上下文无关。这个模型用于后期构建`triphone`模型。这里会估计一个`GMM/HMM`模型。
5. 使用语音模型进行对齐。这样做可以很好地优化。这里使用维特比算法（相关的还有前向算法和`EM`）不停地优化模型。
6. 训练`triphone`模型。`triphone`是三音素模型，即与前面以及后面的音素相关。这里会构建一个语音决策树（`phonetic decision tree`），减少参数量。
7. 再次使用模型进行对齐，并对模型进行再训练。涉及到的算法包括`delta+delta-delta`训练，`LDA-MLLT`和`SAT`，三种训练算法；`Speaker independent aligment`和`fMLLR`两种对齐算法。

## 2 具体流程
### 2.1 路径准备
前期需要有一些路径上的准备。在根目录上，要引入`steps`和`utils`两个工具，并且复制一份`path.sh`过来。
在根目录下面有`exp`文件夹，用于存放结果;有`conf`文件夹，用于存放配置文件；`data`文件夹，用于存放生成的一些文件。
有关`data`文件夹和`local`文件夹，或者`train`文件夹的相关内容，可以看我的[另一个笔记](https://github.com/harryfyodor/harry_blog/wiki/Kaldi-%E6%95%B0%E6%8D%AE%E5%87%86%E5%A4%87)。
### 2.2 data/train文件夹，data/local/dict文件夹data/lang文件夹
在教程中，详细介绍了以上三个文件夹的文件以及作用，非常简明。由于这一部分的内容和我的[另一个笔记](https://github.com/harryfyodor/harry_blog/wiki/Kaldi-%E6%95%B0%E6%8D%AE%E5%87%86%E5%A4%87)重合度太高，所以在这里就不再赘述。如果选择看原文的教程，有一个需要注意的地方。虽然教程中新建的文件夹是`data/local/lang`，但是根据官网，使用`data/local/dict`会更加清晰一点。（因为在后续可能会用到`data/local/lang`做临时路径）
### 2.3 并行计算
设置并行计算，加快运行程序的速度。在根目录下面新建一个文件`cmd.sh`。里面根据需要可以设置不同的计算方法。
* `run.pl` 在本机上运行的时候使用
* `queue.pl` 允许使用`Sun Grid Engine`进行`Grid Computing`。
* `slurm.pl` 允许使用其他的`Grid Engine`进行`Grid Computing`。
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
这一个步骤用于提取特征。特征主要是`MFCC`特征。同时还要做`CMVN`进行归一化。正如下面例子代码所示。`--nj`用于输入线程数目。
```
mfccdir=mfcc
x=data/train
steps/make_mfcc.sh --cmd "$train_cmd" --nj 16 $x exp/make_mfcc/$x $mfccdir
steps/compute_cmvn_stats.sh $x exp/make_mfcc/$x $mfccdir
```
### 2.6 单音素模型的训练和对齐
单因素模型的训练分为了下面的几个步骤：提取子样本 -> 进行训练 -> 进行对齐。
#### 2.6.1 提取子样本
提取子样本需要执行下面的程序。从头到尾，在`data/train`文件夹里面提取出`10k`份放到`data/train_10k`文件夹里。
```
utils/subset_data_dir.sh --first data/train 10000 data/train_10k
```
#### 2.6.2 进行训练
`--nj`设置工作数，这里是10。`--cmd`设置使用什么工具进行运算，详情见2.3。然后需要两个输入参数路径和一个输出参数路径。
```
steps/train_mono.sh --boost-silence 1.25 --nj 10 --cmd "$train_cmd" \
data/train_10k data/lang exp/mono_10k
```
#### 2.6.3 进行对齐
这一个步骤和上一个步骤比较相似。但是这里需要用到上一个步骤训练出来的模型，所以上一个步骤的输出成为了这一个步骤的输入。
```
steps/align_si.sh --boost-silence 1.25 --nj 16 --cmd "$train_cmd" \
data/train data/lang exp/mono_10k exp/mono_ali || exit 1;
```
### 2.7 三音素模型的训练和对齐
训练三音素模型的时候常常需要用到两个参数，一个参数是`HMM`状态的数目，一个是高斯分布的数目。`HMM`状态的数目需要由总共多少个音素来决定的。比方说，有50个音素。那`HMM`状态选择50个理论上就足够了。但是，为了达到更好的效果，每一个音素都划分成开始-中间-结束三个阶段。这样以来，就需要有150个`HMM`状态了。状态数理论上要和音素数相匹配，但是不一定要相等。下面是通过不停迭代的方式，不停优化模型的过程。这是一个不错的例子。
```
# 训练delta
steps/train_deltas.sh --boost-silence 1.25 --cmd "$train_cmd" \
2000 10000 data/train data/lang exp/mono_ali exp/tri1 || exit 1;

# 对齐上面训练delta的结果
steps/align_si.sh --nj 24 --cmd "$train_cmd" \
data/train data/lang exp/tri1 exp/tri1_ali || exit 1;

# 训练 delta + delta-delta 三音素模型
steps/train_deltas.sh --cmd "$train_cmd" \
2500 15000 data/train data/lang exp/tri1_ali exp/tri2a || exit 1;

# 对齐 delta + delta-delta 三音素模型
steps/align_si.sh --nj 24 --cmd "$train_cmd" \
--use-graphs true data/train data/lang exp/tri2a exp/tri2a_ali || exit 1;

# 训练 LDA-MLLT 三音素模型
steps/train_lda_mllt.sh --cmd "$train_cmd" \
3500 20000 data/train data/lang exp/tri2a_ali exp/tri3a || exit 1;

# 使用 fMMLR，对齐 LDA-MLLT 三音素模型
steps/align_fmllr.sh --nj 32 --cmd "$train_cmd" \
data/train data/lang exp/tri3a exp/tri3a_ali || exit 1;

# 训练 SAT 三音素模型
steps/train_sat.sh --cmd "$train_cmd" \
4200 40000 data/train data/lang exp/tri3a_ali exp/tri4a || exit 1;

# 使用 fMMLR，对齐 SAT 三音素模型
steps/align_fmllr.sh --cmd "$train_cmd" \
data/train data/lang exp/tri4a exp/tri4a_ali || exit 1;
```

## 3 最后的话
为了更好的效果，可以在训练模型那里加入神经网络进行模型训练。在`Kaldi`里面也有很多相关的脚本。这一部分涉及很多东西，限于篇幅，这里先不讲。如果有机会会新开一个笔记进行这方面的讲解。