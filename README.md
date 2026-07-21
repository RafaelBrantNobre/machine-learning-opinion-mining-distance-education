# Mineração de Opiniões em Avaliações da Educação a Distância

Pesquisa de Iniciação Científica sobre análise de sentimento aplicada a respostas abertas de questionários de avaliação institucional da modalidade EaD.

O objetivo é transformar comentários livres de estudantes em informação estruturada, capaz de apoiar decisões sobre videoaulas, fóruns, atividades e atuação docente.

## Contexto

Questionários de avaliação costumam gerar muitos dados fechados e pouco aproveitamento do campo aberto, justamente onde está o comentário mais rico. Ler tudo manualmente não escala. Classificar automaticamente exige, antes, uma base rotulada com qualidade.

Este repositório documenta esse caminho, começando pela preparação dos dados para a rotulagem manual.

## Estrutura

```
.
├── data
│   ├── raw/dataset_ead.xlsx        Dados originais anonimizados
│   ├── processed/                  Saídas geradas pelos notebooks
│   └── README.md                   Dicionário de dados
├── notebooks
│   └── 01_tratamento_dados_classificacao_manual.ipynb
├── requirements.txt
└── README.md
```

## Etapas do projeto

1. Tratamento dos dados para classificação manual (concluído)
2. Rotulagem manual do corpus (em andamento)
3. Pré-processamento textual e vetorização
4. Modelos de classificação de sentimento
5. Modelagem de tópicos

## Parte 1: tratamento dos dados

O notebook aplica uma sequência de filtros e reduz o corpus de 6.697 registros para 1.207 respostas com conteúdo textual real.

| Etapa | Registros restantes |
|---|---|
| Base original | 6.697 |
| Após remover "sem resposta" | 1.616 |
| Após remover respostas de escala Likert | 1.239 |
| Após remover textos sem conteúdo | 1.212 |
| Corpus final para rotulagem | 1.207 |

Além da limpeza, o notebook aplica três decisões que reduzem o esforço da rotulagem manual:

Rotulagem automática de respostas triviais, como "ok" ou "Ótimo", que não exigem julgamento humano.

Ordenação crescente por número de palavras, para que a rotulagem comece pelos textos curtos e ganhe ritmo antes dos comentários longos.

Identificação de respostas repetidas, permitindo rotular uma vez e propagar o rótulo. A deduplicação resolve 18% das linhas.

## Perfil do corpus

As 1.207 respostas somam 19.237 palavras. A média é de 15,9 palavras por resposta e a mediana, 10. A distribuição é bastante assimétrica: metade dos comentários é curta, enquanto o maior deles chega a 162 palavras.

Essa assimetria é o motivo pelo qual a ordenação por tamanho faz diferença no processo de rotulagem.

## Como executar

```bash
git clone https://github.com/RafaelBrantNobre/mineracao-opinioes-ead.git
cd mineracao-opinioes-ead
pip install -r requirements.txt
jupyter notebook notebooks/
```

Os notebooks usam caminhos relativos e leem diretamente de `data/raw`.

## Dados

Os dados são anônimos e não contêm nome, matrícula, e-mail ou qualquer identificador dos respondentes. As respostas foram coletadas em questionários institucionais de avaliação entre 2018 e 2023.

O dicionário de dados está em `data/README.md`.

## Autor

Rafael Brant, graduando em Sistemas de Informação na Unimontes.

Pesquisa desenvolvida no programa de Iniciação Científica.
