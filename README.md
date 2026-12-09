# Cidade Resiliente: padrões de registros de alagamentos no Recife (2020-2024)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Breninf/-Cidade_Resiliente/blob/main/notebook/Cidade_Resiliente_Colab_Unico.ipynb)

Código e resultados do artigo **Cidade Resiliente**, desenvolvido na disciplina de Big Data (Sistemas de Informação, Uninassau, Olinda, 2026). O estudo é **exploratório**: cruza os registros de atendimento da Defesa Civil do Recife com a chuva diária da APAC e do INMET e agrupa os bairros por padrão de ocorrência.

> **Atenção ao interpretar:** registro de atendimento não é prova de alagamento. Monitoramentos e vistorias (Grupo B) são ações operacionais, e parte dos registros de 2020 e 2022 vem de varreduras em lote. A contagem por bairro mede atendimento, não incidência real de alagamentos.

## O que o notebook faz

1. **ETL:** lê os 5 CSVs da Defesa Civil (388.739 registros) e recupera as colunas deslocadas de 2020 e 2022 sem alterar os originais.
2. **Auditoria:** valores ausentes, ruído nos endereços, duplicatas (mantidas, com análise de sensibilidade) e dias com varredura em lote.
3. **Seleção temática**, em conjuntos separados: Grupo A (ocorrência de alagamento), Grupo B (monitoramento/vistoria), preventiva e complementar. A base candidata é A + B (1.230 registros).
4. **Sensibilidade:** o ranking de bairros em cinco formas de contar (unidade principal: bairro-dia).
5. **Chuva:** APAC (fonte principal), Spearman com defasagem de 0 a 3 dias e acumulado de 3 dias; INMET (estação A301) para cobertura e validação cruzada.
6. **K-Means por bairro** (K=4, com nomes atribuídos por regras sobre o perfil dos grupos).
7. **Mapas** por bairro, com o GeoJSON oficial.

## Principais números (execução de referência)

| Indicador | Valor |
|---|---|
| Registros nos 5 arquivos | 388.739 |
| Base candidata (Grupo A + B) | 1.230 (A: 233; B: 1.190) |
| Preventiva / complementar | 2.839 / 14 |
| Duplicatas exatas excedentes | 243 (só em 2020 e 2022) |
| Spearman, APAC, acumulado de 3 dias | 0,157 (associação fraca) |
| Validação INMET x APAC (2020-2021) | rho = 0,59 |
| Clusters (K-Means) | 4 |

Os resultados completos estão na pasta [`resultados/`](resultados/).

## Como reproduzir

1. Baixe os dados (seção abaixo) e coloque **todos os arquivos numa mesma pasta**, por exemplo `/content/dados` no Colab.
2. Abra o notebook pelo botão **Abrir no Colab** (ou em `notebook/`).
3. Na primeira célula, ajuste `PASTA_DADOS` para essa pasta.
4. Use *Ambiente de execução > Executar tudo*. As saídas vão para a pasta `saidas_cidade_resiliente`.

O notebook localiza os arquivos por padrão de nome:

| Arquivo | Padrão de nome esperado |
|---|---|
| Defesa Civil | termina em `atendimentos-AAAA.csv` (2020 a 2024) |
| APAC | página salva em HTML, com "Monitoramento" e "APAC" no nome |
| INMET | `INMET_NE_PE_A301_RECIFE_...CSV` |
| Bairros | nome contendo `bairros`, extensão `.geojson` |

Dependências: veja `requirements.txt`. No Colab, já vêm instaladas.

## Fontes dos dados

Os dados brutos **não** estão neste repositório (são grandes e pertencem às instituições). Datas de acesso conforme registro do grupo.

| Dado | Fonte | Acesso |
|---|---|---|
| Registros de atendimentos da Defesa Civil | [Portal de Dados Abertos do Recife](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil) | 01/12/2026 e 08/12/2026 |
| Chuva diária por posto | [APAC, Monitoramento Pluviométrico](http://old.apac.pe.gov.br/meteorologia/monitoramento-pluvio.php) | 08/12/2026 |
| Chuva horária, estação A301 (Recife) | [INMET, Dados Históricos](https://portal.inmet.gov.br/dadoshistoricos) | 08/12/2026 |
| Limites dos bairros | [Portal de Dados Abertos do Recife, Bairros do Recife (GeoJSON)](https://dados.recife.pe.gov.br/pt_BR/dataset/area-urbana/resource/5c67ce14-1799-40c4-a37c-9daa04d1761c) | 08/12/2026 |

Páginas de cada ano da Defesa Civil:
[2020](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/a2e18f69-9d10-4482-8f5f-04bc7bd2e8e7) ·
[2021](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/3362394d-0b60-4607-8f35-06421f7ce15b) ·
[2022](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/71967fab-750b-44a9-8a86-405a99eb576c) ·
[2023](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/0f276561-43c2-4233-a539-cbfdd1b38d16) ·
[2024](https://dados.recife.pe.gov.br/dataset/registro-de-atendimentos-da-defesa-civil/resource/bbd37e34-44f7-4c21-a906-e4a2f560a359)

Consulte a licença e as condições de uso na página de cada conjunto. Os limites de bairros seguem a licença ODbL, que exige atribuição à Prefeitura do Recife.

**Como a chuva da APAC foi obtida:** na página de monitoramento, visualização diária, período de 01/01/2020 a 31/12/2024, com dez postos selecionados. O botão de exportação não entregou arquivo; por isso a página foi salva como HTML e a tabela foi lida dele. Apenas três postos vieram com dados (Alto da Brasileira, Codecipe/Santo Amaro e Várzea); o posto Codecipe/Santo Amaro, com a série quase completa, é o principal.

**Cobertura do INMET:** a estação A301 tem chuva em 2020 e até 11/11/2021. Em 2022 e 2023 a coluna de precipitação está vazia, e não há arquivo do Recife em 2024. Por isso o INMET foi usado só para validar a APAC.

## Limitações

- Registros de atendimento, não eventos confirmados de alagamento.
- 2020 e 2022 concentram varreduras em lote (por exemplo, 203 registros em 07/02/2020), então a contagem bruta por bairro é enviesada.
- A chuva vem de um único posto da APAC para toda a cidade, e a chuva no Recife varia entre bairros. A APAC avisa que os dados são transmitidos automaticamente e podem ter erros.
- Associação fraca entre chuva e registros; os agrupamentos são exploratórios e pouco estáveis (concordância de 0,41 entre o agrupamento completo e o feito só com o Grupo A).
- Quatro nomes de bairro da Defesa Civil não existem no mapa oficial. "Ibura de Baixo" foi tratado como Ibura, por decisão do grupo, e o nome original é preservado na coluna `Bairro_original`.

## Estrutura

```
notebook/    Cidade_Resiliente_Colab_Unico.ipynb
resultados/  figuras (PNG) e tabelas (CSV) geradas pelo notebook
requirements.txt
LICENSE
```

## Autores

Alysson Gomes dos Rez, Breno Felipe Lopes Lorenzo, Natthan Gonçalves de Andrade, Matheus Peixoto Langone do Nascimento, Sabrina Araújo de Lemos e Vitor Hugo da Silva.

Disciplina: Big Data. Curso: Sistemas de Informação, Uninassau, Olinda, 2026. Professor: Me. Cloves Rocha.

## Licença

Código sob licença MIT (arquivo `LICENSE`). Os dados de origem seguem as licenças de suas respectivas fontes.
