# RVC — binários públicos

Este repositório existe apenas para distribuir os binários do **RVC
(Reparador de Vídeo Corrompido)**. O código-fonte permanece no repositório
privado `TheCartada/rvc`.

- Aplicativo web: https://rvc.thecartada.com.br
- Releases: https://github.com/TheCartada/.rvc-assets/releases

## Conteúdo de cada release

| Arquivo | Plataforma | Conteúdo |
| --- | --- | --- |
| `rvc-linux-amd64.tar.gz` | Linux x86_64 | `rvc`, `rvc-window`, `librvcdecode.so` |
| `rvc-windows-amd64.zip` | Windows x86_64 | `rvc.exe`, `rvc-window.exe`, `rvcdecode.dll` |
| `checksums.txt` | — | SHA-256 dos pacotes |

O `rvc-window` precisa do `librvcdecode.so`/`rvcdecode.dll` no mesmo diretório
para a pré-visualização. No Linux, também requer `libX11` e drivers OpenGL.

## Publicação

Feita pelo workflow `.github/workflows/release.yml` do repositório privado,
que compila as duas plataformas e publica aqui usando o secret `ASSETS_TOKEN`.
