# 🚁 Águia de Aço RA

[![Helicóptero decolando sobre o heliponto no modo teste sem câmera.](docs/imagens/voo-sem-camera.webp)](docs/imagens/voo-sem-camera.webp)

*Decolagem no modo teste sem câmera. Clique na imagem para ampliar.*

**Combate de helicóptero em realidade aumentada de verdade** — direto no Chrome do Android, sem instalar nada.

### ▶️ Jogar agora
**[Jogar no navegador](https://phgomesbezerra.github.io/aguia-de-aco-ra/)**

> Requer Chrome no Android com ARCore (Serviços do Google Play para RA) e permissão de câmera. Sem ARCore, use o **modo teste sem câmera** dentro do próprio jogo.

---

## Como funciona

1. **Fixe a base no chão real** — aponte o celular para o piso, espere a prévia da plataforma grudar na superfície e toque em **FIXAR BASE AQUI**. A base usa âncora XR: fica presa ao chão mesmo andando em volta dela, e só solta pelo menu **Reposicionar**.
2. **Decole e voe** — helicóptero de combate estilo Apache, com rotores girando, inclinação ao acelerar e virar, e som de rotor sintetizado.
3. **Combate só na cabine** — no ambiente real só existem a base e o helicóptero. Inimigos, mira e HUD vivem na telinha ao vivo da câmera do helicóptero e na visão da cabine em tela cheia.
4. **Cumpra a missão** — destrua alvos prioritários, resgate soldados voando baixo e devolva-os à base, gerencie combustível, munição e blindagem, e pouse na plataforma para reabastecer, reparar e recarregar.

## Visão da cabine

[![Painel da cabine com mira, marcadores de missão e indicadores, no modo teste.](docs/imagens/visao-da-cabine.webp)](docs/imagens/visao-da-cabine.webp)

*Captura do modo teste sem câmera, não da realidade aumentada.*

**Teste:** o jogo publicado abriu, decolou e mostrou a visão da cabine no Chrome de computador, sem câmera. A câmera, a detecção do piso e a sessão WebXR ainda não foram validadas num Android físico.

## Controles

| Controle | Função |
|---|---|
| Stick esquerdo | Subir/descer e girar |
| Stick direito | Frente/trás e lados |
| **TURBO** | Aceleração máxima (gasta mais combustível) |
| **TIRO** | Canhão |
| **MÍSSIL** | Míssil com trava de alvo na mira |
| **DECOLAR / POUSAR** | Sai do chão / pousa |
| **VOLTAR PRA BASE** | Piloto automático: centraliza e pousa sozinho (mexer nos sticks cancela) |
| **🎥 Câmera** | Alterna entre RA e visão da cabine em tela cheia |
| **+ / −** | Tamanho do helicóptero |
| **👁 Limpar** | Esconde os controles para andar em volta vendo o helicóptero |

## Destaques

- 🌍 **RA de verdade**: WebXR `immersive-ar` com hit-test obrigatório (só superfícies horizontais), âncora XR e DOM overlay — nada de giroscópio fingindo ser RA
- 🚁 Helicóptero detalhado: fuselagem alongada, rotor principal e de cauda girando, canhão frontal, mísseis laterais, trem de pouso e luzes de navegação
- 🎯 Missões com alvos prioritários, resgates, cronômetro, pontuação e bônus de tempo
- 🛡️ Zona segura ao redor da base: inimigo não atira colado nela
- 🔊 Som 100% sintetizado (rotor, canhão, míssil, explosões) — nenhum arquivo de áudio
- ⚡ Leve para celular intermediário: página única, qualidade automática por FPS, sem sombras pesadas
- 🧪 Modo teste sem câmera, avisando honestamente que não é RA

## Tecnologia

- HTML/CSS/JavaScript em **página única** (`index.html`)
- [Three.js](https://threejs.org/) embutido — sem dependência de CDN
- WebXR Device API (hit-test, anchors, DOM overlay)
- WebAudio para todo o som

## Roadmap

- [ ] Recorde permanente e ranking
- [ ] Olhar ao redor na cabine movendo o celular
- [ ] Suporte a controle Bluetooth e comando de voz
- [ ] Novas missões: escolta, defesa da base, corrida contra o relógio
- [ ] Vento, clima e modo noturno com farol de busca
- [ ] Níveis de dificuldade

---

*Visual e nome originais. Feito para rodar no bolso: abriu o link, fixou a base, decolou.*
