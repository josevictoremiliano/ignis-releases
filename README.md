<div align="center">

<img src="assets/icon.png" width="96" height="96" alt="Logo do Ignis">

# Ignis

**Launcher de Minecraft para Windows 11, com cara de app nativo do sistema.**

Instâncias com Fabric, Quilt, Forge e NeoForge, mods e modpacks do CurseForge e do Modrinth,
tudo instalado com as dependências certas e sem mexer em pasta nenhuma.

[![Última versão](https://img.shields.io/github/v/release/josevictoremiliano/ignis-releases?label=vers%C3%A3o&color=ff7a6b)](https://github.com/josevictoremiliano/ignis-releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/josevictoremiliano/ignis-releases/total?label=downloads&color=ff7a6b)](https://github.com/josevictoremiliano/ignis-releases/releases)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4)

[Baixar](https://github.com/josevictoremiliano/ignis-releases/releases/latest) ·
[Novidades](https://github.com/josevictoremiliano/ignis-releases/releases) ·
[Problemas e sugestões](https://github.com/josevictoremiliano/ignis-releases/issues)

</div>

---

## O que é

O Ignis é um launcher de Minecraft: Java Edition feito para parecer parte do Windows 11, com
efeito Mica, controles do Fluent e tema escuro.

- **Instâncias separadas.** Cada uma com a sua versão do Minecraft e o seu mod loader:
  Fabric, Quilt, Forge ou NeoForge. Mundos, mods e configurações não se misturam.
- **CurseForge e Modrinth no mesmo lugar.** Busque mods, resource packs, shaders e modpacks nas
  duas fontes. Só aparece o que é compatível com a instância, e as dependências vêm junto.
- **Adicionar conteúdo do jeito certo.** Na instância, a busca já vem travada na versão do jogo e
  no loader, com categorias, ordenação e canal de lançamento (estável, beta ou alfa).
- **Atualizações com um clique.** O Ignis mostra o que tem versão nova e atualiza um item ou tudo
  de uma vez. Reconhece até mods instalados pela outra fonte.
- **Traga suas instâncias.** Importa as instâncias do app do CurseForge, com mods, configurações e
  tempo de jogo, e exporta modpacks em `.mrpack` (Modrinth) ou `.zip` (CurseForge).
- **Java automático.** Baixa o Java certo para cada versão do Minecraft, direto da Mojang.
- **Sempre atualizado.** O próprio Ignis avisa quando sai uma versão nova e se atualiza sozinho.

## Instalação

1. Baixe o `Ignis_x.y.z_x64-setup.exe` na [página de releases](https://github.com/josevictoremiliano/ignis-releases/releases/latest).
2. Rode o instalador e siga os passos.

O instalador ainda não tem assinatura digital, então o Windows pode mostrar o aviso do SmartScreen
("O Windows protegeu o computador"). Em *Mais informações › Executar assim mesmo* a instalação
continua.

Requisitos: Windows 10 ou 11 (x64) com o WebView2, que já vem no Windows 11. O efeito Mica só
aparece no Windows 11; no 10 o fundo é sólido.

## Primeiros passos

1. Em **Contas**, adicione uma conta com o seu nickname.
2. Em **Nova instância**, escolha a versão do Minecraft e o mod loader, ou importe uma instância
   do app do CurseForge.
3. Ou vá em **Explorar › Modpacks** e instale um modpack pronto: ele cria a instância sozinho.
4. Clique em **Jogar**. Na primeira vez, o Ignis baixa o jogo e o Java.

Para colocar mods numa instância, abra-a e use **Adicionar conteúdo**.

## Contas

Por enquanto o Ignis usa **contas offline**: só um nickname, sem login. Elas funcionam em
singleplayer, em LAN e em servidores com `online-mode=false`. Servidores que exigem conta original
ainda não são suportados; o login com a conta Microsoft está nos planos.

Se o nickname for de uma conta original, o Ignis mostra a skin dela na lista de contas. Dentro do
jogo, contas offline usam a skin padrão.

## Mods que exigem download pelo site

Alguns autores do CurseForge não permitem que launchers baixem seus arquivos. Nesses casos o Ignis
não contorna a regra: ele abre a página de download no seu navegador, vigia a pasta Downloads e,
quando o arquivo chega, confere e coloca na instância certa.

## Privacidade

O Ignis não tem telemetria e não envia dados seus para nenhum servidor próprio. Ele só se conecta a:

| Serviço | Para quê |
|---|---|
| Mojang / Microsoft | arquivos do jogo, Java e a skin pública do nickname |
| Modrinth e CurseForge | buscar e baixar mods, resource packs, shaders e modpacks |
| Fabric, Quilt, Forge e NeoForge | instalar o mod loader |
| GitHub | ver se há versão nova do Ignis |

Contas, configurações e instâncias ficam no seu computador, em `%APPDATA%\Ignis`.

## Sobre este repositório

Este repositório guarda só os instaladores e as notas de cada versão. O código-fonte do Ignis é
privado. Encontrou um problema ou tem uma ideia? Abra uma
[issue](https://github.com/josevictoremiliano/ignis-releases/issues).

## Avisos

O Ignis não é afiliado à Mojang, à Microsoft, ao CurseForge nem ao Modrinth. Minecraft é marca da
Mojang Studios / Microsoft. Mods e modpacks são baixados direto das fontes oficiais; o Ignis não
hospeda arquivos de terceiros.
