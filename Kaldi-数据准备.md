本文章参考`Kaldi`的`hkust`例子数据准备生成的内容总结的。官网上也有数据准备[相关的文章](https://shiweipku.gitbooks.io/chinese-doc-of-kaldi/content/data_preparation.html)，写得比这里好。这里主要作为个人的记录。`Kaldi`数据准备分为几个阶段。
* 数据准备阶段，一般在`prep_data`之类名字的脚本里面
* 字典准备阶段，一般在`prep_dict`之类名字的脚本里面

本文主要讲的是data文件夹下面的不同文件夹以及其相关的内容。主要有三中类型的文件夹。
* `train`相关的文件夹。一般由**数据准备**阶段准备。
* `lang`的文件夹，通过`local/dict`的文件生成。
* `local`文件夹，用来生成其他所需要的文件夹，其中的dict文件夹是生成语言模型的重要成分，实在**字典准备**阶段生成的。

## train（前四个文件需要手动生成，后面的文件可以通过工具生成）
* `segment`文件 进行分片，把有声音的地方单独分出来，格式是：文件及某一段声音的编号，某一段声音，时间区间。包含了文件和偏移。
```
20040527_210939_A901153_B901154-A-008741-008955 20040527_210939_A901153_B901154-A 87.41 89.55
```
* `text`文件 每一个文件里面的一段声音，以及声音对应的内容的列表，内容的列表里面有空格的分隔。
```
20040527_210939_A901153_B901154-A-012980-013416 听说 长 白山 天池 挺好 的
```
* `wav.scp`文件 对应的文件的名称，角色的名字，工具以及路径，最后会有一个管道符号。
```
20040602_214251_A001160_B001159-A /mingback/2017intern/acoustic_group/kaldi/egs/hkust/s5/../../../tools/sph2pipe_v2.5/sph2pipe -f wav -p -c 1 /mingback/l223B/databases/hkust/LDC2005S15/DVD1/data/audio/train
/20040602_214251_A001160_B001159.sph |
```
* `utt2spk`文件 对应的每一个语音片断对应每一个说话人，前面的一段声音，后面是一个说话人。
```
20040527_210939_A901153_B901154-A-012980-013416 20040527_210939_A901153_B901154-A
```
* `sph.scp`: 对应的文件以及文件的路径。
* `transcripts.txt`: 和`text`文件基本一样，但是就是后面的文字没有空格。
* `sph.flist`: 文件列表，里面是文件的路径列表集合。
* `spk2utt`文件: 不需要手动生成，用以下工具即可。
```
utils/utt2spk_to_spk2utt.pl data/train/utt2spk > data/train/spk2utt
```
* `feats.scp`文件: 提取出来的`mfcc`特征路径和片段联系起来。片段后面是字节的偏移量。
```
20040527_210939_A901153_B901154-A-001537-002423 /mingback/2017intern/acoustic_group/kaldi/egs/hkust/s5/mfcc/raw_mfcc_online_pitch_train.1.ark:10746
```
生成需要执行以下的命令：
```
steps/make_mfcc.sh --nj 20 --cmd "$train_cmd" data/train exp/make_mfcc/train $mfccdir
```
* `cmvn.scp`文件: 倒谱均值和方差归一化的统计量。每一个统计量都是矩阵，以每一个说话人为索引。
```
20040527_210939_A901153_B901154-A /mingback/2017intern/acoustic_group/kaldi/egs/hkust/s5/mfcc/cmvn_train.ark:34
```
生成需要执行以下命令。
```
steps/compute_cmvn_stats.sh data/train exp/make_mfcc/train $mfccdir
```
验证路径可以使用下面的一个工具：
```
utils/validate_data_dir.sh data/train
```

## lang（这里的文件都不需要手动生成）
* `oov.txt`: 所有在词汇表以外的词都映射到这个word。
* `oov.int`: 上面的文件里面的word对应的编号。
* `phones.txt` 每一个音素以及其对应的编号。
* `words.txt` 每一个word以及对应的编号。
* `topo`: HMM模型的拓扑结构（自动生成，以后有机会再研究）。
* `G.fst`, `L.fst`, `L_disambig.fst`: 路径图。在语音识别里面最终实现的一个路径图。这个图里可以看到各种音素的转移。
* `/phone`: 音素的文件夹，里面有音素不同格式的信息，csl，txt，int。
* `/phone/context_indep.txt`: 包含所有的假音。会加上音的阶段，比如开始或者结束。
```
SIL
SIL_B 开端静音
SIL_E 末静音
SIL_I 内静音
SIL_S 单独词
```
* `/phones/slience.txt` && `/phone/nonslience.txt`
* `/phones/disambig.txt`
* `/phones/optional_silence.txt`
* `/phones/sets.txt`
* `/phones/extra_questions.txt`
* `/phones/word_boundary.txt`

### lang文件夹的生成
`data/lang/`下面的所有内容可以通过下面的工具生成：
```
utils/prepare_lang.sh data/local/dict "<UNK>" data/local/lang data/lang
```
* `data/local/dict`: 输入目录（需要用户去准备）。
* `"<UNK>"`: 标注的oov的映射词。
* `data/local/lang`: 脚本的临时目录。
* `data/lang`: 输出目录。
* `--share-silence-phones`: 一个可以添加的重要选项，表示各种静音音素共享概率，默认为false。

## local（存放输入文件）
`local`文件夹是用来存放输入文件以及临时文件的地方。这是目前本人的理解，如果有误，恳请纠正。
### local/dict
* `words.txt`: 每一个单词的列表。
* `nonslience_phones.txt`: 非静音的`words`集合。一行可以有多个音素，表示不同的重音或者中文的声调。
* `slience_phones.txt`: 静音下`words`的集合。
* `lexicon.txt`: `words`与相对应的音素。
* `lexiconp.txt`: 如果想使用概率，那么就要创建这一个文件而不是上面的那个文件。
* `extra_questions.txt`: 各种音素的分类（还不是非常清晰）。

### local/lang文件夹
* `align_lexicon.txt`: 格式类似如下 会进行区分，进行模糊的处理。
```
ADOBE AH_B D_I OW_I B_I IY_E
```
* `lexiconp_disambig.txt`: 消除歧义的时候使用，格式如下所示。
```
ADOBE    1.0    AH_B D_I OW_I B_I IY_E
```
* `phone_map.txt`: 每一个音素的开始，中间，结束的映射。
```
AA3 AA3_B AA3_E AA3_I AA3_S
```