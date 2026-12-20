# Águia de Aço RA

Jogo 3D de helicóptero para navegador. Tem dois modos: realidade aumentada (RA), que usa o ambiente ao redor como cenário, e teste sem câmera, que roda em um cenário virtual.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| `jogo-de-helicoptero-em-ra.html` | Exportação original do jogo, sem alterações. Contém a interface, a lógica e o Three.js incorporado. |
| `README.md` | Instruções de execução e teste. |
| `THIRD-PARTY-NOTICES.txt` | Aviso de licença do Three.js incorporado. |

Não é preciso instalar dependências do projeto nem compilar. O HTML carrega fontes do Google quando disponíveis. O Three.js incorporado usa a [licença MIT](https://github.com/mrdoob/three.js/blob/dev/LICENSE); isso não define a licença do jogo.

## Testar sem câmera

1. Baixe ou clone o repositório. No terminal, abra a pasta do projeto.
2. Com Python 3 instalado, rode `py -m http.server 8000 --bind 127.0.0.1` no Windows ou `python3 -m http.server 8000 --bind 127.0.0.1` no macOS/Linux.
3. Abra `http://localhost:8000/jogo-de-helicoptero-em-ra.html` em um navegador com WebGL.
4. Selecione **Modo teste sem câmera** e depois **Decolar**. Use os controles na tela ou, no computador, W/A/S/D (ou as setas) para mover, R/V para subir/descer e Q/E para girar. Encerre o servidor com `Ctrl+C`.

## Testar a RA no Android

A RA precisa da página servida por **HTTPS**, aberta diretamente no Chrome de um Android compatível com WebXR e com os Serviços do Google Play para RA (ARCore). O link de código do GitHub não executa o jogo e este repositório não está configurado como site.

Em uma hospedagem HTTPS já autorizada, abra a página diretamente, toque em **Iniciar em RA**, permita a câmera e aponte para o chão. Quando a prévia encontrar o piso, toque em **Fixar base aqui** e depois em **Decolar**.

Se aparecer um erro de `Permissions-Policy` ou `xr-spatial-tracking` ao abrir em uma prévia incorporada, tente a página diretamente em vez da prévia. Se o erro persistir, confira a [política de permissões da hospedagem](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Permissions-Policy/xr-spatial-tracking). Um erro de política por si só não indica incompatibilidade do celular.

## Verificação

No Chrome de computador, o modo sem câmera renderizou a cena 3D, decolou e aceitou o comando de retorno à base. O teste não verificou a câmera, a detecção do piso nem a sessão WebXR em um Android físico.
