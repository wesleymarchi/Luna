# Guia da Luna

[Voltar ao README](README.md) · [Ver a animação completa](previas/Luna.gif) · [Consultar a licença](LICENSE)

## Qual arquivo devo usar?

| Objetivo | Onde começar |
| --- | --- |
| Adicionar a Luna ao Pets | Baixe [Luna-previa.png](Luna-previa.png) pelo botão **Download raw file** e siga o [guia de instalação](README.md#comece-aqui). Você pode pular a instalação do Python. |
| Mudar uma pose | Edite o PNG correspondente em [frames](frames/). Consulte o [mapa dos movimentos](README.md#como-as-animações-são-organizadas). |
| Mudar a velocidade das prévias | Ajuste `timing` em `main()` no [gerador](gerar.py). |
| Recuperar a folha de sprites | Com os 57 quadros originais, execute o gerador. Ele consegue reconstruir o PNG mesmo se o arquivo estiver ausente. |

## Exemplo prático — editar o aceno

Cada imagem abaixo é um arquivo independente. O terceiro quadro mostra a pata levantada. Clique no nome para abrir o PNG original.

| [00.png](frames/waving/00.png) | [01.png](frames/waving/01.png) | [02.png](frames/waving/02.png) | [03.png](frames/waving/03.png) | Resultado |
| :---: | :---: | :---: | :---: | :---: |
| ![Repouso](frames/waving/00.png) | ![Erguendo a pata](frames/waving/01.png) | ![Pata levantada](frames/waving/02.png) | ![Baixando a pata](frames/waving/03.png) | ![Aceno em movimento](previas/waving.gif) |

1. Guarde uma cópia do quadro **fora** de `frames/`. Um PNG extra na pasta faz o teste de contagem falhar.
2. Abra `frames/waving/02.png` em um editor com suporte a transparência. Para experimentar, altere a cor das almofadinhas da pata.
3. Exporte como PNG com transparência, mantendo o nome e a tela de **192 × 208 pixels**. Evite o recorte automático das margens transparentes. Elas posicionam a Luna em relação aos outros quadros.
4. Gere os arquivos e rode os testes conforme a próxima seção.
5. Abra `previas/waving.gif` localmente. Observe a passagem do segundo para o terceiro quadro e a volta ao repouso. Se a cabeça ou os pés derem um salto inesperado, confira o alinhamento das margens.

## Gerar e validar

Abra o terminal na pasta que contém `gerar.py`. Na primeira execução, crie o ambiente virtual e instale as [dependências](requirements.txt). Nas execuções seguintes, bastam os dois últimos comandos de cada bloco.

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

O fluxo foi verificado no Windows com Python 3.14.11, Pillow 13.0.0 e imageio-ffmpeg 0.8.2. O resultado esperado dos testes é `Ran 2 tests` seguido de `OK`.

## Como o gerador monta a animação

A função `build()` lê as pastas na ordem de `STATES`. A lista `COUNTS` define quantos arquivos usar por linha. A numeração começa em zero e usa dois dígitos.

A folha tem oito colunas e nove linhas. São 57 quadros e 15 células transparentes em uma imagem RGBA de 1536 × 1872 pixels. Para encontrar a posição de um quadro, multiplique a coluna por 192 e a linha por 208. Por exemplo, o canto superior esquerdo de `waving/02.png` fica em **(384, 624)**, na coluna 2 da linha 3.

| Saída | Quando muda |
| --- | --- |
| [Luna-previa.png](Luna-previa.png) | `build()` grava a folha se ela estiver ausente ou se as dimensões ou os pixels RGBA forem diferentes. Uma edição feita só na folha pode se perder na próxima execução. |
| [GIFs individuais](previas/), [Luna.gif](previas/Luna.gif), [salto.gif](previas/salto.gif) e [Luna.mp4](previas/Luna.mp4) | `main()` recria essas prévias a cada execução. O fundo azul-acinzentado aparece apenas nas prévias. |
| [Retrato](Luna-retrato.png), [Movimentos.png](previas/Movimentos.png) e [Movimentos.gif](previas/Movimentos.gif) | Esses arquivos ficam fora do processo de geração e podem mostrar uma versão anterior. |

### Ajustar o ritmo

Os tempos das prévias são definidos em milissegundos. O aceno usa 180 ms por quadro. Para prolongar apenas a pose de pata levantada, insira este trecho dentro do laço de `main()`, imediatamente antes de `gif(STATES[r], rows[r], timing)`, com a mesma indentação da chamada.

```python
if STATES[r] == "waving":
    timing = [180, 180, 360, 180]
```

Mantenha um valor por quadro. O vídeo usa intervalos de 10 ms. Prefira múltiplos de 10 para evitar arredondamento. A folha PNG armazena as poses e sua ordem. O aplicativo Pets controla o ritmo de reprodução.

## Diagnóstico

| Sintoma | O que verificar |
| --- | --- |
| `FileNotFoundError` | Confira a pasta e a sequência dos nomes. O primeiro quadro é `00.png`. |
| `Quadro vazio ou tamanho incorreto` | Abra o arquivo indicado no erro. Confirme as dimensões da tela e se há pixels visíveis. |
| `test_atlas` falha | Verifique se há PNGs extras, se as células livres estão transparentes e se a folha foi gerada após a última edição. |
| `test_previews` falha | Confira a contagem de quadros e a repetição contínua nos nove GIFs individuais e em `Luna.gif`. Quadros consecutivos idênticos podem ser unidos ao salvar um GIF. |
| A pose mudou, mas a prévia continua igual | Abra o GIF do movimento em `previas/`. O painel `Movimentos.gif` é uma referência antiga. |

Os [testes](test_luna.py) comparam os pixels da folha com os quadros de origem. Eles não avaliam a fluidez, o ritmo, o MP4 nem o GIF de salto combinado. Antes de compartilhar, assista à sequência completa e confira as bordas das orelhas, patas e cauda.

## Compartilhar uma versão modificada

A [licença da Luna](LICENSE) permite apenas uso não comercial. Ao publicar, exibir em público ou distribuir, dê crédito visível a Wesley Marchi. Ao redistribuir arquivos, mantenha o aviso de direitos autorais, inclua a licença e identifique as alterações. Adapte o exemplo ao que você modificou.

> Luna — projeto de [Wesley Marchi](https://github.com/wesleymarchi/Luna). Versão modificada com novas cores nas patas e aceno mais lento nas prévias.
