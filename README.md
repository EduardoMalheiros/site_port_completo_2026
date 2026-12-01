# Portal da Vaquejada

Portal informativo responsivo sobre a história, a cultura, as competições e os resultados documentados da vaquejada brasileira.

## Executar localmente

As páginas carregam arquivos JSON por `fetch`, então não funcionam corretamente ao abrir `index.html` diretamente com `file://`. Na pasta do projeto, inicie um servidor estático:

```powershell
py -m http.server 8000
```

Se o comando `py` não estiver disponível, use:

```powershell
python -m http.server 8000
```

Abra `http://localhost:8000` no navegador. Não há dependências de build ou backend. Para encerrar o servidor, use `Ctrl+C` no terminal.

## Páginas

- `index.html`: apresentação e destaque para a próxima etapa anunciada.
- `historia.html`: contexto histórico, transformação esportiva e legislação.
- `competicoes.html`: datas, locais, premiações anunciadas, resultados em destaque e filtros por temporada/competição.
- `ranking.html`: captura histórica ABVAQ e atualização de lideranças do CNV por categoria.
- `atualizacoes.html`: últimas atualizações editoriais e atalhos para fontes, notícias e transmissões.
- `campeoes.html`: perfis de conquistas documentadas, sem ranking histórico inventado.
- `cavalos.html`: registros documentados, finalistas da Copa Filhos das Lendas e atalhos para rankings do CNV por categoria.
- `fontes.html`: referências, datas, limites documentais e critérios editoriais.

## Dados e transparência

Os arquivos `data/*.json` estruturam rankings, competições, perfis e referências. A captura do Ranking Nacional ABVAQ foi consultada em 18/11/2026 às 15:06:32. As lideranças CNV e a lista de finalistas do Portal foram verificadas em publicações oficiais consultadas em 25/11/2026. Os resumos são snapshots editoriais; a página `atualizacoes.html` aponta para as fontes que mantêm os dados atuais, pois este site estático não tem API nem sincronização automática.

Não há ranking nacional unificado entre os diferentes circuitos. Campos de biografia, pontuação, linhagem, raça, registro ou fotografia que não foram confirmados ficam indisponíveis ou são omitidos. Fotografias de competidores e cavalos não foram copiadas quando não foi encontrada licença explícita; imagens de contexto são do Unsplash e não identificam pessoas ou animais.

## Tecnologias

HTML5 semântico, CSS3 responsivo e JavaScript sem dependências.
