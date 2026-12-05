+++
title = "BERTugues"
slug = ""
+++

O BERTugues é um modelo de embedding de texto para o português Brasileiro treinato com dados exclusivamente em português.

[Use o BERTugues! Acesse pelo Hugging Face!](https://huggingface.co/ricardoz/BERTugues-base-portuguese-cased)

[Acesse nosso Github para tutoriais de uso e exemplos de aplicação!](https://github.com/ricardozago/BERTugues)

![huggingface](Hugginface.png)

O BERTugues foi pré-treinado seguindo os mesmos passos do [paper original do BERT](https://arxiv.org/abs/1810.04805v2), com os objetivos de Masked Language Modeling (MLM) e Next Sentence Prediction (NSP), com 1 milhão de *steps*, usando mais de 20 GB de textos. Como o [Bertimbau](https://huggingface.co/neuralmind/bert-base-portuguese-cased), foi pré-treinado com o dataset [BrWAC](https://www.inf.ufrgs.br/pln/wiki/index.php?title=BrWaC) e a Wikipédia em português para o Tokenizador, contando com algumas melhorias no fluxo de treinamento, como:
+ **Remoção de caracteres pouco comuns no português do treinamento do Tokenizador.** No Bertimbau mais de 7000 dos 29794 usam caracteres orientais ou especiais, quase nunca usados no português. Por exemplo, existem os tokens: "##漫", "##켝", "##前", já no BERTugues fizemos a remoção desses caracteres antes de treinar o tokenizador;
+ **😀 Adição dos principais Emojis no Tokenizador.** A Wikipédia conta com poucos Emojis em seu texto, dessa forma um baixo número de Emojis entravam nos Tokens. Como já [demonstrado na literatura](https://arxiv.org/abs/1910.13793), eles são importantes numa série de tarefas;
+ **Filtragem de qualidade dos textos do BrWAC** seguindo o modelo heurística proposta pelo [paper do modelo Gopher](https://arxiv.org/abs/2112.11446) do Google, onde removemos do BrWac textos de baixa qualidade.

## Tokenizador

Com a substituição dos Tokens pouco usados no português conseguimos diminuir a quantidade média de palavras que são quebradas em mais de um Token. No teste utilizando o [assin2](https://huggingface.co/datasets/assin2), mesmo dataset utilizando pelo Bertimbau para fazer o teste na dissertação de mestrado, diminuímos a quantidade média de palavras quebradas por texto de 3,8 para 3,0, no BERT multilinguagem esse número era 7,4.

![subtokens](subtokens_counts.png)


## Performance

Para comparar a performance testamos um problema de classificação de textos, utilizando a base de reviews de filmes do [IMDB](https://www.kaggle.com/datasets/luisfredgs/imdb-ptbr), que foi traduzida para o português e possui uma boa qualidade. Neste problema utilizamos a representação do BERTugues da frase e passamos ela por um modelo de Random Forest para realizar a classificação.

Também utilizamos a comparação de performance do paper [JurisBERT: Transformer-based model for embedding legal texts](https://repositorio.ufms.br/handle/123456789/5119), que pré-treina um BERT especialmente para textos de um domínio, usando o BERT multilinguagem e o Bertimbau como baseline. Neste caso utilizamos o [código disponibilizado pelo time do paper](https://github.com/alfaneo-ai/brazilian-legal-text-benchmark) e adicionamos o BERTugues. O modelo é utilizado para comparar se dois textos são do mesmo assunto ou não.

| Modelo              | IMDB (F1) | STJ (F1) | PJERJ (F1) | TJMS (F1) | Média F1 |
|---------------------|-----------|----------|------------|-----------|----------|
| BERT Multilinguagem | 72,0%     | 30,4%    | 63,8%      | 65,0%     | 57,8%    |
| Bertimbau-Base      | 82,2%     | 35,6%    | 63,9%      | 71,2%     | 63,2%    |
| Bertimbau-Large     | **85,3%**     | 43,0%    | 63,8%      | **74,0%**     | 66,5%    |
| BERTugues-Base      | 84,0%     | **45,2%**    | **67,5%**      | 70,0%     | **66,7%**    |

O BERTugues foi superior em 3 de 4 tarefa em relação ao Bertimbau-base e em 2 das 4 tarefas superior ao Bertimbau-Large, um modelo muito maior (3x mais parâmetros) e custoso computacionalmente.

## Exemplo de uso

Diversos exemplos de uso estão disponíveis no nosso  [nosso Github](https://github.com/ricardozago/BERTugues). Para uma rápida consulta adicionamos 2 exemplos abaixo:

Predição de palavras mascaradas (Masked Language Modeling):

```python
from transformers import BertTokenizer, BertForMaskedLM, pipeline

model = BertForMaskedLM.from_pretrained("ricardoz/BERTugues-base-portuguese-cased")
tokenizer = BertTokenizer.from_pretrained("ricardoz/BERTugues-base-portuguese-cased", do_lower_case=False)

pipe = pipeline('fill-mask', model=model, tokenizer=tokenizer, top_k = 3)
pipe('[CLS] Eduardo abriu os [MASK], mas não quis se levantar. Ficou deitado e viu que horas eram.')

# [{'score': 0.7272418141365051,
#   'token': 7292,
#   'token_str': 'olhos',
#   'sequence': 'Eduardo abriu os olhos, mas não quis se levantar. Ficou deitado e viu que horas eram.'},
#  {'score': 0.2677205801010132,
#   'token': 12761,
#   'token_str': 'braços',
#   'sequence': 'Eduardo abriu os braços, mas não quis se levantar. Ficou deitado e viu que horas eram.'},
#  {'score': 0.0007434834260493517,
#   'token': 24298,
#   'token_str': 'óculos',
#   'sequence': 'Eduardo abriu os óculos, mas não quis se levantar. Ficou deitado e viu que horas eram.'}]

```

Criação de um embedding para uma frase:

```python
from transformers import BertTokenizer, BertModel, pipeline
import torch

model = BertModel.from_pretrained("ricardoz/BERTugues-base-portuguese-cased")
tokenizer = BertTokenizer.from_pretrained("ricardoz/BERTugues-base-portuguese-cased", do_lower_case=False)

input_ids = tokenizer.encode('[CLS] Eduardo abriu os olhos, mas não quis se levantar. Ficou deitado e viu que horas eram.', return_tensors='pt')

with torch.no_grad():
    last_hidden_state = model(input_ids).last_hidden_state[:, 0]

last_hidden_state
	
# tensor([[-1.5727e+00,  5.4707e-01, -2.6169e-01, -3.0714e-01, -9.4545e-01,
#           4.1557e-01, -7.9884e-01, -2.1481e-01,  5.9792e-01, -1.4198e+00,
#           1.1929e-01,  8.0228e-01,  5.4977e-01,  1.2710e+00, -2.9444e-01,
#           1.3398e+00,  1.4413e-01,  8.2983e-01, -8.2349e-02,  1.8593e-01,
```

## Publicações que fizeram uso do BERTugues

* Eugénio Ribeiro, Nuno Mamede, Jorge Baptista - **Automatic Text Readability Assessment in European Portuguese** - Proceedings of the 16th International Conference on Computational Processing of Portuguese (Vol. 1, março de 2024) - [Link](https://aclanthology.org/2024.propor-1.10/)

* Eugénio Ribeiro, Nuno Mamede, Jorge Baptista - **Avaliação Automática do Nível de Complexidade de Textos em Português Europeu** - Linguamática (Volume: 16, Número: 2, 2024) - DOI: [10.21814/lm.16.2.449](https://doi.org/10.21814/lm.16.2.449)

* Patrícia Gameiro, Marcio L. Inácio, Hugo G. Oliveira, Ana Alves - **Sequence Labeling for Pun Location and Detection in Portuguese** - Progress in Artificial Intelligence. EPIA 2024. Lecture Notes in Computer Science (Volume: 14969, novembro de 2024) - DOI: [10.1007/978-3-031-73503-5_21](https://doi.org/10.1007/978-3-031-73503-5_21)

* Miguel Nunes Gonçalves - **Filling the gaps in the European Portuguese NLP benchmarking** - Dissertação de Mestrado (Engenharia Informática e de Computadores), Instituto Superior Técnico, Universidade de Lisboa (novembro de 2024) - [Link](https://fenix.tecnico.ulisboa.pt/cursos/meic-t/dissertacao/1128253548923840)

* Guilherme S. M. de C. Paes - **Detecção de textos gerados por LLMs em português** - Monografia (Ciência da Computação), Universidade Federal de Ouro Preto (março de 2025) - [Link](https://monografias.ufop.br/bitstream/35400000/7640/3/MONOGRAFIA_Detec%C3%A7%C3%A3oTextosGerados.pdf)

* Annie Amorim, Gabriel Assis, Laura Ribeiro, Daniel de Oliveira, Aline Paes - **Language Flavors in the Lusophone World: A BERT-Based Social Media Study of Portuguese in Brazil, Portugal, and Mozambique** - Proceedings of the 40th ACM/SIGAPP Symposium on Applied Computing (SAC ’25, pp. 1927–1934) - DOI: [10.1145/3672608.3707931](https://doi.org/10.1145/3672608.3707931)

* Guilherme S. M. de C. Paes, Arthur Negrão de F. M. C., Guilherme Silva, Ederson Júnior, Eduardo Luz, Pedro Silva - **Detection of texts generated by LLMs in Portuguese** - Anais do XXII Encontro Nacional de Inteligência Artificial e Computacional (ENIAC 2025) - DOI: [10.5753/eniac.2025.13952](https://doi.org/10.5753/eniac.2025.13952)

* André Barbosa, Igor C. Silveira, Denis D. Mauá - **An Empirical Analysis of Large Language Models for Automated Cross-Prompt Essay Trait Scoring in Brazilian Portuguese** - Journal of the Brazilian Computer Society (Volume: 31, Número: 1, outubro de 2025) - DOI: [10.5753/jbcs.2025.5817](https://doi.org/10.5753/jbcs.2025.5817)

* Wallace Ben Teng Lin WU, Luis Paulo Faina Garcia – **ModBERTBr: A ModernBERT-based Model for Brazilian Portuguese** – ENIAC 2025: Encontro Nacional de Inteligência Artificial e Computacional, Fortaleza/CE (Anais da SBC, pp. 2044–2055, 2025) – DOI: [10.5753/eniac.2025.14516](https://doi.org/10.5753/eniac.2025.14516)

* André Barbosa – **Automated Cross-Prompt Essay Trait Scoring in Brazilian Portuguese using Large Language Models** – Dissertação de Mestrado (Ciência da Computação), Instituto de Matemática e Estatística, Universidade de São Paulo (setembro de 2025) – DOI: [10.11606/D.45.2025.tde-25092025-141609](https://doi.org/10.11606/D.45.2025.tde-25092025-141609)

* Laís Nuto Rossman, Igor Cataneo Silveira, Denis Deratani Mauá - **Evaluating Automated Scoring Models on Official ENEM Essays** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 1, abril de 2026) - [Link](https://aclanthology.org/2026.propor-1.16/)

* Rafael Oleques Nunes, Bernardo Cobalchini Zietolie, Ricardo Zanini De Costa, Rodrigo Brock da Silva, João Victor Piardi Pacheco, Rafaela Dall'Agnol da Rocha, Dennis Giovani Balreira, Elisa Marchioro Stumpf, Juliana Roquele Schoffen - **Uso de Técnicas de Aprendizado de Máquina e Modelos de Língua de Larga Escala para Avaliação Automática de Textos do Exame Celpe-Bras** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 1, abril de 2026) - [Link](https://aclanthology.org/2026.propor-1.85/)

* Mariela M. Nina, Caio Veloso Costa, Lilian Berton, Didier A. Vega-Oliveros - **Efficient Fine-Tuning Methods for Portuguese Question Answering: A Comparative Study of PEFT on BERTimbau and Exploratory Evaluation of Generative LLMs** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 1, abril de 2026) - [Link](https://aclanthology.org/2026.propor-1.91/)

* Thiago Porto, Gabriel Gomes, Alexandre Bender, Ulisses Corrêa, Larissa Freitas, William Cruz, Marcellus Amadeus - **JabuticaBERT: Modern Portuguese Encoders from Scratch with RTD and Long-Context Training** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 1, abril de 2026) - [Link](https://aclanthology.org/2026.propor-1.93/)

* André Barbosa, Denis Deratani Mauá - **Automated Essay Scoring for Brazilian Portuguese: Evidence from Cross-Prompt Evaluation of ENEM Essays** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 2, abril de 2026) - [Link](https://aclanthology.org/2026.propor-2.11/)

* Rafael Torres Anchiêta, Roney Lira de Sales Santos, Raimundo Santos Moura - **Token-Level Pun Location Using Multi-Layer BERT with Mixture of Experts** - Proceedings of the 17th International Conference on Computational Processing of Portuguese (PROPOR 2026, Vol. 1, abril de 2026) - [Link](https://aclanthology.org/2026.propor-1.26/)

* Jonatas Henrique dos Santos, Julio C. S. Reis, Philipe de Freitas Melo, João Francisco Hecksher Olivetti, Thales Henrique Silva, Matheus Gontijo Guimaraes, Glaucio de Souza, Marcos Gonçalves, Fabrício Benevenuto, Filipe Belchior Bessa Zanovello, Marco Antônio Gonçalves Rodrigues, Cristiano Xavier Lima - **WhatsApp Vaccine Discourse (WhaVax): An Expert-Annotated Dataset and Benchmark for Health Misinformation Detection** - Proceedings of the International AAAI Conference on Web and Social Media (ICWSM 2026, Volume: 20, Número: 1, pp. 2768–2779, maio de 2026) - DOI: [10.1609/icwsm.v20i1.42781](https://doi.org/10.1609/icwsm.v20i1.42781)

* Rennê Ruan Alves Oliveira, Gustavo Cordeiro Galvão Van Erven, Luís Paulo Faina Garcia - **BERTomelo: Your Portuguese Encoder Best Friend** - arXiv preprint (junho de 2026) - DOI: [10.48550/arXiv.2606.28999](https://doi.org/10.48550/arXiv.2606.28999)

* Igor Cataneo Silveira - **Avaliação automática de redações no padrão ENEM: uma análise de benchmarks, suscetibilidade à manipulação, transferibilidade e feedback** - Tese de Doutorado (Ciência da Computação), Instituto de Matemática, Estatística e Ciência da Computação, Universidade de São Paulo (abril de 2026) - DOI: [10.11606/T.45.2026.tde-07072026-141438](https://doi.org/10.11606/T.45.2026.tde-07072026-141438)

## Mais informações

Para mais informações acesso [nosso Github](https://github.com/ricardozago/BERTugues)!
