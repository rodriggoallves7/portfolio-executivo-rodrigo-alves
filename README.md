# Portfólio Executivo de Rodrigo Alves

Site estático em HTML e CSS, preparado para GitHub Pages, com duas frentes:

- `index.html`: landing page executiva para recrutadores e networking.
- `curriculo.html`: currículo em formato web, pronto para exportação em PDF.

## Como publicar no GitHub Pages

1. Suba estes arquivos para um repositório público novo.
2. No GitHub, abra `Settings > Pages`.
3. Em `Build and deployment`, selecione `Deploy from a branch`.
4. Escolha a branch `main` e a pasta `/root`.
5. Salve. O GitHub vai publicar a página em alguns minutos.

## Como gerar o PDF do currículo

1. Abra `curriculo.html` no navegador.
2. Clique em `Salvar em PDF`.
3. No diálogo de impressão, mantenha o tamanho A4.

## Personalização recomendada

- Troque `assets/profile-placeholder.svg` por sua foto executiva mantendo o mesmo nome, ou ajuste o caminho em `index.html`.
- Acrescente seus links oficiais de LinkedIn e GitHub quando quiser.
- Atualize os textos de resultados e novas experiências diretamente em `index.html` e `curriculo.html`.
- Se quiser adicionar uma seção de experiências por empresa e período, use `curriculo.html` como base.

## Estrutura

```text
.
|-- assets/
|   `-- profile-placeholder.svg
|-- curriculo.html
|-- index.html
|-- print.css
|-- styles.css
`-- README.md
```
