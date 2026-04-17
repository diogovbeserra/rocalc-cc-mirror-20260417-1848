# rocalc.cc mirror

Snapshot estatico do site `https://www.rocalc.cc/`, capturado em `2026-04-17`.

Arquivos incluidos:

- app estatico principal
- assets em `assets/demo/data`
- estatisticas espelhadas em `api/stats`

Comando principal usado para a captura:

```powershell
wget.exe --mirror --page-requisites --convert-links --adjust-extension --span-hosts --domains rocalc.cc,www.rocalc.cc --no-parent -e robots=off --restrict-file-names=windows --directory-prefix='rocalc-cc-mirror' 'https://www.rocalc.cc/'
```

Observacao: este repositorio eh um snapshot/publicacao de espelho. Direitos e permissoes sobre o conteudo original permanecem com os respectivos titulares.
