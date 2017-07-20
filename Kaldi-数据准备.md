本文章参考`Kaldi`的`hkust`例子数据准备生成的内容总结的。官网上也有数据准备相关的文章，写得比这里好，这里主要作为个人的记录。`Kaldi`数据准备分为几个阶段。
* 数据准备阶段，一般在`prep_data`之类名字的脚本里面
* 字典准备阶段，一般在`prep_dict`之类名字的脚本里面
* 语言模型准备，一般在`prep_lang`之类名字的脚本里面
## /data/local
`data/local`下的几个文件夹，里面的文件会在数据准备的时候生成
* `dict` 
* `lang` 
* `train`以及相关的文件夹

### dict文件夹
* `words.txt`: 每一个单词的列表
* `nonslience_phones.txt`: 非静音的`words`集合
* `slience_phones.txt`: 静音下`words`的集合
* `lexicon.txt`: `words`与对应的音素
* `extra_questions.txt`: 各种音素的分类

### lang文件夹
* align_lexicon.txt 格式类似如下 会进行区分，进行模糊的处理
```
ADOBE AH_B D_I OW_I B_I IY_E
```
* lexiconp_disambig.txt 消除歧义的时候使用，格式如下所示
```
ADOBE    1.0    AH_B D_I OW_I B_I IY_E
```
* phone_map.txt 每一个音素的开始，中间，结束的映射
```
AA3 AA3_B AA3_E AA3_I AA3_S
```
### train相关文件夹
* segment文件 进行分片，把有声音的地方单独分出来，格式是：文件及某一段声音的编号，某一段声音，时间区间
```
20040527_210939_A901153_B901154-A-008741-008955 20040527_210939_A901153_B901154-A 87.41 89.55
```
* text文件 每一个文件里面的一段声音，以及声音对应的内容的列表，内容的列表里面有空格的分隔
```
20040527_210939_A901153_B901154-A-012980-013416 听说 长 白山 天池 挺好 的
```
* transcripts.txt 和text文件基本一样，但是就是后面的文字没有空格

* wav.scp 对应的文件的名称，角色的名字，工具以及路径
```
20040602_214251_A001160_B001159-A /mingback/2017intern/acoustic_group/kaldi/egs/hkust/s5/../../../tools/sph2pipe_v2.5/sph2pipe -f wav -p -c 1 /mingback/l223B/databases/hkust/LDC2005S15/DVD1/data/audio/train
/20040602_214251_A001160_B001159.sph |
```
* sph.scp 对应的文件以及文件的路径

* utt2spk 对应的每一个语音片断对应每一个说话人，前面的一段声音，后面是一个说话人
```
20040527_210939_A901153_B901154-A-012980-013416 20040527_210939_A901153_B901154-A
```
* sph.flist文件列表，里面是文件的路径列表集合

## /data
而在data文件夹下面又会有不同的文件夹

### lang文件
* oov.txt
* oov.int
* phones.txt dui
* words.txt
* topo
* G.fst, L.fst, L_disambig.fst

### train文件