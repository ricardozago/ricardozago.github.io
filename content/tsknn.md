+++
title = "tsknn"
slug = ""
+++

![tsknn](/images/tsknn.jpg)

**tsknn** (Time Series K-Nearest Neighbors) é uma implementação em Python do algoritmo *k-nearest neighbors* (KNN) projetada especificamente para previsão de séries temporais.

Trata-se de uma reimplementação pura em Python e NumPy do pacote [tsfknn](https://github.com/franciscomartinezdelrio/tsfknn) do R — totalmente reescrita do zero sem depender de extensões em C. Ao aproveitar operações otimizadas do NumPy, o TSKNN alcança alto desempenho mantendo-se leve e fácil de instalar.

## Links

[Github](https://github.com/ricardozago/tsknn)  
[PyPi](https://pypi.org/project/tsknn/)

## Instalação

```bash
pip install tsknn
```

Ou clone o repositório e instale localmente:

```bash
git clone https://github.com/ricardozago/tsknn.git
cd tsknn
pip install .
```

## Exemplo de uso

```python
import numpy as np

from tsknn import tsknn

X = np.random.rand(1000)

model = tsknn(
    cf="mean",  # também median ou weighted
    h=24,  # horizonte de previsão
    transform="multiplicative",  # também additive ou None
    msas="recursive",  # também mimo
    lags=[1, 2, 3, 4, 5, 6], # lags considerados como features
    k=[5, 7, 9], # número de vizinhos a considerar
)
model.fit(X)
tsknn_resp = model.predict()
print(tsknn_resp)
```

## Testes

Para rodar os testes e verificar a cobertura:

```bash
python -m pytest --cov=tsknn --cov-report term-missing
```

Para executar todos os testes, é necessário ter o R instalado, já que os resultados são comparados com o pacote original `tsfknn`. Também é necessária a biblioteca `rpy2` para a interface entre Python e R.

## Contribuições

Contribuições são bem-vindas! Abra *issues* ou *pull requests*.

1. Faça um fork do projeto
2. Crie sua branch (`git checkout -b feature/feature-name`)
3. Faça o commit das alterações (`git commit -am 'feat: new feature'`)
4. Envie para a branch (`git push origin feature/feature-name`)
5. Abra um Pull Request

## Licença

Este projeto está licenciado sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
