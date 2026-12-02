# IA Friend For You

Programa desktop (Windows 10/11) da **H. Artificial Systems**: um companheiro de IA para Minecraft que roda na sua máquina, com memória local e permissões explícitas.

Este repositório distribui **apenas os binários oficiais**. O código-fonte é proprietário.

## Baixar

- [Última versão](https://github.com/h-artificial-systems/ia-friend-for-you/releases/latest)
- Baixe `IA-Friend-For-You-setup.zip`, extraia e execute `IA Friend For You_0.1.0_x64-setup.exe`.
- Instalação **por usuário** (sem administrador / sem UAC).

**SHA-256 do instalador (v0.1.0):** `A095BFF41C58AC51897AAE110185239851F52DB60F63AEAC967CBD0460D99C21`

## O que ele faz

- Companheiro único no Minecraft (Forge 1.20.1 / NeoForge 1.21.1), instalado pelo próprio programa em **Oficina / Mod**.
- Conversa por voz/texto, lembra do jogador e reage ao mundo **somente com as permissões que você concede**.
- O básico funciona offline; os recursos de IA usam o provedor que você configurar (ou um modelo local).

## Privacidade e consentimento

- Nada é enviado sem consentimento explícito nas configurações.
- Telemetria e treino são **opt-in**, com kill switch e escopo definido (sem senhas e sem o chat de outros jogadores).
- Detalhes: [Política de Privacidade](https://ia-friend-for-you.web.app/privacidade.html).

## Requisitos

- Windows 10/11 (x64) com WebView2.
- Java 21 para a oficina de mods (o programa baixa sob demanda).
- Minecraft Java 1.20.1 (Forge) ou 1.21.1 (NeoForge).

## Desinstalação

- Configurações do Windows -> Aplicativos -> IA Friend For You -> Desinstalar.
- Seus dados ficam em `Documentos\IA Friend For You` e podem ser apagados manualmente.

## Segurança

Este é um projeto **consentido**: o programa só atua na sua própria instalação do Minecraft, dentro das permissões concedidas, e possui um modo sério que desliga as brincadeiras. Ele **não** é malware, não coleta dados de terceiros e não age em servidores de outras pessoas sem permissão.

Para relatar problemas de segurança, veja [SECURITY.md](SECURITY.md) ou escreva para `h.artificialsystems.suporte@gmail.com`.

## Links

- Site: https://ia-friend-for-you.web.app
- YouTube: https://www.youtube.com/@H.ArtificialSystems
- Modrinth: https://modrinth.com/mod/ia-friend-for-you
- CurseForge: https://www.curseforge.com/minecraft/mc-mods/ia-friend-for-you
