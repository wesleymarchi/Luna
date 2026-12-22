# Luna

**Projeto de Wesley Marchi** · 9 animações · 57 quadros transparentes

Luna é uma gatinha branca de olhos azuis inspirada no gato preto Nox. Ela pisca, acena, corre e salta. Quando erra o bote, dá uma cambalhota e volta a sentar com as orelhas baixas.

| Descanso | Corrida | Salto | Cambalhota |
| :---: | :---: | :---: | :---: |
| ![Luna piscando](previas/idle.gif) | ![Luna correndo](previas/running-right.gif) | ![Luna saltando](previas/jumping.gif) | ![Luna rolando](previas/failed.gif) |

[Assistir à sequência completa](previas/Luna.gif) · [Abrir vídeo](previas/Luna.mp4) · [Ver retrato](Luna-retrato.png) · [Explorar os quadros](previas/Movimentos.png)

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

## Gerar e testar as prévias

As instruções abaixo destinam-se à manutenção autorizada do projeto. Use Python 3.12 na raiz do repositório.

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

## Autoria e direitos

Projeto de **Wesley Marchi**, com ilustrações geradas com auxílio de IA.

© 2026 Wesley Marchi. **Todos os direitos reservados.** Consulte o [LICENSE](LICENSE) para conhecer as condições de uso do código, da documentação e da arte.
