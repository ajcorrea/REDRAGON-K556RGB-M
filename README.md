# K556 Config

**[Português](#português) · [English](#english)**

---

## Português

**K556 Config** é um programa gratuito para Windows que configura o teclado **Redragon K556RGB-M**
de um jeito simples, sem precisar abrir o configurador pelo navegador.

> Este é um projeto independente. **Não tenho nenhum vínculo com a Redragon** — o programa não é
> oficial, não é feito, apoiado nem endossado pela fabricante. "Redragon" e "K556" são marcas de
> seus respectivos donos, citadas aqui apenas para indicar o teclado compatível.

### Por que ele existe

O configurador original funciona pelo navegador e não guarda as suas configurações de um jeito
fácil de recuperar. A ideia aqui é ter um programa único, em português, que abre com dois cliques
e permite **salvar tudo em backups** — para restaurar depois de formatar o computador, trocar de
PC ou simplesmente voltar a uma configuração que você gostava.

### O que ele faz

- **Iluminação** — escolhe o efeito, brilho, velocidade e cores; pinta tecla por tecla ou aplica
  presets prontos (Bandeira do Brasil, Bandeira dos EUA, Pôr do sol, Aurora boreal, Gamer).
- **Teclas** — troca a função de qualquer tecla, inclusive na camada Fn, e cria atalhos.
- **Macros** — grava sequências de teclas e cliques e coloca em uma tecla.
- **Atuação** — ajusta o ponto de acionamento das teclas magnéticas, Rapid Trigger e zona morta.
- **Testes** — teste geral das teclas, medição do curso de cada tecla, calibração e teste de
  digitação com cronômetro.
- **Desempenho** — modo jogo, teclas simultâneas, taxa de resposta e aviso de firmware novo.
- **Perfis e backup** — salva quantos backups quiser, importa, exporta e grava de volta no teclado.

Também tem tema claro e escuro, e avisa quando sai uma versão nova do programa.

### Como usar

1. Baixe o **[K556Config.exe](https://github.com/ajcorrea/REDRAGON-K556RGB-M/releases/latest/download/K556Config.exe)** — não precisa instalar nada.
2. Conecte o teclado **pelo cabo USB** e feche o configurador do navegador, se estiver aberto.
3. Abra o programa. Antes de mudar qualquer coisa, clique em **Salvar** para guardar um backup.

Não há instalação: é um único arquivo. Como o programa não tem assinatura digital paga, o Windows
pode mostrar o aviso "O Windows protegeu o computador" na primeira vez — clique em
**Mais informações → Executar assim mesmo**.

### Segurança

O executável da versão 2.0.14 foi analisado no VirusTotal e nenhum antivírus apontou ameaça:
**[ver o resultado da análise](https://www.virustotal.com/gui/file-analysis/MThhYjA1NDZiZjQ4ZDFiYTA1NWUxNWZjNDcxMWY2OWQ6MTc5NjgwMjUwOA==)**.

Para conferir que o arquivo que você baixou é exatamente o mesmo, compare o SHA-256
(no PowerShell: `Get-FileHash K556Config.exe`):

```
a97f505d3143d84e7437f13c60f7fa6514dc0a2e53d71c81c2124dfeb897bc6e
```

Baixe sempre por esta página oficial.

Funciona no Windows 10 e 11 (64 bits). O programa só acessa a internet para ver se há firmware ou
versão nova; nenhum dado seu é enviado.

### Gratuito

O K556 Config é **gratuito** e pode ser **copiado e distribuído gratuitamente**, desde que seja
mantido como está, com os créditos, e que a página oficial seja indicada:
<https://github.com/ajcorrea/REDRAGON-K556RGB-M>. Não pode ser vendido. Veja [LICENSE.txt](LICENSE.txt).

O programa é oferecido "como está", sem garantias. Use por sua conta e risco.

### Contato

Dúvidas, problemas e sugestões: abra uma
[issue](https://github.com/ajcorrea/REDRAGON-K556RGB-M/issues).
Autor: [ajcorrea](https://github.com/ajcorrea).

---

## English

**K556 Config** is a free Windows program that configures the **Redragon K556RGB-M** keyboard in a
simple way, without having to open the configurator in a web browser.

> This is an independent project. **I have no affiliation with Redragon** — this program is not
> official and is not made, supported or endorsed by the manufacturer. "Redragon" and "K556" are
> trademarks of their respective owners, mentioned here only to identify the compatible keyboard.

### Why it exists

The original configurator runs in the browser and does not keep your settings in a way that is
easy to recover. The idea here is a single program that opens with a double click and lets you
**save everything as backups** — to restore after reinstalling Windows, moving to another PC, or
simply going back to a setup you liked.

The interface is currently in Brazilian Portuguese.

### What it does

- **Lighting** — pick the effect, brightness, speed and colours; paint key by key or apply ready-made
  presets (Brazil flag, US flag, Sunset, Aurora, Gamer).
- **Keys** — change what any key does, including the Fn layer, and create shortcuts.
- **Macros** — record sequences of keys and clicks and assign them to a key.
- **Actuation** — adjust the actuation point of the magnetic switches, Rapid Trigger and dead zone.
- **Tests** — general key test, per-key travel measurement, calibration and a typing test with a
  stopwatch.
- **Performance** — game mode, key rollover, polling rate and a notice when new firmware is out.
- **Profiles and backup** — save as many backups as you want, import, export and write them back
  to the keyboard.

It also has light and dark themes, and tells you when a new version of the program is available.

### How to use

1. Download **[K556Config.exe](https://github.com/ajcorrea/REDRAGON-K556RGB-M/releases/latest/download/K556Config.exe)** — nothing else to install.
2. Connect the keyboard **with the USB cable** and close the browser configurator if it is open.
3. Open the program. Before changing anything, click **Salvar** (Save) to keep a backup.

There is no installer: it is a single file. Because the program has no paid digital signature,
Windows may show "Windows protected your PC" the first time — click
**More info → Run anyway**.

### Security

The version 2.0.14 executable was scanned on VirusTotal and no antivirus engine flagged it:
**[see the analysis result](https://www.virustotal.com/gui/file-analysis/MThhYjA1NDZiZjQ4ZDFiYTA1NWUxNWZjNDcxMWY2OWQ6MTc5NjgwMjUwOA==)**.

To check that the file you downloaded is exactly the same one, compare its SHA-256
(in PowerShell: `Get-FileHash K556Config.exe`):

```
a97f505d3143d84e7437f13c60f7fa6514dc0a2e53d71c81c2124dfeb897bc6e
```

Always download from this official page.

Works on Windows 10 and 11 (64-bit). The program only goes online to check for new firmware or a
new version; none of your data is sent.

### Free

K556 Config is **free** and may be **copied and redistributed free of charge**, as long as it is
kept unmodified, with its credits, and the official page is indicated:
<https://github.com/ajcorrea/REDRAGON-K556RGB-M>. It may not be sold. See [LICENSE.txt](LICENSE.txt).

The program is provided "as is", without warranty. Use it at your own risk.

### Contact

Questions, problems and suggestions: open an
[issue](https://github.com/ajcorrea/REDRAGON-K556RGB-M/issues).
Author: [ajcorrea](https://github.com/ajcorrea).
