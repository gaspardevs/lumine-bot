<div align="center">

<img width="1500" height="600" alt="menu" src="https://github.com/user-attachments/assets/b4f2f0f0-5a32-4577-acfa-a51a2361a469" />




# 🌸 Lumine-Bot

**Bot para WhatsApp com administração de grupos, downloads, figurinhas, jogos e chamadas.**

![Versão](https://img.shields.io/badge/vers%C3%A3o-1.0.0-ff69b4)
![Node.js](https://img.shields.io/badge/Node.js-JavaScript-339933)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)
![Licença](https://img.shields.io/badge/licen%C3%A7a-sem%20venda-blue)

Criado por **gasparmodz**

</div>

[Sobre](#sobre) · [Recursos](#recursos) · [Requisitos](#requisitos) · [Instalação](#instalação) · [Configuração](#configuração) · [Comandos](#proteção-do-privado) · [Estrutura](#estrutura-do-projeto) · [Contribuições](#contribuições)

---

## Sobre

O Lumine-Bot é um bot para WhatsApp feito em Node.js. Ele organiza os comandos em menus, ajuda na administração de grupos e permite ao dono controlar quem pode falar no privado.

**Destaques**

- Moderação e administração de grupos.
- Boas-vindas e despedidas personalizadas, inclusive com GIF.
- Menus configuráveis para membros, administradores e dono.
- Downloads de mídia e criação de figurinhas.
- Chamadas de áudio e vídeo (experimental).
- Atualização pelo GitHub com `updatebot`.

| Informação | Detalhe |
|---|---|
| Nome | Lumine-Bot |
| Versão | 1.0.0 |
| Criador | gasparmodz |
| Linguagem | JavaScript (Node.js) |

## Recursos

| Área | Comandos |
|---|---|
| Menus | `menu` `menumembro` `menuadm` `menudono` `menudown` `menugame` `menunoticias` |
| Administração | `ban` `adv` `rmvadv` `mute` `desmute` `opengp` `closegp` |
| Proteção de grupo | `antilink` `antilinkgp` `antibot` `antifoto` `antivideo` `antiaudio` |
| Downloads | `play` `mp3` `mp4` `tiktok` `instagram` `facebook` `kwai` `pintimg` |
| Jogos | `quiz` `akinator` |
| Notícias | `g1` `uol` `estadao` `jovempan` `poder360` |
| Membros | `perfil` `rankmsg` `rankativo` `sugestao` `relatarbug` |

Exemplo, com o prefixo `#`: `#menu`

## Requisitos

- Node.js 18 ou superior
- Git e acesso ao GitHub, para a atualização automática
- FFmpeg, para mídia, figurinhas e boas-vindas animadas
- Uma conta do WhatsApp

## Instalação

A instalação pública ainda não está disponível. O projeto está em preparação para migrar de biblioteca.

## Configuração

As configurações ficam em `database/config/settings.json`:

| Campo | Para que serve |
|---|---|
| `prefix` | Prefixo dos comandos |
| `nomebot` | Nome exibido pelo bot |
| `numerodono` e `dono` | Identificação do dono |
| `numerobot` | Número da conta conectada |
| `chanell` e `grupo` | Links do canal e do grupo |

Algumas funções opcionais também pedem credenciais de API.

> **Segurança:** nunca publique credenciais, tokens, códigos de pareamento, números de telefone ou arquivos de sessão.

## Boas-vindas e despedidas

Usados por administradores, dentro do grupo. Cada grupo tem a própria configuração.

| Comando | Função |
|---|---|
| `bv on/off` | Ativa ou desativa as boas-vindas |
| `msgbv <mensagem>` | Define a mensagem de entrada |
| `bvlogo1 on/off` | Boas-vindas animadas (requer `bv` ativo) |
| `saida on/off` | Ativa ou desativa a despedida |
| `msgsaida <mensagem>` | Define a mensagem de saída |

## Chamadas (experimental)

Exclusivas do dono. Dependem da versão da biblioteca e do FFmpeg.

| Comando | Função |
|---|---|
| `entrarcall <link>` | Entra em uma chamada pelo link |
| `call gp` | Inicia chamada no grupo atual |
| `call priv\|<numero>` | Inicia chamada privada |
| `calllink audio/video` | Cria um link de chamada |
| `playcall <nome ou URL>` | Reproduz áudio na chamada |
| `videocall <nome ou URL>` | Envia vídeo na chamada |
| `statuscall` | Mostra o estado da chamada |
| `encerrarcall` | Encerra a chamada |

## Atualização

O dono pode usar `updatebot` para buscar a versão mais recente. Ele usa `git pull --ff-only`, não atualiza se houver alterações locais em arquivos rastreados, instala dependências quando elas mudam e reinicia o bot.

## Proteção do privado

| Comando | Comportamento |
|---|---|
| `antipv` | Avisa uma vez e depois ignora |
| `antipv1` | Avisa a cada mensagem |
| `antipv2` | Avisa e bloqueia |
| `anticallpv` | Recusa chamadas no privado e bloqueia quem insistir |

Use `on` ou `off`, por exemplo: `#antipv on`.

## Estrutura do projeto

```text
scr/lumine.js         Entrada principal e roteamento
scr/connect.js        Conexão e reconexão
scr/runtime.js        Caminhos e configurações
scr/sistema/          Comandos e recursos
database/config/      Configurações e estados dos grupos
database/menus/       Textos e estilos dos menus
database/reacao.json  Reações dos comandos
test/                 Testes automatizados
session/              Sessão do WhatsApp (não publicar)
```

## Contribuições

Antes de contribuir, rode `npm run check` e `npm test` em um ambiente já preparado. Não inclua credenciais, dados pessoais ou arquivos de sessão nos commits.

## Aviso

Projeto independente, sem vínculo com o WhatsApp ou a Meta. O uso de bots pode levar à restrição do número.

## Licença

Você pode usar, modificar e distribuir, mas não vender. Veja [LICENSE](license).
