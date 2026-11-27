# Meu primeiro pipeline de CI

Este repositório é um **projeto acadêmico** criado para praticar os conceitos básicos de Integração Contínua (CI) e conhecer o funcionamento do GitHub Actions. A aplicação é intencionalmente simples: uma calculadora em Python que serve de base para executar testes automatizados e verificar a qualidade do código em uma pipeline.

> O objetivo principal é aprender e demonstrar um fluxo de CI; este projeto não se destina a uso em produção.

## Aplicação

O módulo `calculadora.py` contém duas operações:

- `somar(a, b)`: retorna a soma dos valores.
- `dividir(a, b)`: retorna a divisão dos valores e gera um `ValueError` quando o divisor é zero.

Exemplo de uso:

```python
from calculadora import dividir, somar

print(somar(2, 3))    # 5
print(dividir(10, 2)) # 5.0
```

## Pipeline de CI

O workflow [`ci.yml`](.github/workflows/ci.yml) é executado em pushes e pull requests direcionados à branch `main`. Em um runner Ubuntu, ele:

1. Obtém o código do repositório e configura o Python 3.12.
2. Instala as dependências listadas em `requirements.txt`.
3. Executa os testes automatizados com `pytest`.
4. Verifica a qualidade do código com `flake8`.

Os resultados do GitHub Actions ajudam a identificar em qual etapa uma alteração falhou. Quando os testes e a análise passam, a execução fica verde; falhas são sinalizadas na pipeline para facilitar a investigação. Essa validação contribui para encontrar problemas antes que as alterações sejam integradas, mas, por si só, não impede commits locais.

## Executar localmente

Com Python 3.12 instalado, instale as dependências:

```bash
python -m pip install -r requirements.txt
```

Execute os testes:

```bash
python -m pytest -v
```

Verifique a qualidade do código:

```bash
python -m flake8 calculadora.py test_calculadora.py
```

## Estrutura do repositório

```text
.
├── .github/workflows/ci.yml  # Pipeline do GitHub Actions
├── calculadora.py            # Operações da calculadora
├── test_calculadora.py       # Testes automatizados
└── requirements.txt          # Dependências de desenvolvimento
```
