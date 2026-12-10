# IBM HR Analytics — Análise de Attrition (Rotatividade de Funcionários)

Projeto de análise de dados e modelagem para investigar os fatores que influenciam a saída de colaboradores (*employee attrition*) a partir do dataset IBM HR Analytics.

## Objetivo

Identificar padrões demográficos, operacionais e de satisfação associados à rotatividade de funcionários, apoiando diagnósticos de retenção e tomada de decisão em RH.

## Estrutura do Repositório

```text
ProjetoIBMattrition/
├── dados/
│   ├── employee_attrition.csv      # Base original
│   └── employee_attrition.parquet  # Base tratada em formato colunar
├── home.py                         # Aplicação / script principal
├── ambiente.yml                    # Dependências do ambiente
├── .env.exemplo                    # Exemplo de variáveis de ambiente
└── README.md
```

## Configuração do ambiente

1. Faça o clone do repositório que será criado a partir deste modelo.

    ```bash
    git clone ENDERECO_DO_REPOSITORIO
    ```

2. Crie um ambiente virtual para o seu projeto utilizando o gerenciador de ambientes de sua preferência.

    a. Caso esteja utilizando o `conda`, exporte as dependências do ambiente para o arquivo `ambiente.yml`:

      ```bash
      conda env export > ambiente.yml
      ```

    b. Caso esteja utilizando outro gerenciador de ambientes, exporte as dependências
    para o arquivo `requirements.txt` ou outro formato de sua preferência. Adicione o
    arquivo ao controle de versão, removendo o arquivo `ambiente.yml`.

Por padrão, o arquivo `.gitignore` já está configurado para ignorar arquivos de dados e
arquivos de Notebook (para aqueles que usam ferramentas como
[Jupytext](https://jupytext.readthedocs.io/en/latest/) e similares). Adicione ou remova
outros arquivos e diretórios do `.gitignore` conforme necessário. Caso deseje adicionar
forçadamente um Notebook ao controle de versão, faça um commit forçado com o
comando `git add --force NOME_DO_ARQUIVO.ipynb`.
