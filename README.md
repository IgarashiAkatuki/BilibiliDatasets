# BilibiliDatasets
由于GitHub不能存储大文件，语料已开源在 [huggingface](https://huggingface.co/datasets/Midsummra/bilibilicomment)

Bilibili评论区语料(2023年)

在2023年爬的b站评论区语料

不间断地从b站各个分区爬取的热门视频评论，共计500W条左右

没有经过任何清洗，所以数据比较脏

由于游戏区全是原神，所以不可避免会有很多原神有关的评论，如果不经清洗直接用来训练生成式模型或者对话模型可能会有很严重的biaes(模型一直在输出原神相关内容，，，)

有些datapoint中存在 “回复 @XXX :” ，表示该评论是对上一个datapoint的回复
