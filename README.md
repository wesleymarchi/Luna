# Luna

Gatinha branca de olhos azuis com nove animações em 57 quadros transparentes.

![Luna em movimento](previas/Luna.gif)

[Vídeo](previas/Luna.mp4) · [Quadros por movimento](previas/Movimentos.png) · [PNG completo](Luna-previa.png) · [Retrato](Luna-retrato.png)

## Estrutura

| Arquivo ou pasta | Conteúdo |
| --- | --- |
| `frames/` | Quadros editáveis de 192 × 208 pixels, numerados a partir de 00 |
| `arte/` | Tiras originais que serviram de referência |
| `previas/` | GIFs, vídeo e painel dos movimentos |
| `gerar.py` | Montagem do PNG, GIFs e MP4 |
| `test_luna.py` | Testes dos quadros, das células vazias e da reprodução em ciclo |

O PNG tem oito colunas e nove linhas. As linhas correspondem a descanso, corrida à direita, corrida à esquerda, aceno, salto, cambalhota, espera, trabalho e revisão. Esta versão ainda não inclui as 16 direções do olhar.

## Executar

Use Python 3.12. Na raiz do repositório, crie um ambiente virtual. No PowerShell, execute

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe gerar.py
.\.venv\Scripts\python.exe -m unittest -v
```

No Linux ou macOS, use `python3` para criar o ambiente e `.venv/bin/python` nos comandos seguintes.

Para mudar uma pose, edite o PNG correspondente em `frames/` mantendo nome, dimensões e transparência. Execute o gerador e os testes novamente. O painel estático e `Movimentos.gif` registram a primeira versão. O gerador atualiza `Luna.gif`, o vídeo, os GIFs individuais, a sequência de salto e o PNG completo.

## Privacidade

O projeto funciona localmente sem credenciais. Antes de publicar, confira os arquivos com `git ls-files` e a autoria com `git log --format=fuller`. Ao clonar, configure uma identidade local de autoria se quiser preservar seu e-mail pessoal. As configurações locais do Git não acompanham o clone.
