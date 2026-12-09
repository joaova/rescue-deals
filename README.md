# Rescue Deals · IHC

Projeto da disciplina de Interação Humano-Computador voltado à redução do desperdício de alimentos próximos da validade, permitindo que lojas publiquem ofertas de itens identificados com preço, data de validade, horário de retirada e informações de alergênicos visíveis para o cliente.

**Integrantes:** Giovani Lorenzo Moraga Susin, Gabriel Vicente Pulz Volker e João Villanova do Amaral.

## Links do projeto

- [Design no Figma](https://www.figma.com/design/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=0-1)
- [Protótipo interativo no Figma](https://www.figma.com/proto/1eLjbWu4SAJav2RtQatyvl/Rescue-Deals-%C2%B7-IHC?node-id=0-1)
- [Notebook no Google Colab (`sprint_3.ipynb`)](https://colab.research.google.com/drive/1LMpIdR1oAcpaoyuURQAkLmX3-GYtwet6)
- Preview do Maze:
- Cliente: https://app.maze.co/maze-preview/mazes/32502695
- Lojista: https://app.maze.co/maze-preview/mazes/32441304

## Estrutura do repositório

- `LOG_RESCUE_DEALS.md` — Registro cronológico das decisões de design, redesigns no Figma e análises da avaliação somativa.
- `sprint_3.ipynb` — Notebook com a caracterização das amostras e as cinco análises da Sprint 3 (espelho sincronizado do Colab).
- `apresentacao_final.pptx.pdf` e `Prototipo_depois.jpg` — Materiais de apresentação e registro visual do protótipo.
- `output/sprint2/` — Apresentação da Sprint 2 (`apresentacao_final — Sprint 2.pptx`).
- `output/sprint3/` — Figuras exportadas da avaliação somativa em `perfil/` (5 gráficos) e `analises/` (6 gráficos das análises 1–5).
- `sprint 3/` — Dados brutos do Maze (`cliente_responses.csv` e `lojista_responses.csv`), relatórios completos em PDF (`cliente_report.pdf` e `lojista_report.pdf`) e enunciado da entrega (`instructions_sprint3.txt`).

## Reprodutibilidade do notebook

O notebook `sprint_3.ipynb` lê diretamente `sprint 3/cliente_responses.csv` e `sprint 3/lojista_responses.csv` a partir da raiz do repositório e grava as figuras em `output/sprint3/`. Quando executado isoladamente no Google Colab sem os CSVs anexados, utiliza os snapshots agregados incorporados em cada seção.
