+++
title = "BERTugues"
slug = "BERTugues"
+++

**BERTugues** is a text embedding model for Brazilian Portuguese trained exclusively on Portuguese data.

[Use BERTugues on Hugging Face](https://huggingface.co/ricardoz/BERTugues-base-portuguese-cased)

[Visit the GitHub repository for tutorials and examples](https://github.com/ricardozago/BERTugues)

![huggingface](/bertugues/Hugginface.png)

BERTugues was pre-trained following the original [BERT paper](https://arxiv.org/abs/1810.04805v2) objectives—Masked Language Modeling (MLM) and Next Sentence Prediction (NSP)—for 1 million steps on over 20 GB of Portuguese text from [BrWAC](https://www.inf.ufrgs.br/pln/wiki/index.php?title=BrWaC) and Wikipedia, with key improvements:

- **Cleaner vocabulary:** removed thousands of rare East Asian/special tokens unused in Portuguese before training the tokenizer.
- **😀 Emoji support:** added common emojis to the tokenizer, improving downstream performance on social and sentiment tasks.
- **Quality filtering:** filtered low-quality BrWAC texts using heuristics from Google's [Gopher paper](https://arxiv.org/abs/2112.11446).

## Tokenizer

Replacing rarely used tokens reduced the average number of split words per text on [ASSIN2](https://huggingface.co/datasets/assin2) from 3.8 (BERTimbau) and 7.4 (Multilingual BERT) down to 3.0.

![subtokens](/bertugues/subtokens_counts.png)

## Benchmarks

Evaluated on Portuguese movie review classification ([IMDB PT-BR](https://www.kaggle.com/datasets/luisfredgs/imdb-ptbr)) and legal text similarity ([JurisBERT](https://repositorio.ufms.br/handle/123456789/5119)), outperforming Multilingual BERT and competing closely with BERTimbau.
