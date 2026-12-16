# IA Friend For You — Beta 0.1.0

> **Beta aberto (16/12/2026).** Programa desktop (Windows 10/11) da **H. Artificial Systems**: um companheiro de IA para Minecraft que roda na sua máquina, com memória local, permissões explícitas e um **modo assistente (sério)** que corta todo o terror.

Este repositório distribui **apenas os binários oficiais** (instalador, mod de Minecraft e extensão). O código-fonte é proprietário.

## Baixar (beta 0.1.0)

- [Release v0.1.0](https://github.com/h-artificial-systems/ia-friend-for-you/releases/tag/v0.1.0)
- **Programa (Windows x64):** baixe `IA-Friend-For-You-setup.zip`, extraia e execute `IA Friend For You_0.1.0_x64-setup.exe`. Instalação **por usuário** (sem administrador / sem UAC).

| Asset | Tamanho | SHA-256 |
| --- | --- | --- |
| `IA-Friend-For-You-setup.zip` | 4.767.157 B | `A86BCF673070A195CEE1D27D41A3800EDAFA2EEF5EE98ED4CCC298C1BC08D01E` |
| `ia-friend-for-you-1.0.0.jar` (Forge 1.20.1) | 291.492 B | `835DA7738A231126B08AEE4CD22E6E2D92F2DCD7F8B77EB266B54556F10616F1` |
| `ia-friend-for-you-0.1.0.jar` (NeoForge 1.21.1) | 289.036 B | `531616645382BEBF84E7EBB56480862588465F91C3802AEB381F7E52D560BDE5` |
| `ia-friend-for-you-extension-0.1.0.zip` | 54.001 B | `47A60994D10697F27C2ED5887662BDCB6905F03558FEFD58A389601AA03D069B` |

SHA-256 do instalador (`IA Friend For You_0.1.0_x64-setup.exe`): `B28638A5129C4BF07B0764609712DC3BF74411497C8C6B5C57A6D425AD7FB11A`.

## O que ele faz

- **Companheiro no Minecraft** (Forge 1.20.1 / NeoForge 1.21.1), instalado pelo próprio programa em **Oficina / Mod**. Ao instalar ou baixar o `.jar`, o programa pergunta se você quer ligar o **modo pet** e deixar ele **conhecer os mods instalados**.
- **Modo pet:** fome, energia e sono caem com o tempo (inclusive com o app fechado). As barras aparecem **abaixo do rosto na tela principal** e numa tela de **Status** dentro do mod (botão `Status` na conversa, com barras e ícones).
- **Terror que escala com rancor** e o **Livro de Convivência** (regras viram lei no jogo: não comer, não usar cheats). O **modo assistente (sério)** corta tudo: sustos, sentimentos, rostinhos e humor — no app, no Minecraft e na extensão.
- **Extensão do Chrome:** orbe/painel flutuante em qualquer site, ações guiadas com confirmação e proteção para páginas sensíveis (banco, governo, e-mail, pagamento) e campos de senha/cartão.
- **Voz, memória e perfil por jogador:** conversa por voz/texto, lembra do jogador e reage ao mundo **somente com as permissões que você concede**.
- **BYOK:** o básico funciona offline; os recursos de IA usam o provedor que você configurar (ou um modelo local).

## Privacidade e consentimento

- Nada é enviado sem consentimento explícito nas configurações.
- Telemetria e treino são **opt-in**, com kill switch e escopo definido (sem senhas e sem o chat de outros jogadores).
- A extensão não envia conteúdo de páginas sensíveis e não preenche senha, e-mail, telefone ou cartão.
- Detalhes: [Política de Privacidade](https://ia-friend-for-you.web.app/privacidade.html).

## Requisitos

- Windows 10/11 (x64) com WebView2.
- Java 21 para a oficina de mods (o programa baixa sob demanda).
- Minecraft Java 1.20.1 (Forge) ou 1.21.1 (NeoForge).

## Desinstalação

- Configurações do Windows → Aplicativos → IA Friend For You → Desinstalar.
- Seus dados ficam em `Documentos\IA Friend For You` e podem ser apagados manualmente.

## Segurança

Este é um projeto **consentido**: o programa só atua na sua própria instalação do Minecraft, dentro das permissões concedidas, e possui um modo sério que desliga as brincadeiras. Ele **não** é malware, não coleta dados de terceiros e não age em servidores de outras pessoas sem permissão.

Riscos conhecidos do beta (documentados): a ponte local WebSocket é protegida por Origin (sites remotos são barrados), o plano pago funciona offline por até 7 dias (Founder 30 dias) vinculado ao `device_id`, e o instalador ainda não tem assinatura Authenticode. Para relatar problemas de segurança, veja [SECURITY.md](SECURITY.md) ou escreva para `h.artificialsystems.suporte@gmail.com`.

## Links

- Site: https://ia-friend-for-you.web.app
- Preços: https://ia-friend-for-you.web.app/precos.html
- Diário de desenvolvimento: https://ia-friend-for-you.web.app/artigos/diario-de-desenvolvimento.html
- YouTube: https://www.youtube.com/@H.ArtificialSystems
