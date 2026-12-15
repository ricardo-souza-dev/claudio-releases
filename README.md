# Claudio

Uma só conversa, memória e caixa de ferramentas para qualquer modelo de IA.

O Claudio é um projeto independente, sem vínculo com a Anthropic nem com os outros fornecedores que ele conecta. Este repositório publica os instaladores para Windows e os arquivos que o atualizador do app lê. O código-fonte não fica aqui.

- **Site:** [claudio-mu.vercel.app](https://claudio-mu.vercel.app)
- **Baixar:** [última versão](https://github.com/ricardo-souza-dev/claudio-releases/releases/latest)
- **Relatar um problema:** [Issues](https://github.com/ricardo-souza-dev/claudio-releases/issues)

> O Claudio está em versão de testes. Leia [Limitações atuais](#limitações-atuais) antes de usar em trabalho importante.

## O que é

Em ferramentas como o Codex e o Claude Code, a conversa fica presa a um fornecedor. No Claudio, ela é sua: comece com um modelo, passe para outro no meio do trabalho, e o novo modelo continua de onde o anterior parou, com o mesmo histórico, as mesmas instruções e as mesmas ferramentas.

| | |
|---|---|
| **Uma conversa** | Todo modelo lê e continua o mesmo histórico, inclusive as chamadas de ferramenta feitas por outro fornecedor. |
| **Um projeto** | Toda conversa parte de uma pasta no seu computador. Branch, endereço do repositório, nomes dos arquivos dos dois primeiros níveis e README chegam iguais a todos os modelos. |
| **Uma memória** | A memória global e os arquivos `AGENTS.md`, `CLAUDE.md`, `GEMINI.md` e `.cursorrules` chegam iguais a todos. |
| **Uma caixa de ferramentas** | Arquivos, comandos e servidores MCP ficam disponíveis para qualquer modelo que aceite ferramentas, mesmo sem suporte próprio a MCP. |

## Instalar

1. Baixe `Claudio-Setup-<versão>-x64.exe` na [última versão](https://github.com/ricardo-souza-dev/claudio-releases/releases/latest). Requer Windows 10 ou superior, x64. macOS e Linux ainda não estão disponíveis.
2. Execute o instalador. Ele instala só para o seu usuário e não precisa de Node.js.
3. O instalador **não tem assinatura de código**. O Windows pode mostrar um aviso de editor desconhecido. Confira se baixou deste repositório antes de continuar e não desative a proteção do sistema.

## Primeiros passos

1. Abra o Claudio e escolha a pasta do projeto. Git é opcional.
2. Em **Ajustes → Provedores**, cole uma chave de API. A lista de modelos vem da API de cada provedor. Ollama e LM Studio são detectados sozinhos se estiverem rodando.
3. Escolha um modelo, ou deixe em **Automático** para o Claudio decidir a cada mensagem.

Atalhos: `Ctrl+K` troca de modelo, `Ctrl+N` abre uma conversa nova, `Enter` envia e `Shift+Enter` quebra a linha.

O Claudio usa chaves de API, cobradas pelo fornecedor e à parte de assinaturas como ChatGPT Plus ou Claude Max.

## Provedores

Prontos para usar: Anthropic, OpenAI, Google Gemini, xAI, DeepSeek, Mistral, Groq, Together AI, OpenRouter, NVIDIA, Ollama e LM Studio. Qualquer outro serviço que fale um destes protocolos pode ser adicionado em **Ajustes**: Anthropic Messages, OpenAI Responses, compatível com OpenAI ou Gemini.

## Enquanto o modelo trabalha

- **Modelo:** o seletor recomenda um modelo e mostra custo, força e tempo aproximados de cada um. O tempo é medido nas suas próprias respostas.
- **Anexos:** clique no clipe, arraste ou cole um print na caixa de mensagem. Imagens, PDFs e arquivos de texto ficam disponíveis para qualquer modelo que continuar a conversa.
- **Força:** de Baixa a Máxima, nos modelos que aceitam esse ajuste.
- **Medidor de contexto:** mostra quanto do limite já foi usado, os tokens e o custo estimado. Limites e preços vêm do [models.dev](https://models.dev) e podem variar.
- **Verificação do projeto:** o escudo ao lado de **Projeto** define um comando, como `npm run typecheck`, que roda quando o agente termina de editar. Se falhar, a saída volta para o modelo corrigir, até 2 vezes por execução.

### Modos de permissão

O menu **Modo**, abaixo da mensagem, oferece:

- **Automático:** aceita leituras e edições comuns, mas confirma comandos e ferramentas externas.
- **Manual:** pergunta antes de alterar arquivos, executar comandos ou usar ferramentas externas.
- **Aceitar edições:** aceita edições comuns; comandos e ferramentas externas ainda pedem confirmação.
- **Plano:** investiga só com leitura e apresenta um plano. **Aprovar e executar** libera as edições daquela execução.
- **Ignorar permissões:** dispensa as confirmações comuns, inclusive de comandos. Exige um aviso de ativação.

Arquivos sensíveis, como `.env`, pedem confirmação em todos os modos.

## Git, terminal e ferramentas

- **Git:** o painel à direita reúne alterações com diff, commit, branches, fetch, pull e push, sem forçar nada. O botão de IA escreve a mensagem de commit para você revisar. Para PRs, instale o [GitHub CLI](https://cli.github.com).
- **Terminal:** o botão **Terminal** abre PowerShell na pasta do projeto, com várias abas. Ele é operado por você, separado das ferramentas do agente.
- **Skills:** pastas com um `SKILL.md` no formato [Agent Skills](https://agentskills.io/specification). O Claudio lê as do Claude Code e do Codex (`~/.claude/skills` e `~/.agents/skills`), as do projeto e as que você cria em **Ajustes → Plugins**. Digite `/` no começo da mensagem para escolher uma.
- **MCP e navegador:** em **Ajustes → Plugins → Adicionar → Servidor MCP** há atalhos para o Chrome. Use com cuidado: uma página pode tentar dar ordens ao modelo.

## Atualizações

O app verifica novas versões 20 segundos depois de abrir e a cada seis horas. Também há **Ajustes → Geral → Atualizações** e o cartão da versão no rodapé da barra lateral. Baixar e reiniciar dependem de você. A instalação é recusada enquanto um agente estiver trabalhando. Conversas e configurações ficam fora da pasta do programa, mas mantenha cópias de segurança antes de atualizar uma versão de testes.

Cada release traz:

| Arquivo | Uso |
| --- | --- |
| `Claudio-Setup-<versão>-x64.exe` | Instalador para Windows x64 |
| `Claudio-Setup-<versão>-x64.exe.blockmap` | Download diferencial nas atualizações |
| `latest.yml` | Versão, nome e hash SHA-512 do instalador, lidos pelo atualizador |

Os arquivos "Source code" que o GitHub anexa a cada release contêm só este README.

## Seus dados e segurança

- Conversas e configurações ficam no seu computador. Ao conversar, o histórico e os dados necessários vão para o provedor que você escolher. Ferramentas MCP também podem se conectar a serviços externos.
- As chaves ficam criptografadas pelo sistema operacional e nunca chegam à interface.
- As ferramentas de arquivo só alcançam a pasta do projeto. O contexto enviado aos modelos traz nomes de arquivos e o README, nunca o conteúdo do código.
- Comandos não recebem as chaves de API do app.
- **Não há sandbox:** um comando aprovado roda com as suas permissões. Leia antes de permitir. Desfazer cobre os arquivos que o agente gravou ou editou, não o que um comando mudou. Use Git e backups.

## Limitações atuais

- Só modelos de texto: geração de imagem, áudio e vídeo ainda não entram.
- Conversas longas só são compactadas quando você pede, pelo medidor de contexto.
- Imagens devolvidas por ferramentas MCP são omitidas, inclusive capturas de tela do navegador.
- MCP remoto funciona com cabeçalhos fixos. OAuth ainda não é suportado.
- Só Windows x64, com instalador sem assinatura. A atualização entre versões instaladas ainda está em validação.

## Relatar um problema

Abra uma [issue](https://github.com/ricardo-souza-dev/claudio-releases/issues) com a versão do Claudio (no rodapé da barra lateral), o que você fez e o que aconteceu. Não cole chaves de API, conteúdo de `.env` nem dados sensíveis das suas conversas: as issues são públicas.
