# Instalar o Prismio numa TV (guia para agentes)

Este guia é para um agente de terminal (Claude Code ou outro) ajudar uma pessoa a instalar o Prismio na TV dela, pela rede de casa. **Ainda não foi testado numa TV de verdade:** diga isso à pessoa antes de começar.

## Regras

- Responda no idioma da pessoa.
- **Senhas nunca vão para o chat:** a passphrase da LG, a conta Samsung e a conta LG são digitadas pela própria pessoa, no terminal dela, no navegador ou na TV.
- Peça um sim antes de baixar ou instalar qualquer coisa no computador, dizendo o que é, de onde vem e o tamanho.
- Baixe o Prismio só de `https://github.com/ajotanc/Prismio-releases/releases/latest`.
- Se um passo falhar, mostre a mensagem exata. Não tente contornar a segurança da TV, não faça root nem mude outros ajustes dela.

## Antes de começar

1. Pergunte a marca e o ano da TV. Precisa ser **de 2020 em diante** (Samsung com Tizen 5.5+ ou LG com webOS 5+). Mais antiga não roda; TV com Android ou Google TV usa o APK, não este guia.
2. TV e computador na mesma rede.
3. Peça o IP da TV (nas configurações de rede dela).

## LG (webOS)

**A pessoa, na TV:** cria uma conta em <https://webostv.developer.lge.com>, instala o app **Developer Mode** pela LG Content Store, entra com a conta, liga **Dev Mode Status** (a TV reinicia), abre o app de novo e liga **Key Server**.

**O agente:** confere o Node.js (`node -v`), baixa o `Prismio_<versão>_webos.ipk` e instala a ferramenta da LG:

```
npm install -g @webos-tools/cli
```

**A pessoa, no próprio terminal** (os dois comandos fazem perguntas):

```
ares-setup-device
```

No assistente: adicionar, nome `tv`, IP da TV, porta `9922`, usuário `prisoner`. Depois, digitando a passphrase que a TV mostra:

```
ares-novacom --device tv --getkey
```

**O agente:**

```
ares-install --device tv Prismio_<versão>_webos.ipk
ares-launch --device tv br.com.ajotanc.prismio
```

Para atualizar, repita o `ares-install` com o `.ipk` novo.

**Prazo:** o Developer Mode vale no máximo 1000 horas (cerca de 41 dias). A pessoa abre o app Developer Mode e toca em **Extend** antes de vencer; vencido, o Prismio sai da TV. Ofereça criar um lembrete no calendário dela.

## Samsung (Tizen)

A Samsung só instala pacote assinado. Quem instala é o [TizenBrew Installer](https://github.com/reisxd/TizenBrewInstaller/releases/latest), um programa da comunidade (não é do Prismio nem da Samsung).

Antes de tudo, confira se a última release tem o `Prismio_<versão>_tizen.wgt`. Se não tiver, a Samsung ainda não está disponível: diga isso e pare.

**A pessoa, na TV:** abre **Apps**, digita `1 2 3 4 5` no controle, liga **Developer mode**, escreve em **Host PC IP** o IP **do computador** (o agente informa) e reinicia a TV.

**O agente:** com o sim da pessoa, baixa o TizenBrew Installer para o sistema dela.

**A pessoa, no TizenBrew Installer:** conecta na TV pelo IP, escolhe instalar do GitHub e digita `ajotanc/Prismio-releases`. Em TVs de 2023 em diante ele pede o login na conta Samsung, uma vez, para assinar o app para aquela TV.

## Erros

| Mensagem | O que costuma ser | O que fazer |
|---|---|---|
| LG: `ares-novacom` não conecta | Key Server desligado ou IP errado | Abrir o Developer Mode na TV e ligar o Key Server |
| LG: falha de autenticação | Passphrase errada ou chave antiga | Rodar o `--getkey` de novo |
| Samsung: não conecta | Developer mode desligado, Host PC IP errado ou TV sem reiniciar | Refazer o passo da TV com o IP do computador e reiniciar |
| Samsung: `failed[116]` | Pouco espaço livre na TV | Apagar apps, reiniciar a TV e tentar de novo |
| Samsung: `failed[118]` | Assinatura recusada ou resto de uma instalação anterior | Remover o Prismio pela TV, reiniciar e tentar de novo |
| Samsung: "different certificate" | O app instalado foi assinado com outro certificado | Remover o Prismio pela TV e instalar de novo |
| Samsung: diz que instalou, mas o app não aparece | A TV recusou o pacote | Conferir espaço livre e o Developer mode |

Erro fora desta lista: abra uma issue em <https://github.com/ajotanc/Prismio-releases/issues> com o modelo da TV e a mensagem, sem IP, senhas nem a lista IPTV.
