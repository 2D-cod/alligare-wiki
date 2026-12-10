---
title: Áudio da TV para WiiM Amp por cabo de rede (ARC, óptico, extensores)
created: 2026-11-28
updated: 2026-11-28
type: query
tags: [alligare, clientes, automacao, ferramenta]
sources: [conversa-claude-2026-11-24-a-26-wiim]
confidence: medium
---
# Áudio da TV para o WiiM Amp a distância

Lições da obra da [[cliente-karine]] (nov/2026) e do telão com Apple TV. Ferramentas usadas no dia a dia da [[alligare]].

## Fatos verificados
- A porta HDMI do **WiiM Amp só aceita ARC** (retorno de áudio de uma TV ligada direto a ela). Não aceita uma fonte HDMI comum (Apple TV, DVD). Só toca **PCM** pelo ARC e pelo óptico. Entradas: HDMI ARC, óptica, line in, USB.
- **Intelbras VEX 3070 e VEX 3120 G2 não fazem retorno ARC.** Só mandam sinal do TX para o RX. Ligados na porta ARC da TV, o LED fica piscando (sem sinal HDMI). A chave "ARC/S-PDIF" do VEX 3070 só escolhe por onde o áudio sai no RX.
- LG 85QNED70BSA (TV da Karine): **sem saída óptica** (confirmado na obra). Usar a HDMI com etiqueta eARC.

## Solução adotada na Karine
TV (eARC) → **conversor ARC ALLC-E02** (chave em ARC, alimentado na USB da TV) → Toslink → **extensor de áudio óptico por cabo de rede** (TX/RX, PoC, fonte 5 V no rack) → Optical In do WiiM.
- TV: saída HDMI ARC, SIMPLINK ligado, formato PCM.
- Cabo de rede ponto a ponto, 568B, sem switch no caminho.
- Volume provavelmente não passa pelo controle da TV: combinar com o cliente (controle do WiiM ou app).
- Troca automática Spotify ↔ TV: ativar Auto-sensing no app; com música tocando, o WiiM não troca sozinho (pausar primeiro).

## Tipos de extrator (não confundir)
- **Extrator de ARC** (só "ARC IN", sem saída HDMI): recebe o retorno da TV. Ex.: ALLC-E02.
- **Extrator HDMI comum** (HDMI IN + HDMI OUT + óptico): fica entre a fonte e a tela. Ex.: modelos 2 em 1 da ALLC (HDMI 2.0b + ARC).
- **Conversor de mídia fibra/RJ45** (Exbom etc.): rede de dados, não serve para áudio.

## Telão LED com NovaStar TB20 Plus + Apple TV
- TB20 Plus tem HDMI IN (modo síncrono, luz verde) só HDMI 1.3: fixar a Apple TV em 1080p/60 Hz. (TB10 Plus não tem HDMI IN.)
- Áudio para o WiiM: 1º testar AirPlay 2 da Apple TV para o WiiM (ambos no cabo); 2º extrator HDMI comum (chave em 2.0/2CH) com óptico para o WiiM. Um VEX 3070 também serve nesse cenário (S/PDIF do RX).
- A saída 3,5 mm do TB20 não tem confirmação de que devolve o áudio do HDMI.
