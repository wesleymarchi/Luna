<h1 align="center">Luna</h1>

<p align="center">
  <img src="previas/Luna.gif" width="192" height="208" alt="Luna em movimento">
</p>

<p align="center">9 animações · 57 quadros · pelagem branca e olhos azuis</p>

Luna é uma gatinha branca de olhos azuis inspirada no gato preto Nox. Ela pisca, acena, corre e salta. Quando erra o bote, dá uma cambalhota e volta a sentar com as orelhas baixas.

[Guia de edição, geração e testes](DOCUMENTACAO.md) · [Condições de uso](LICENSE)

## Comece aqui

Escolha onde quer usar Luna. Para adicionar o pet, basta ter o PNG correspondente e acesso ao recurso Pets. Python só é necessário para editar e gerar os arquivos.

| Onde usar | Arquivo para baixar | Guia |
| --- | --- | --- |
| ChatGPT no computador, com Codex ou Work | [Luna-previa.png](Luna-previa.png) | [Configurar no desktop](#desktop) |
| ChatGPT no navegador | [Luna-previa.png](Luna-previa.png) | [Enviar pelo navegador](#web) |

O mesmo PNG funciona como folha de animação nas duas opções. Apesar do nome “prévia”, ele contém os 57 quadros. O retrato mostra apenas uma pose.

**Como baixar pelo GitHub** — Abra o arquivo da tabela e clique em **Download raw file** (ícone de download). Se baixou o projeto em ZIP, extraia a pasta e procure o PNG na raiz. Preserve a resolução e a transparência. Os GIFs e o vídeo servem para visualizar os movimentos.

<a id="desktop"></a>

## Adicionar no ChatGPT para Windows ou macOS

1. Abra o aplicativo e entre em **Configurações → Pets**. Se Luna já estiver na lista, selecione o pet e pule para o passo 5.
2. Clique em **Criar pet** (*Create pet*). O aplicativo abre uma conversa de criação. Se você usa o plugin **Pets** no Codex ou em Work, também pode selecioná-lo com `@Pets` em uma conversa.
3. Anexe **`Luna-previa.png`** como arquivo e envie a mensagem abaixo. Ela pede o reaproveitamento da arte existente.

   > Quero adicionar um pet chamado Luna. O PNG anexado já contém a sequência completa de quadros. Valide o arquivo e use a arte original, preservando a transparência e os movimentos. Se já houver um pet com esse nome, pergunte antes de substituir ou criar uma cópia. Se o formato não for aceito, avise antes de gerar novas imagens.

4. Quando a criação terminar, volte a **Configurações → Pets**, clique em **Atualizar** (*Refresh*) e escolha **Luna**.
5. Digite `/pet` no aplicativo para exibir o companheiro. Se já estiver visível, o mesmo comando o oculta.

**Como conferir** — Arraste o pet para posicioná-lo e observe a piscada em repouso. O aplicativo escolhe as animações conforme a atividade. A prévia deste README reúne todas em sequência.

<a id="web"></a>

## Adicionar no ChatGPT pelo navegador

1. Abra o ChatGPT e acesse **Configurações → Personalização → Pet → Selecionar pet**.
2. Se a opção estiver disponível, clique em **Enviar pet** (*Upload pet*) e escolha **`Luna-previa.png`**.
3. Selecione **Luna** na lista. O pet aparece nas conversas compatíveis. A janela flutuante e o comando `/pet` pertencem ao aplicativo de desktop.

A criação local no computador não sincroniza automaticamente com a web. Para usar nos dois ambientes, faça o envio separado pelo navegador.

## Dicas de uso

| Quero… | Como fazer no desktop |
| --- | --- |
| Alternar entre Luna e Nox | Adicione cada um pelo seu próprio repositório. Depois escolha o companheiro em **Configurações → Pets**. |
| Mudar o tamanho | Em **Pets**, abra **Personalizar** e ajuste **Tamanho do pet**. |
| Abrir os controles | Use **Windows + Alt + P** no Windows ou **Option + Espaço** no macOS. |
| Ocultar sem excluir | Clique com o botão direito no pet e escolha **Ocultar**. |

### Se algo der errado

- **O pet fica parado.** Confira se o sistema está com movimento reduzido. No Windows, veja **Configurações → Acessibilidade → Efeitos visuais → Efeitos de animação**. No macOS, procure **Reduzir movimento** em Acessibilidade. Mude a preferência apenas se for confortável para você.
- **O envio foi recusado.** Confira o nome do arquivo na tabela. A web aceita PNG ou WebP transparente de 1536 × 1872 pixels com até 20 MiB. Uma captura de tela ou um quadro isolado não contém a animação.
- **Não encontro Pets ou Criar pet.** Atualize o aplicativo e confira as permissões do espaço de trabalho. Uma organização pode restringir a criação de pets personalizados.

Consulte o [guia oficial de Pets da OpenAI](https://learn.chatgpt.com/docs/pets?surface=app) para ver os controles disponíveis em cada plataforma.

## Galeria

| Descanso | Corrida | Salto | Cambalhota |
| :---: | :---: | :---: | :---: |
| ![Luna piscando](previas/idle.gif) | ![Luna correndo](previas/running-right.gif) | ![Luna saltando](previas/jumping.gif) | ![Luna rolando](previas/failed.gif) |

[Assistir à sequência completa](previas/Luna.gif) · [Abrir vídeo](previas/Luna.mp4) · [Ver retrato](Luna-retrato.png) · [Explorar os quadros](previas/Movimentos.png)

<details>
<summary><strong>Mapa dos quadros e das animações</strong></summary>

## Como as animações são organizadas

A [folha de sprites](Luna-previa.png) mede 1536 × 1872 pixels. Cada linha contém até oito quadros de 192 × 208 pixels. A leitura começa à esquerda e as células restantes são transparentes. Esta versão ainda não inclui as 16 direções do olhar.

| Linha | Pasta | Movimento | Quadros |
| ---: | --- | --- | ---: |
| 0 | [idle](frames/idle/) | Piscar em repouso | 6 |
| 1 | [running-right](frames/running-right/) | Correr para a direita | 8 |
| 2 | [running-left](frames/running-left/) | Correr para a esquerda | 8 |
| 3 | [waving](frames/waving/) | Acenar com a pata | 4 |
| 4 | [jumping](frames/jumping/) | Saltar e aterrissar | 5 |
| 5 | [failed](frames/failed/) | Errar o bote e rolar | 8 |
| 6 | [waiting](frames/waiting/) | Esperar com as patas erguidas | 6 |
| 7 | [running](frames/running/) | Trabalhar com as patas | 6 |
| 8 | [review](frames/review/) | Examinar algo de perto | 6 |

</details>

<details>
<summary><strong>Manutenção do projeto e testes</strong></summary>

## Gerar e testar as prévias

Para modificar a Luna e gerar os arquivos, execute os comandos na raiz do repositório. O fluxo foi testado com Python 3.14.11.

### Windows com PowerShell

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe gerar.py
.\.venv\Scripts\python.exe -m unittest -v
```

### Linux e macOS

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python gerar.py
.venv/bin/python -m unittest -v
```

O [gerador](gerar.py) lê os PNGs de [frames](frames/), monta a folha de sprites e atualiza os GIFs individuais, a sequência de salto, o GIF completo e o MP4 em [previas](previas/). A reprodução no Pets depende do aplicativo.

As tiras em [arte](arte/) servem de referência. Para alterar uma pose, edite o quadro correspondente mantendo o nome, o tamanho e a transparência. Execute o gerador e os [testes](test_luna.py) novamente. O painel estático e o arquivo `Movimentos.gif` registram a primeira versão.

</details>

## Autoria e condições de uso

© 2026 **Wesley Marchi**. As ilustrações foram geradas com auxílio de IA.

Você pode usar, copiar, modificar e compartilhar a Luna **apenas para fins não comerciais**. A [licença](LICENSE) abrange o código, a documentação, as ilustrações, os quadros de animação, as imagens, os GIFs e os vídeos.

- **Uso privado.** Se você usa a Luna sem publicá-la, exibi-la em público ou distribuí-la, pode dispensar o crédito.
- **Publicação, exibição pública ou distribuição.** Dê crédito legível a **Wesley Marchi** como criador do projeto Luna, mesmo que use apenas parte do material ou uma versão modificada. Coloque o crédito em um local fácil de encontrar, como a descrição da publicação ou o README. O link é recomendado.
- **Redistribuição de arquivos.** Mantenha o aviso de direitos autorais, inclua a [licença](LICENSE) e indique se você modificou os arquivos.
- **Uso comercial proibido.** Mesmo com crédito, você não pode vender os arquivos, incluir a Luna em produtos ou serviços pagos nem usá-la em publicidade ou conteúdo monetizado.

### Exemplo de crédito

> Luna — projeto de [Wesley Marchi](https://github.com/wesleymarchi/Luna)
