# Claudio: instaladores

Este repositório publica os instaladores do [Claudio](https://claudio-mu.vercel.app) para Windows e os arquivos que o atualizador do app lê. O código-fonte não fica aqui.

## Baixar

Baixe a versão mais recente em [Releases](https://github.com/ricardo-souza-dev/claudio-releases/releases/latest) ou pelo [site](https://claudio-mu.vercel.app).

Cada release traz:

| Arquivo | Uso |
| --- | --- |
| `Claudio-Setup-<versão>-x64.exe` | Instalador para Windows x64 |
| `Claudio-Setup-<versão>-x64.exe.blockmap` | Download diferencial nas atualizações |
| `latest.yml` | Versão, nome e hash SHA-512 do instalador, lidos pelo atualizador |

Os arquivos "Source code" que o GitHub anexa a cada release contêm só este README.