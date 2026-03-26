# 🖥️ Tutorial de Manutenção de Computadores
### Bacharelado em Sistemas de Informação — Laboratório de Hardware

> **Objetivo:** Capacitar o estudante a realizar manutenção preventiva e corretiva em computadores pessoais (desktops), compreendendo os componentes internos, procedimentos de troca de peças e boas práticas de segurança.

---

## 📋 Sumário

1. [Segurança e Ferramentas Necessárias](#1-segurança-e-ferramentas-necessárias)
2. [Conhecendo os Componentes Internos](#2-conhecendo-os-componentes-internos)
3. [Manutenção Preventiva](#3-manutenção-preventiva)
4. [Troca de Memória RAM](#4-troca-de-memória-ram)
5. [Instalação e Troca de SSD / HD](#5-instalação-e-troca-de-ssd--hd)
6. [Troca do Processador (CPU)](#6-troca-do-processador-cpu)
7. [Troca da Fonte de Alimentação](#7-troca-da-fonte-de-alimentação)
8. [Diagnóstico de Problemas Comuns](#8-diagnóstico-de-problemas-comuns)
9. [Checklist Final de Manutenção](#9-checklist-final-de-manutenção)
10. [Referências e Leituras Complementares](#10-referências-e-leituras-complementares)

---

## 1. Segurança e Ferramentas Necessárias

### ⚠️ Atenção antes de começar

A manutenção de computadores envolve riscos elétricos e de dano eletrostático. Siga **sempre** as orientações abaixo antes de abrir qualquer equipamento.

### 🔒 Regras de Segurança

- **Desligue** o computador e **desconecte-o** da tomada antes de qualquer intervenção.
- **Aguarde 30 segundos** após desligar antes de abrir o gabinete (capacitores podem guardar carga).
- Nunca trabalhe em superfícies metálicas sem aterramento adequado.
- Mantenha líquidos e alimentos longe da bancada de trabalho.

### 🛡️ Ferramentas e ESD

<svg width="100%" viewBox="0 0 680 220" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="a1" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<!-- Pulseira ESD -->
<g>
  <rect x="30" y="30" width="130" height="110" rx="10" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
  <rect x="55" y="50" width="80" height="30" rx="6" fill="#9FE1CB" stroke="#0F6E56" stroke-width="0.5"/>
  <text x="95" y="69" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#085041" font-weight="500">Pulseira ESD</text>
  <rect x="62" y="88" width="66" height="14" rx="4" fill="#5DCAA5" stroke="#0F6E56" stroke-width="0.5"/>
  <text x="95" y="99" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#04342C">Clip jacaré</text>
  <line x1="95" y1="102" x2="95" y2="128" stroke="#0F6E56" stroke-width="1.5" stroke-dasharray="3 2"/>
  <circle cx="95" cy="132" r="6" fill="#1D9E75" stroke="#085041" stroke-width="0.5"/>
  <text x="95" y="152" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#085041">Aterramento</text>
</g>
<!-- Chave de fenda -->
<g>
  <rect x="185" y="30" width="130" height="110" rx="10" fill="#E6F1FB" stroke="#185FA5" stroke-width="0.5"/>
  <rect x="225" y="48" width="50" height="14" rx="3" fill="#B5D4F4" stroke="#185FA5" stroke-width="0.5"/>
  <rect x="242" y="62" width="16" height="60" rx="2" fill="#378ADD" stroke="#185FA5" stroke-width="0.5"/>
  <text x="250" y="142" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#0C447C" font-weight="500">Chave Phillips</text>
  <text x="250" y="156" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">PH1 e PH2</text>
</g>
<!-- Ar comprimido -->
<g>
  <rect x="340" y="30" width="130" height="110" rx="10" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/>
  <rect x="385" y="48" width="40" height="65" rx="8" fill="#FAC775" stroke="#854F0B" stroke-width="0.5"/>
  <rect x="398" y="38" width="14" height="16" rx="3" fill="#EF9F27" stroke="#854F0B" stroke-width="0.5"/>
  <path d="M412 52 Q430 52 435 65" stroke="#854F0B" stroke-width="1.5" fill="none"/>
  <text x="405" y="138" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#633806" font-weight="500">Ar comprimido</text>
  <text x="405" y="152" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#854F0B">Limpeza interna</text>
</g>
<!-- Pasta Térmica -->
<g>
  <rect x="495" y="30" width="155" height="110" rx="10" fill="#FCEBEB" stroke="#A32D2D" stroke-width="0.5"/>
  <rect x="545" y="52" width="55" height="35" rx="5" fill="#F7C1C1" stroke="#A32D2D" stroke-width="0.5"/>
  <rect x="557" y="87" width="31" height="6" rx="2" fill="#E24B4A" stroke="#A32D2D" stroke-width="0.5"/>
  <circle cx="572" cy="100" r="8" fill="#E24B4A" stroke="#A32D2D" stroke-width="0.5"/>
  <text x="572" y="128" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#791F1F" font-weight="500">Pasta Térmica</text>
  <text x="572" y="142" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">CPU → Cooler</text>
</g>
<!-- Labels inferiores -->
<text x="340" y="200" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#888780">Kit completo recomendado para manutenção de computadores</text>
</svg>

> *Figura 1 — Kit de ferramentas para manutenção de computadores. A pulseira antiestática é obrigatória.*

**Como usar a pulseira antiestática:**
1. Encaixe a pulseira no pulso.
2. Conecte o clipe jacaré a uma parte metálica **não pintada** do gabinete.
3. Mantenha a conexão durante toda a manutenção.

| Equipamento | Finalidade |
|---|---|
| **Pulseira antiestática (ESD)** | Descarrega a eletricidade do corpo |
| **Chave de fenda Phillips PH1/PH2** | Parafusos do gabinete e componentes |
| **Pasta térmica** | Transferência de calor CPU → cooler |
| **Lata de ar comprimido** | Limpeza de poeira interna |
| **Álcool isopropílico 99%** | Remoção de pasta térmica antiga |
| **Pinça antiestática** | Componentes pequenos e jumpers |

> 💡 **Dica Profissional:** Fotografe o interior do computador **antes** de desmontar qualquer coisa. Isso facilita a remontagem correta de cabos e conectores.

---

## 2. Conhecendo os Componentes Internos

Antes de realizar qualquer manutenção, é essencial identificar os principais componentes de um computador desktop.

<svg width="100%" viewBox="0 0 680 400" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="a2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<!-- PCB -->
<rect x="30" y="20" width="400" height="360" rx="8" fill="#1a3a1a" stroke="#2d5a2d" stroke-width="2"/>
<!-- CPU Socket -->
<rect x="130" y="80" width="110" height="110" rx="4" fill="#2d5a2d" stroke="#5a9e5a" stroke-width="1"/>
<rect x="150" y="100" width="70" height="70" rx="2" fill="#111" stroke="#5a9e5a" stroke-width="0.5"/>
<text x="185" y="142" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#5a9e5a" font-weight="500">CPU</text>
<text x="185" y="155" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#3d7a3d">Socket</text>
<!-- RAM Slots -->
<rect x="270" y="80" width="22" height="120" rx="3" fill="#1a2a3a" stroke="#378ADD" stroke-width="1"/>
<rect x="300" y="80" width="22" height="120" rx="3" fill="#1a2a3a" stroke="#378ADD" stroke-width="1"/>
<rect x="330" y="80" width="22" height="120" rx="3" fill="#0a1a2a" stroke="#185FA5" stroke-width="0.5"/>
<rect x="360" y="80" width="22" height="120" rx="3" fill="#0a1a2a" stroke="#185FA5" stroke-width="0.5"/>
<text x="315" y="218" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#85B7EB">RAM Slots</text>
<!-- PCIe x16 -->
<rect x="60" y="230" width="300" height="18" rx="3" fill="#1a1a3a" stroke="#7F77DD" stroke-width="1"/>
<text x="170" y="243" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#AFA9EC">PCIe x16 — GPU</text>
<!-- PCIe x1 -->
<rect x="60" y="260" width="160" height="14" rx="3" fill="#1a1a3a" stroke="#534AB7" stroke-width="0.5"/>
<text x="140" y="271" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#AFA9EC">PCIe x1</text>
<!-- M.2 Slot -->
<rect x="60" y="290" width="120" height="12" rx="2" fill="#1a2a1a" stroke="#1D9E75" stroke-width="1"/>
<text x="120" y="300" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#5DCAA5">M.2 NVMe</text>
<!-- SATA ports -->
<rect x="60" y="316" width="14" height="30" rx="2" fill="#1a1a1a" stroke="#EF9F27" stroke-width="0.5"/>
<rect x="80" y="316" width="14" height="30" rx="2" fill="#1a1a1a" stroke="#EF9F27" stroke-width="0.5"/>
<rect x="100" y="316" width="14" height="30" rx="2" fill="#1a1a1a" stroke="#EF9F27" stroke-width="0.5"/>
<rect x="120" y="316" width="14" height="30" rx="2" fill="#1a1a1a" stroke="#EF9F27" stroke-width="0.5"/>
<text x="105" y="362" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#FAC775">SATA 1–4</text>
<!-- Conector ATX 24p -->
<rect x="378" y="140" width="18" height="80" rx="2" fill="#2a1a1a" stroke="#E24B4A" stroke-width="1"/>
<text x="387" y="235" text-anchor="middle" font-family="sans-serif" font-size="8" fill="#F7C1C1">ATX</text>
<!-- Cooler CPU -->
<circle cx="185" cy="135" r="38" fill="none" stroke="#5a9e5a" stroke-width="0.5" stroke-dasharray="4 2"/>
<!-- Labels lado direito -->
<text x="450" y="90" font-family="sans-serif" font-size="12" fill="#5a9e5a" font-weight="500">CPU Socket</text>
<line x1="240" y1="135" x2="445" y2="90" stroke="#5a9e5a" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="450" y="130" font-family="sans-serif" font-size="12" fill="#85B7EB" font-weight="500">Slots RAM (×4)</text>
<line x1="392" y1="130" x2="445" y2="130" stroke="#85B7EB" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="450" y="170" font-family="sans-serif" font-size="12" fill="#E24B4A" font-weight="500">Conector ATX</text>
<line x1="396" y1="180" x2="445" y2="170" stroke="#E24B4A" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="450" y="240" font-family="sans-serif" font-size="12" fill="#AFA9EC" font-weight="500">Slot GPU (PCIe)</text>
<line x1="360" y1="239" x2="445" y2="240" stroke="#AFA9EC" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="450" y="298" font-family="sans-serif" font-size="12" fill="#5DCAA5" font-weight="500">Slot M.2</text>
<line x1="180" y1="296" x2="445" y2="298" stroke="#5DCAA5" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="450" y="335" font-family="sans-serif" font-size="12" fill="#FAC775" font-weight="500">Portas SATA</text>
<line x1="140" y1="330" x2="445" y2="335" stroke="#FAC775" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="340" y="390" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Vista superior — Placa-mãe ATX (esquemático simplificado)</text>
</svg>

> *Figura 2 — Diagrama de uma placa-mãe com seus principais componentes identificados.*

### Componentes Principais

| Componente | Função | Localização |
|---|---|---|
| **Placa-mãe (Motherboard)** | Conecta todos os componentes | Centro do gabinete |
| **Processador (CPU)** | Executa instruções | Socket central da placa-mãe |
| **Memória RAM** | Armazenamento temporário | Slots ao lado da CPU |
| **SSD / HD** | Armazenamento permanente | Baia de drives ou slot M.2 |
| **Placa de Vídeo (GPU)** | Processamento gráfico | Slot PCIe x16 |
| **Fonte de Alimentação (PSU)** | Energia ao sistema | Parte superior/inferior |
| **Cooler / Dissipador** | Resfriamento da CPU | Sobre o processador |

---

## 3. Manutenção Preventiva

A manutenção preventiva visa **evitar falhas** antes que ocorram. É recomendada a cada **6 a 12 meses**.

### 3.1 Limpeza Interna

O acúmulo de poeira é a principal causa de superaquecimento. Ela age como isolante térmico, retendo calor nos componentes.

<svg width="100%" viewBox="0 0 680 200" xmlns="http://www.w3.org/2000/svg">
<!-- Passos de limpeza -->
<!-- Passo 1 -->
<rect x="20" y="30" width="140" height="120" rx="10" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
<circle cx="90" cy="58" r="18" fill="#1D9E75" stroke="#085041" stroke-width="0.5"/>
<text x="90" y="63" text-anchor="middle" font-family="sans-serif" font-size="16" fill="#E1F5EE" font-weight="500">1</text>
<text x="90" y="90" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#085041" font-weight="500">Desligar e</text>
<text x="90" y="104" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#085041" font-weight="500">desconectar</text>
<text x="90" y="120" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#0F6E56">da tomada</text>
<line x1="160" y1="90" x2="180" y2="90" stroke="#1D9E75" stroke-width="1.5" marker-end="url(#a2)"/>
<!-- Passo 2 -->
<rect x="180" y="30" width="140" height="120" rx="10" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/>
<circle cx="250" cy="58" r="18" fill="#EF9F27" stroke="#633806" stroke-width="0.5"/>
<text x="250" y="63" text-anchor="middle" font-family="sans-serif" font-size="16" fill="#fff" font-weight="500">2</text>
<text x="250" y="90" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#633806" font-weight="500">Local</text>
<text x="250" y="104" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#633806" font-weight="500">ventilado</text>
<text x="250" y="120" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#854F0B">externo preferível</text>
<line x1="320" y1="90" x2="340" y2="90" stroke="#EF9F27" stroke-width="1.5" marker-end="url(#a2)"/>
<!-- Passo 3 -->
<rect x="340" y="30" width="140" height="120" rx="10" fill="#E6F1FB" stroke="#185FA5" stroke-width="0.5"/>
<circle cx="410" cy="58" r="18" fill="#378ADD" stroke="#0C447C" stroke-width="0.5"/>
<text x="410" y="63" text-anchor="middle" font-family="sans-serif" font-size="16" fill="#fff" font-weight="500">3</text>
<text x="410" y="90" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#0C447C" font-weight="500">Ar comprimido</text>
<text x="410" y="104" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#0C447C" font-weight="500">rajadas curtas</text>
<text x="410" y="120" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">2–3 segundos</text>
<line x1="480" y1="90" x2="500" y2="90" stroke="#378ADD" stroke-width="1.5" marker-end="url(#a2)"/>
<!-- Passo 4 -->
<rect x="500" y="30" width="160" height="120" rx="10" fill="#FCEBEB" stroke="#A32D2D" stroke-width="0.5"/>
<circle cx="580" cy="58" r="18" fill="#E24B4A" stroke="#791F1F" stroke-width="0.5"/>
<text x="580" y="63" text-anchor="middle" font-family="sans-serif" font-size="16" fill="#fff" font-weight="500">4</text>
<text x="580" y="90" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#791F1F" font-weight="500">Pincel macio</text>
<text x="580" y="104" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#791F1F" font-weight="500">para resíduos</text>
<text x="580" y="120" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">persistentes</text>
<text x="340" y="185" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Frequência recomendada: a cada 6–12 meses de uso</text>
</svg>

> *Figura 3 — Procedimento de limpeza com ar comprimido. Use rajadas curtas de 2-3 segundos.*

**Procedimento de limpeza:**
1. Desligue e desconecte o computador da tomada.
2. Leve o gabinete para um local ventilado (de preferência externo).
3. Use a lata de ar comprimido em **rajadas curtas** (2–3 segundos).
4. Direcione o jato para: grades de ventilação, coolers, dissipadores, slots de RAM e a fonte de alimentação.
5. Use pincel **macio e seco** para resíduos persistentes.

> ⚠️ **Cuidado:** Nunca use aspirador de pó convencional — ele gera eletricidade estática.

### 3.2 Troca da Pasta Térmica

A pasta térmica resseca com o tempo, perdendo eficiência e causando superaquecimento.

**Quando trocar:**
- A cada **2 a 3 anos** de uso regular
- Quando temperaturas da CPU ultrapassarem **80°C** em carga normal
- Sempre que remover o cooler

<svg width="100%" viewBox="0 0 680 200" xmlns="http://www.w3.org/2000/svg">
<!-- Processador - errado -->
<rect x="40" y="40" width="200" height="120" rx="8" fill="#FCEBEB" stroke="#A32D2D" stroke-width="1"/>
<text x="140" y="30" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#791F1F" font-weight="500">❌  Excesso de pasta</text>
<rect x="70" y="68" width="140" height="64" rx="4" fill="#D3D1C7" stroke="#5F5E5A" stroke-width="0.5"/>
<rect x="90" y="76" width="100" height="48" rx="3" fill="#E24B4A" opacity="0.7" stroke="#A32D2D" stroke-width="0.5"/>
<text x="140" y="105" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#fff">muita pasta</text>
<text x="140" y="152" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">Causa curto e má condução</text>
<!-- Processador - correto -->
<rect x="280" y="40" width="200" height="120" rx="8" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="380" y="30" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#085041" font-weight="500">✅  Quantidade correta</text>
<rect x="310" y="68" width="140" height="64" rx="4" fill="#D3D1C7" stroke="#5F5E5A" stroke-width="0.5"/>
<circle cx="380" cy="100" r="10" fill="#1D9E75" stroke="#085041" stroke-width="0.5"/>
<text x="380" y="152" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#085041">Grão de ervilha no centro</text>
<!-- Passos -->
<rect x="510" y="40" width="155" height="120" rx="8" fill="#E6F1FB" stroke="#185FA5" stroke-width="0.5"/>
<text x="587" y="62" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#0C447C" font-weight="500">Procedimento</text>
<text x="522" y="82" font-family="sans-serif" font-size="10" fill="#185FA5">1. Remover pasta antiga</text>
<text x="522" y="98" font-family="sans-serif" font-size="10" fill="#185FA5">2. Álcool isopropílico</text>
<text x="522" y="114" font-family="sans-serif" font-size="10" fill="#185FA5">3. Aguardar secar</text>
<text x="522" y="130" font-family="sans-serif" font-size="10" fill="#185FA5">4. Aplicar no centro</text>
<text x="522" y="146" font-family="sans-serif" font-size="10" fill="#185FA5">5. Encaixar cooler</text>
<text x="340" y="185" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Trocar a cada 2–3 anos ou quando CPU ultrapassar 80°C em carga</text>
</svg>

> *Figura 4 — Aplicação correta de pasta térmica: quantidade equivalente a um grão de ervilha no centro do processador.*

### 3.3 Monitoramento de Temperatura

| Software | S.O. | O que monitora |
|---|---|---|
| **HWMonitor** | Windows | Temp, voltagem, velocidade de fan |
| **Core Temp** | Windows | Temperatura por núcleo da CPU |
| **CrystalDiskInfo** | Windows | Saúde e temperatura de HDs/SSDs |
| **sensors (lm-sensors)** | Linux | Temperatura de todos os componentes |

**Faixas de temperatura de referência:**

<svg width="100%" viewBox="0 0 680 180" xmlns="http://www.w3.org/2000/svg">
<!-- CPU repouso -->
<rect x="20" y="20" width="140" height="60" rx="8" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
<text x="90" y="44" text-anchor="middle" font-family="sans-serif" font-size="20" fill="#0F6E56" font-weight="500">30–50°C</text>
<text x="90" y="62" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#085041" font-weight="500">CPU em repouso</text>
<text x="90" y="76" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#1D9E75">✅ Normal</text>
<!-- CPU carga ok -->
<rect x="175" y="20" width="150" height="60" rx="8" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/>
<text x="250" y="44" text-anchor="middle" font-family="sans-serif" font-size="20" fill="#854F0B" font-weight="500">60–80°C</text>
<text x="250" y="62" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#633806" font-weight="500">CPU em carga</text>
<text x="250" y="76" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#854F0B">✅ Aceitável</text>
<!-- CPU atenção -->
<rect x="340" y="20" width="150" height="60" rx="8" fill="#FAECE7" stroke="#993C1D" stroke-width="0.5"/>
<text x="415" y="44" text-anchor="middle" font-family="sans-serif" font-size="20" fill="#993C1D" font-weight="500">80–90°C</text>
<text x="415" y="62" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#712B13" font-weight="500">CPU em carga</text>
<text x="415" y="76" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#993C1D">⚠️ Verificar cooler</text>
<!-- CPU critico -->
<rect x="505" y="20" width="155" height="60" rx="8" fill="#FCEBEB" stroke="#A32D2D" stroke-width="1"/>
<text x="582" y="44" text-anchor="middle" font-family="sans-serif" font-size="20" fill="#A32D2D" font-weight="500">&gt; 90°C</text>
<text x="582" y="62" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#791F1F" font-weight="500">CPU em carga</text>
<text x="582" y="76" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">🚨 Risco de dano</text>
<!-- Linha 2: SSD e HD -->
<rect x="20" y="100" width="150" height="55" rx="8" fill="#E6F1FB" stroke="#185FA5" stroke-width="0.5"/>
<text x="95" y="120" text-anchor="middle" font-family="sans-serif" font-size="14" fill="#0C447C" font-weight="500">SSD NVMe &lt; 70°C</text>
<text x="95" y="138" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">✅ Normal</text>
<rect x="185" y="100" width="150" height="55" rx="8" fill="#E6F1FB" stroke="#185FA5" stroke-width="0.5"/>
<text x="260" y="120" text-anchor="middle" font-family="sans-serif" font-size="14" fill="#0C447C" font-weight="500">HD SATA &lt; 55°C</text>
<text x="260" y="138" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">✅ Normal</text>
<rect x="350" y="100" width="150" height="55" rx="8" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
<text x="425" y="120" text-anchor="middle" font-family="sans-serif" font-size="14" fill="#085041" font-weight="500">GPU &lt; 85°C</text>
<text x="425" y="138" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#0F6E56">✅ Aceitável em carga</text>
<text x="340" y="170" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Use HWMonitor, Core Temp ou sensors (Linux) para monitorar</text>
</svg>

> *Figura 5 — Faixas de temperatura de operação para os principais componentes.*

---

## 4. Troca de Memória RAM

A RAM é o componente mais fácil de atualizar. Um upgrade de memória pode melhorar significativamente o desempenho.

### 4.1 Identificando a RAM Compatível

Antes de comprar memória, verifique:
1. **Tipo:** DDR4 ou DDR5 (checar especificação da placa-mãe)
2. **Velocidade (MHz):** Ex: 3200 MHz, 4800 MHz
3. **Capacidade por módulo:** 8 GB, 16 GB, 32 GB
4. **Número de slots disponíveis** na placa-mãe

### 4.2 Procedimento de Instalação

<svg width="100%" viewBox="0 0 680 300" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="a3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<!-- Slot placa-mãe -->
<rect x="30" y="60" width="280" height="30" rx="4" fill="#1a3a1a" stroke="#2d5a2d" stroke-width="1.5"/>
<!-- Trava esquerda -->
<rect x="22" y="55" width="12" height="40" rx="3" fill="#5a9e5a" stroke="#2d5a2d" stroke-width="0.5"/>
<!-- Trava direita -->
<rect x="306" y="55" width="12" height="40" rx="3" fill="#5a9e5a" stroke="#2d5a2d" stroke-width="0.5"/>
<!-- Módulo RAM inserido -->
<rect x="50" y="20" width="240" height="46" rx="3" fill="#1a2a4a" stroke="#378ADD" stroke-width="1.5"/>
<!-- Chips RAM no módulo -->
<rect x="65" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="95" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="125" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="155" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="185" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="215" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<rect x="245" y="30" width="22" height="16" rx="2" fill="#0C447C" stroke="#378ADD" stroke-width="0.5"/>
<!-- Entalhe (notch) -->
<rect x="174" y="57" width="12" height="10" rx="1" fill="#1a3a1a" stroke="#378ADD" stroke-width="0.5"/>
<text x="180" y="80" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#5DCAA5">notch</text>
<!-- Labels -->
<text x="170" y="13" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#85B7EB" font-weight="500">Módulo DDR4/DDR5</text>
<line x1="34" y1="85" x2="20" y2="115" stroke="#5a9e5a" stroke-width="0.5" stroke-dasharray="3 2"/>
<text x="10" y="128" font-family="sans-serif" font-size="10" fill="#5a9e5a">Trava</text>
<!-- Dual Channel diagram -->
<rect x="380" y="30" width="270" height="220" rx="10" fill="#EEEDFE" stroke="#534AB7" stroke-width="0.5"/>
<text x="515" y="55" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#3C3489" font-weight="500">Configuração Dual Channel</text>
<!-- Slots 4 -->
<rect x="400" y="70" width="50" height="100" rx="4" fill="#7F77DD" stroke="#3C3489" stroke-width="1"/>
<text x="425" y="118" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#EEEDFE" font-weight="500">A1</text>
<rect x="460" y="70" width="50" height="100" rx="4" fill="#D3D1C7" stroke="#B4B2A9" stroke-width="0.5"/>
<text x="485" y="118" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#444441" font-weight="500">B1</text>
<rect x="520" y="70" width="50" height="100" rx="4" fill="#7F77DD" stroke="#3C3489" stroke-width="1"/>
<text x="545" y="118" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#EEEDFE" font-weight="500">A2</text>
<rect x="580" y="70" width="50" height="100" rx="4" fill="#D3D1C7" stroke="#B4B2A9" stroke-width="0.5"/>
<text x="605" y="118" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#444441" font-weight="500">B2</text>
<text x="425" y="188" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#3C3489">RAM</text>
<text x="485" y="188" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#888780">vazio</text>
<text x="545" y="188" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#3C3489">RAM</text>
<text x="605" y="188" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#888780">vazio</text>
<text x="515" y="215" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#534AB7">Instale A1 + A2 para Dual Channel</text>
<text x="515" y="230" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#7F77DD">(consulte o manual da placa-mãe)</text>
<!-- Passo pressionar -->
<text x="170" y="145" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Pressione até</text>
<text x="170" y="160" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#1D9E75" font-weight="500">CLICK !</text>
<text x="170" y="175" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">das travas</text>
<text x="170" y="285" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">O entalhe (notch) evita inserção incorreta — nunca force o módulo</text>
</svg>

> *Figura 6 — Procedimento de instalação de memória RAM. Observe o entalhe (notch) de alinhamento e as travas laterais.*

**Passo a passo:**

**Remoção da RAM antiga:**
1. Pressione simultaneamente as **travas nas duas extremidades** do slot.
2. O módulo se soltará — retire-o **sem torcer**.

**Instalação da RAM nova:**
1. Identifique o **entalhe (notch)** na parte inferior do módulo.
2. Alinhe com a ranhura do slot de memória.
3. Aplique pressão **firme e uniforme** nas duas extremidades até ouvir o "clique".

> ⚠️ **Nunca force o módulo** — se não encaixar suavemente, verifique o alinhamento.

**Configuração Dual Channel** — para máximo desempenho, instale módulos em pares nos slots corretos (geralmente A1+A2 ou B1+B2 — consulte o manual da placa-mãe).

**Verificação após instalação:**
- BIOS/UEFI: confirme que a memória está sendo detectada
- Windows: `Win + Pause` → Gerenciador de Tarefas → Desempenho → Memória
- Linux: `free -h` ou `dmidecode --type memory`

---

## 5. Instalação e Troca de SSD / HD

### 5.1 Tipos de Armazenamento

<svg width="100%" viewBox="0 0 680 220" xmlns="http://www.w3.org/2000/svg">
<!-- HDD -->
<rect x="20" y="20" width="190" height="160" rx="10" fill="#F1EFE8" stroke="#5F5E5A" stroke-width="1"/>
<text x="115" y="45" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#2C2C2A" font-weight="500">HDD Mecânico</text>
<rect x="45" y="58" width="140" height="85" rx="6" fill="#D3D1C7" stroke="#888780" stroke-width="0.5"/>
<circle cx="115" cy="100" r="28" fill="#B4B2A9" stroke="#888780" stroke-width="0.5"/>
<circle cx="115" cy="100" r="8" fill="#F1EFE8" stroke="#888780" stroke-width="0.5"/>
<rect x="126" y="72" width="40" height="8" rx="2" fill="#888780"/>
<text x="115" y="163" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#5F5E5A" font-weight="500">~150 MB/s</text>
<text x="115" y="178" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#888780">Interface SATA | 3.5"</text>
<rect x="55" y="192" width="120" height="18" rx="4" fill="#D3D1C7" stroke="#B4B2A9" stroke-width="0.5"/>
<text x="115" y="205" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#444441">Partes mecânicas</text>
<!-- SSD SATA -->
<rect x="235" y="20" width="190" height="160" rx="10" fill="#E6F1FB" stroke="#185FA5" stroke-width="1"/>
<text x="330" y="45" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#042C53" font-weight="500">SSD SATA</text>
<rect x="260" y="58" width="140" height="75" rx="6" fill="#B5D4F4" stroke="#378ADD" stroke-width="0.5"/>
<rect x="275" y="72" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<rect x="315" y="72" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<rect x="355" y="72" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<rect x="275" y="102" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<rect x="315" y="102" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<rect x="355" y="102" width="30" height="20" rx="3" fill="#0C447C" stroke="#185FA5" stroke-width="0.5"/>
<text x="330" y="153" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#185FA5" font-weight="500">~550 MB/s</text>
<text x="330" y="168" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#378ADD">Interface SATA | 2.5"</text>
<rect x="270" y="182" width="120" height="18" rx="4" fill="#B5D4F4" stroke="#85B7EB" stroke-width="0.5"/>
<text x="330" y="195" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#0C447C">Sem partes móveis</text>
<!-- SSD NVMe -->
<rect x="450" y="20" width="210" height="160" rx="10" fill="#E1F5EE" stroke="#0F6E56" stroke-width="1"/>
<text x="555" y="45" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#04342C" font-weight="500">SSD NVMe M.2</text>
<rect x="475" y="58" width="160" height="30" rx="4" fill="#1D9E75" stroke="#085041" stroke-width="0.5"/>
<rect x="480" y="64" width="20" height="18" rx="2" fill="#085041" stroke="#04342C" stroke-width="0.5"/>
<rect x="506" y="64" width="20" height="18" rx="2" fill="#085041" stroke="#04342C" stroke-width="0.5"/>
<rect x="532" y="64" width="20" height="18" rx="2" fill="#085041" stroke="#04342C" stroke-width="0.5"/>
<rect x="558" y="64" width="20" height="18" rx="2" fill="#085041" stroke="#04342C" stroke-width="0.5"/>
<rect x="584" y="64" width="20" height="18" rx="2" fill="#085041" stroke="#04342C" stroke-width="0.5"/>
<rect x="610" y="64" width="16" height="18" rx="2" fill="#04342C" stroke="#085041" stroke-width="0.5"/>
<text x="555" y="118" text-anchor="middle" font-family="sans-serif" font-size="22" fill="#0F6E56" font-weight="500">3–7 GB/s</text>
<text x="555" y="140" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#1D9E75">Interface PCIe | Fator M.2</text>
<rect x="490" y="153" width="130" height="18" rx="4" fill="#9FE1CB" stroke="#5DCAA5" stroke-width="0.5"/>
<text x="555" y="166" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#04342C" font-weight="500">⭐ Recomendado BSI</text>
<text x="340" y="205" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Comparativo de tipos de armazenamento — velocidade de leitura sequencial</text>
</svg>

> *Figura 7 — Comparativo de tipos de armazenamento: HDD, SSD SATA e SSD NVMe M.2.*

| Tipo | Interface | Fator de Forma | Velocidade |
|---|---|---|---|
| **HDD** | SATA | 3.5" ou 2.5" | ~150 MB/s |
| **SSD SATA** | SATA | 2.5" | ~550 MB/s |
| **SSD NVMe (M.2)** | PCIe | M.2 2280 | 3.000–7.000 MB/s |

> 📊 **Recomendação BSI:** Para o disco do sistema operacional, prefira sempre um **SSD NVMe** — a diferença de desempenho em relação ao SATA é significativa para cargas de trabalho de desenvolvimento.

### 5.2 Instalação de SSD M.2 NVMe

**Passo a passo:**
1. Localize o slot **M.2** na placa-mãe.
2. Remova o pequeno parafuso de fixação no final do slot.
3. Insira o SSD em ângulo de aproximadamente **30°**.
4. Pressione a extremidade traseira para baixo.
5. Parafuse o parafuso de fixação (sem apertar demais — rosca delicada).

### 5.3 Migração de Sistema Operacional

Ferramentas recomendadas para clonagem do disco:

| Ferramenta | Plataforma | Tipo |
|---|---|---|
| **Macrium Reflect Free** | Windows | GUI |
| **Clonezilla** | Multiplataforma | Bootável |
| **dd** | Linux | Linha de comando |

```bash
# Clonagem com dd no Linux (cuidado com origem e destino!)
# Identifique os discos com: lsblk ou fdisk -l
sudo dd if=/dev/sda of=/dev/nvme0n1 bs=4M status=progress conv=noerror,sync
```

> ⚠️ Sempre faça **backup** dos dados antes de qualquer operação de clonagem.

---

## 6. Troca do Processador (CPU)

A troca de processador é um procedimento avançado que requer atenção especial ao socket da placa-mãe.

### 6.1 Compatibilidade de Sockets

<svg width="100%" viewBox="0 0 680 260" xmlns="http://www.w3.org/2000/svg">
<!-- LGA Intel -->
<rect x="20" y="20" width="290" height="220" rx="10" fill="#E6F1FB" stroke="#185FA5" stroke-width="1"/>
<text x="165" y="45" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#042C53" font-weight="500">Socket LGA — Intel</text>
<!-- Socket board side -->
<rect x="55" y="60" width="110" height="110" rx="4" fill="#1a3a1a" stroke="#2d5a2d" stroke-width="1.5"/>
<!-- Pinos no socket (placa-mãe) -->
<g fill="#EF9F27">
<circle cx="72" cy="77" r="2"/><circle cx="84" cy="77" r="2"/><circle cx="96" cy="77" r="2"/><circle cx="108" cy="77" r="2"/><circle cx="120" cy="77" r="2"/><circle cx="132" cy="77" r="2"/><circle cx="144" cy="77" r="2"/>
<circle cx="72" cy="89" r="2"/><circle cx="84" cy="89" r="2"/><circle cx="96" cy="89" r="2"/><circle cx="108" cy="89" r="2"/><circle cx="120" cy="89" r="2"/><circle cx="132" cy="89" r="2"/><circle cx="144" cy="89" r="2"/>
<circle cx="72" cy="101" r="2"/><circle cx="84" cy="101" r="2"/><circle cx="96" cy="101" r="2"/><circle cx="108" cy="101" r="2"/><circle cx="120" cy="101" r="2"/><circle cx="132" cy="101" r="2"/><circle cx="144" cy="101" r="2"/>
<circle cx="72" cy="113" r="2"/><circle cx="84" cy="113" r="2"/><circle cx="96" cy="113" r="2"/><circle cx="108" cy="113" r="2"/><circle cx="120" cy="113" r="2"/><circle cx="132" cy="113" r="2"/><circle cx="144" cy="113" r="2"/>
<circle cx="72" cy="125" r="2"/><circle cx="84" cy="125" r="2"/><circle cx="96" cy="125" r="2"/><circle cx="108" cy="125" r="2"/><circle cx="120" cy="125" r="2"/><circle cx="132" cy="125" r="2"/><circle cx="144" cy="125" r="2"/>
<circle cx="72" cy="137" r="2"/><circle cx="84" cy="137" r="2"/><circle cx="96" cy="137" r="2"/><circle cx="108" cy="137" r="2"/><circle cx="120" cy="137" r="2"/><circle cx="132" cy="137" r="2"/><circle cx="144" cy="137" r="2"/>
<circle cx="72" cy="149" r="2"/><circle cx="84" cy="149" r="2"/><circle cx="96" cy="149" r="2"/><circle cx="108" cy="149" r="2"/><circle cx="120" cy="149" r="2"/><circle cx="132" cy="149" r="2"/><circle cx="144" cy="149" r="2"/>
</g>
<!-- CPU chip over socket -->
<rect x="63" y="68" width="94" height="94" rx="4" fill="#D3D1C7" stroke="#888780" stroke-width="1" opacity="0.5"/>
<rect x="68" y="73" width="84" height="84" rx="2" fill="#B4B2A9" stroke="#888780" stroke-width="0.5" opacity="0.7"/>
<!-- triangle indicator -->
<polygon points="68,73 80,73 68,85" fill="#EF9F27" opacity="0.9"/>
<text x="110" y="120" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#2C2C2A" font-weight="500" opacity="0.9">CPU</text>
<text x="110" y="193" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">Pinos na placa-mãe</text>
<text x="110" y="207" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#185FA5">CPU não tem pinos</text>
<!-- Alavanca LGA -->
<rect x="178" y="75" width="10" height="85" rx="3" fill="#888780" stroke="#5F5E5A" stroke-width="0.5"/>
<rect x="188" y="80" width="30" height="8" rx="2" fill="#5F5E5A" stroke="#2C2C2A" stroke-width="0.5"/>
<text x="215" y="120" font-family="sans-serif" font-size="10" fill="#5F5E5A">alavanca</text>
<text x="215" y="132" font-family="sans-serif" font-size="10" fill="#5F5E5A">de retenção</text>
<!-- Triângulo de alinhamento -->
<text x="55" y="200" font-family="sans-serif" font-size="10" fill="#EF9F27">▲ Alinhe os triângulos</text>
<text x="55" y="214" font-family="sans-serif" font-size="10" fill="#888780">dourados CPU ↔ socket</text>
<!-- AM5 AMD -->
<rect x="370" y="20" width="290" height="220" rx="10" fill="#FAECE7" stroke="#993C1D" stroke-width="1"/>
<text x="515" y="45" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#4A1B0C" font-weight="500">Socket AM5 — AMD</text>
<!-- Socket AMD -->
<rect x="405" y="60" width="110" height="110" rx="4" fill="#1a3a1a" stroke="#2d5a2d" stroke-width="1.5"/>
<rect x="415" y="70" width="90" height="90" rx="3" fill="#111" stroke="#5a9e5a" stroke-width="0.5"/>
<!-- CPU AMD com pinos (LGA-like no AM5) -->
<rect x="413" y="68" width="94" height="94" rx="4" fill="#D05538" stroke="#993C1D" stroke-width="1" opacity="0.5"/>
<rect x="418" y="73" width="84" height="84" rx="2" fill="#99563A" stroke="#D85A30" stroke-width="0.5" opacity="0.8"/>
<text x="460" y="120" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#FAECE7" font-weight="500">CPU</text>
<text x="460" y="134" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#F5C4B3">Ryzen</text>
<text x="460" y="193" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#993C1D">AM5: LGA (pinos no socket)</text>
<text x="460" y="207" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#993C1D">AM4: PGA (pinos na CPU)</text>
<!-- Alavanca AMD -->
<rect x="525" y="75" width="10" height="85" rx="3" fill="#888780" stroke="#5F5E5A" stroke-width="0.5"/>
<rect x="535" y="100" width="30" height="8" rx="2" fill="#5F5E5A" stroke="#2C2C2A" stroke-width="0.5"/>
<text x="570" y="107" font-family="sans-serif" font-size="10" fill="#5F5E5A">alavanca</text>
<text x="340" y="255" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Nunca force o processador — se não assentar suavemente, verifique o alinhamento</text>
</svg>

> *Figura 8 — Tipos de socket CPU: LGA (Intel) com pinos na placa-mãe e PGA/AM (AMD) com pinos no processador.*

| Fabricante | Socket | Processadores |
|---|---|---|
| **Intel** | LGA1700 | 12ª a 14ª geração |
| **Intel** | LGA1851 | 15ª geração |
| **AMD** | AM4 | Ryzen 1000 a 5000 |
| **AMD** | AM5 | Ryzen 7000 a 9000 |

> ⚠️ **Importante:** Mesmo com socket compatível, pode ser necessária atualização de **BIOS/UEFI** para suportar novos processadores.

### 6.2 Procedimento de Troca

**Passo a passo — Socket Intel (LGA):**
1. Desconecte o cabo do fan da placa-mãe (conector 4 pinos "CPU_FAN").
2. Remova o cooler conforme o modelo.
3. Levante a alavanca metálica ao lado do socket.
4. Levante a placa de retenção e retire o processador pelas bordas.
5. Instale o novo CPU alinhando o **triângulo dourado** no canto.
6. Baixe a placa de retenção e trave a alavanca.
7. Aplique pasta térmica e reinstale o cooler.

---

## 7. Troca da Fonte de Alimentação

### 7.1 Como Escolher a Fonte Correta

<svg width="100%" viewBox="0 0 680 220" xmlns="http://www.w3.org/2000/svg">
<!-- Fonte box -->
<rect x="20" y="20" width="180" height="120" rx="8" fill="#2C2C2A" stroke="#888780" stroke-width="1.5"/>
<text x="110" y="50" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#D3D1C7" font-weight="500">Fonte ATX</text>
<rect x="30" y="60" width="60" height="40" rx="4" fill="#444441" stroke="#888780" stroke-width="0.5"/>
<text x="60" y="82" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#B4B2A9">grade</text>
<text x="60" y="94" text-anchor="middle" font-family="sans-serif" font-size="9" fill="#B4B2A9">ventilação</text>
<rect x="110" y="65" width="70" height="12" rx="3" fill="#444441" stroke="#888780" stroke-width="0.5"/>
<rect x="110" y="85" width="70" height="12" rx="3" fill="#444441" stroke="#888780" stroke-width="0.5"/>
<rect x="110" y="105" width="70" height="12" rx="3" fill="#444441" stroke="#888780" stroke-width="0.5"/>
<!-- Cabos saindo -->
<!-- ATX 24p -->
<rect x="200" y="30" width="90" height="25" rx="4" fill="#E24B4A" stroke="#A32D2D" stroke-width="0.5"/>
<text x="245" y="46" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#FCEBEB" font-weight="500">ATX 24 pinos</text>
<line x1="200" y1="42" x2="190" y2="72" stroke="#E24B4A" stroke-width="2.5"/>
<text x="295" y="46" font-family="sans-serif" font-size="10" fill="#A32D2D">→ Placa-mãe</text>
<!-- EPS 8p -->
<rect x="200" y="68" width="90" height="25" rx="4" fill="#EF9F27" stroke="#854F0B" stroke-width="0.5"/>
<text x="245" y="84" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#412402" font-weight="500">EPS 8 pinos</text>
<line x1="200" y1="80" x2="190" y2="88" stroke="#EF9F27" stroke-width="2.5"/>
<text x="295" y="84" font-family="sans-serif" font-size="10" fill="#854F0B">→ CPU</text>
<!-- PCIe 6+2 -->
<rect x="200" y="106" width="90" height="25" rx="4" fill="#7F77DD" stroke="#534AB7" stroke-width="0.5"/>
<text x="245" y="122" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#EEEDFE" font-weight="500">PCIe 6+2 pinos</text>
<line x1="200" y1="118" x2="190" y2="107" stroke="#7F77DD" stroke-width="2.5"/>
<text x="295" y="122" font-family="sans-serif" font-size="10" fill="#534AB7">→ GPU</text>
<!-- SATA power -->
<rect x="200" y="143" width="90" height="25" rx="4" fill="#1D9E75" stroke="#085041" stroke-width="0.5"/>
<text x="245" y="159" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#E1F5EE" font-weight="500">SATA power</text>
<line x1="200" y1="155" x2="190" y2="123" stroke="#1D9E75" stroke-width="2.5"/>
<text x="295" y="159" font-family="sans-serif" font-size="10" fill="#085041">→ Drives/SSD</text>
<!-- 80 Plus ratings -->
<rect x="430" y="20" width="230" height="160" rx="10" fill="#F1EFE8" stroke="#B4B2A9" stroke-width="0.5"/>
<text x="545" y="44" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#2C2C2A" font-weight="500">Eficiência 80 Plus</text>
<rect x="445" y="56" width="200" height="18" rx="4" fill="#D3D1C7" stroke="#B4B2A9" stroke-width="0.5"/>
<text x="545" y="69" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#2C2C2A">Standard — 80%</text>
<rect x="445" y="78" width="200" height="18" rx="4" fill="#BA7517" stroke="#854F0B" stroke-width="0.5"/>
<text x="545" y="91" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#FAEEDA">Bronze — ~85%</text>
<rect x="445" y="100" width="200" height="18" rx="4" fill="#EF9F27" stroke="#854F0B" stroke-width="1"/>
<text x="545" y="113" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#412402" font-weight="500">Gold — ~90%  ✅ Recomendado</text>
<rect x="445" y="122" width="200" height="18" rx="4" fill="#B5D4F4" stroke="#185FA5" stroke-width="0.5"/>
<text x="545" y="135" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#042C53">Platinum — ~92%</text>
<rect x="445" y="144" width="200" height="18" rx="4" fill="#378ADD" stroke="#185FA5" stroke-width="0.5"/>
<text x="545" y="157" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#E6F1FB">Titanium — ~94%</text>
<text x="340" y="200" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#888780">Adicione 20–30% de folga ao calcular a potência necessária</text>
</svg>

> *Figura 9 — Conectores da fonte de alimentação ATX. Identifique cada conector antes de desconectar.*

**Certificações de eficiência (80 Plus):**

| Certificação | Eficiência mínima | Recomendação |
|---|---|---|
| Standard | 80% | Uso básico |
| Bronze | ~85% | Uso doméstico |
| Gold | ~90% | ✅ Uso profissional |
| Platinum | ~92% | Servidores |
| Titanium | ~94% | Alta disponibilidade |

**Regra prática para dimensionamento:** Some o consumo de todos os componentes e adicione **20–30% de folga**.

### 7.2 Procedimento de Troca

1. Fotografe todos os cabos conectados antes de desconectar qualquer coisa.
2. Desconecte todos os cabos da fonte dos componentes.
3. Remova os **4 parafusos** na parte traseira do gabinete.
4. Deslize a fonte para fora e instale a nova.
5. Reconecte conforme fotografado:
   - Conector ATX **24 pinos** → placa-mãe
   - Conector EPS **8 pinos** → CPU
   - Conectores **PCIe 6+2** → placa de vídeo
   - Conectores **SATA** → drives

> ⚠️ **Jamais abra** uma fonte de alimentação para reparo. Capacitores internos retêm cargas perigosas mesmo desligada.

---

## 8. Diagnóstico de Problemas Comuns

<svg width="100%" viewBox="0 0 680 320" xmlns="http://www.w3.org/2000/svg">
<defs><marker id="a4" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M2 1L8 5L2 9" fill="none" stroke="context-stroke" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/></marker></defs>
<!-- Início -->
<rect x="240" y="14" width="200" height="36" rx="18" fill="#444441" stroke="#888780" stroke-width="0.5"/>
<text x="340" y="37" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#F1EFE8" font-weight="500">Computador com problema</text>
<line x1="340" y1="50" x2="340" y2="72" stroke="#888780" stroke-width="1" marker-end="url(#a4)"/>
<!-- Decisão 1: Liga? -->
<polygon points="340,72 450,108 340,144 230,108" fill="#FAEEDA" stroke="#854F0B" stroke-width="1"/>
<text x="340" y="112" text-anchor="middle" font-family="sans-serif" font-size="12" fill="#412402">Liga?</text>
<!-- Não liga -->
<line x1="230" y1="108" x2="90" y2="108" stroke="#E24B4A" stroke-width="1" marker-end="url(#a4)"/>
<text x="160" y="100" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">Não</text>
<rect x="20" y="88" width="72" height="40" rx="6" fill="#FCEBEB" stroke="#A32D2D" stroke-width="0.5"/>
<text x="56" y="106" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#791F1F">Checar cabo</text>
<text x="56" y="118" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#791F1F">e fonte</text>
<!-- Sim liga -->
<line x1="340" y1="144" x2="340" y2="166" stroke="#1D9E75" stroke-width="1" marker-end="url(#a4)"/>
<text x="355" y="160" font-family="sans-serif" font-size="10" fill="#0F6E56">Sim</text>
<!-- Decisão 2: Vídeo? -->
<polygon points="340,166 450,202 340,238 230,202" fill="#FAEEDA" stroke="#854F0B" stroke-width="1"/>
<text x="340" y="196" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#412402">Vídeo</text>
<text x="340" y="210" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#412402">normal?</text>
<!-- Sem vídeo -->
<line x1="230" y1="202" x2="90" y2="202" stroke="#E24B4A" stroke-width="1" marker-end="url(#a4)"/>
<text x="160" y="194" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#A32D2D">Não</text>
<rect x="20" y="182" width="72" height="40" rx="6" fill="#FCEBEB" stroke="#A32D2D" stroke-width="0.5"/>
<text x="56" y="200" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#791F1F">Reencaixar</text>
<text x="56" y="212" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#791F1F">RAM / GPU</text>
<!-- Com vídeo -->
<line x1="340" y1="238" x2="340" y2="260" stroke="#1D9E75" stroke-width="1" marker-end="url(#a4)"/>
<text x="355" y="254" font-family="sans-serif" font-size="10" fill="#0F6E56">Sim</text>
<!-- Decisão 3: Lento/travamentos? -->
<polygon points="340,260 460,290 340,318 220,290" fill="#FAEEDA" stroke="#854F0B" stroke-width="1"/>
<text x="340" y="284" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#412402">Lento /</text>
<text x="340" y="298" text-anchor="middle" font-family="sans-serif" font-size="11" fill="#412402">travamentos?</text>
<!-- Sim lento -->
<line x1="460" y1="290" x2="580" y2="290" stroke="#EF9F27" stroke-width="1" marker-end="url(#a4)"/>
<text x="520" y="282" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#854F0B">Sim</text>
<rect x="580" y="270" width="85" height="40" rx="6" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/>
<text x="622" y="289" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#412402">Temp / RAM /</text>
<text x="622" y="301" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#412402">SSD / vírus</text>
<!-- Tudo ok -->
<rect x="220" y="260" width="40" height="30" rx="4" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
<text x="200" y="310" text-anchor="middle" font-family="sans-serif" font-size="10" fill="#888780">Não → OK</text>
</svg>

> *Figura 10 — Fluxograma de diagnóstico de falhas comuns em hardware.*

### 8.1 Tabela de Problemas e Soluções

| Sintoma | Causa Provável | Solução |
|---|---|---|
| Não liga, sem LED | Cabo de energia / Fonte com defeito | Verifique cabos; teste outra fonte |
| Liga mas sem vídeo | RAM mal encaixada / GPU defeituosa | Reencaixe RAM; teste em outro slot |
| Beeps ao ligar | Código de erro de hardware | Consulte manual da placa-mãe |
| Tela azul (BSOD) | Driver, RAM ou superaquecimento | `memtest86`; verifique drivers |
| Reinicia sozinho | Superaquecimento / Fonte fraca | Limpe cooler; verifique temperaturas |
| HD/SSD não detectado | Cabo solto / Drive com defeito | Reencaixe cabos; teste em outro PC |
| Sistema lento | Pouca RAM, disco lento, malware | Upgrade RAM/SSD; antivírus |

### 8.2 Ferramentas de Diagnóstico

**Software — Windows:**
```
Verificar erros no sistema de arquivos:   chkdsk C: /f /r
Verificar arquivos de sistema:            sfc /scannow
Restaurar imagem do sistema:              DISM /Online /Cleanup-Image /RestoreHealth
Visualizar log de eventos:                eventvwr.msc
```

**Software — Linux:**
```bash
sudo smartctl -a /dev/sda          # Saúde do disco (S.M.A.R.T.)
sudo memtester 2G 1                # Teste de memória
watch -n 1 sensors                 # Temperatura em tempo real
journalctl -p err -b               # Erros do último boot
```

---

## 9. Checklist Final de Manutenção

<svg width="100%" viewBox="0 0 680 200" xmlns="http://www.w3.org/2000/svg">
<!-- Segurança -->
<rect x="20" y="20" width="190" height="160" rx="10" fill="#FCEBEB" stroke="#A32D2D" stroke-width="0.5"/>
<text x="115" y="44" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#791F1F" font-weight="500">🔒 Segurança</text>
<text x="36" y="66" font-family="sans-serif" font-size="11" fill="#A32D2D">☐  Desligado e sem cabo</text>
<text x="36" y="86" font-family="sans-serif" font-size="11" fill="#A32D2D">☐  Pulseira ESD</text>
<text x="36" y="106" font-family="sans-serif" font-size="11" fill="#A32D2D">☐  Sem peças soltas</text>
<text x="36" y="126" font-family="sans-serif" font-size="11" fill="#A32D2D">☐  Sem parafusos</text>
<text x="36" y="146" font-family="sans-serif" font-size="11" fill="#A32D2D">☐  Local seco e limpo</text>
<!-- Componentes -->
<rect x="230" y="20" width="210" height="160" rx="10" fill="#FAEEDA" stroke="#854F0B" stroke-width="0.5"/>
<text x="335" y="44" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#633806" font-weight="500">🔧 Componentes</text>
<text x="246" y="66" font-family="sans-serif" font-size="11" fill="#854F0B">☐  RAM encaixada (click)</text>
<text x="246" y="86" font-family="sans-serif" font-size="11" fill="#854F0B">☐  CPU assentada</text>
<text x="246" y="106" font-family="sans-serif" font-size="11" fill="#854F0B">☐  Pasta térmica ok</text>
<text x="246" y="126" font-family="sans-serif" font-size="11" fill="#854F0B">☐  Cooler fixado</text>
<text x="246" y="146" font-family="sans-serif" font-size="11" fill="#854F0B">☐  SSD/HD parafusado</text>
<text x="246" y="166" font-family="sans-serif" font-size="11" fill="#854F0B">☐  GPU encaixada</text>
<!-- Cabos -->
<rect x="460" y="20" width="200" height="160" rx="10" fill="#E1F5EE" stroke="#0F6E56" stroke-width="0.5"/>
<text x="560" y="44" text-anchor="middle" font-family="sans-serif" font-size="13" fill="#085041" font-weight="500">🔌 Cabos</text>
<text x="476" y="66" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  ATX 24p na placa-mãe</text>
<text x="476" y="86" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  EPS 8p na CPU</text>
<text x="476" y="106" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  Cabos SATA</text>
<text x="476" y="126" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  Alimentação drives</text>
<text x="476" y="146" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  PCIe na GPU</text>
<text x="476" y="166" font-family="sans-serif" font-size="11" fill="#0F6E56">☐  Painel frontal</text>
</svg>

> *Figura 11 — Checklist visual de manutenção. Use antes de fechar o gabinete.*

### ✅ Segurança
- [ ] Computador **desligado e desconectado** da tomada
- [ ] Pulseira antiestática **utilizada durante toda a manutenção**
- [ ] Nenhuma ferramenta ou parafuso esquecido dentro do gabinete

### ✅ Componentes
- [ ] Memória RAM **completamente encaixada** (travas fechadas)
- [ ] Processador **assentado corretamente** (sem pinos tortos)
- [ ] Pasta térmica **aplicada** (tamanho de ervilha)
- [ ] Cooler **firmemente fixado** e cabo do fan conectado
- [ ] SSD/HD **parafusado** ou encaixado no slot M.2
- [ ] Placa de vídeo **encaixada** e presa com parafuso

### ✅ Cabos
- [ ] Conector ATX **24 pinos** conectado à placa-mãe
- [ ] Conector **EPS 8 pinos** da CPU conectado
- [ ] Cabos **SATA** de dados conectados
- [ ] Cabos de alimentação nos drives conectados
- [ ] Cabos do painel frontal (Power, Reset, LEDs) reconectados

### ✅ Verificação Pós-Montagem
- [ ] POST ocorre normalmente ao ligar
- [ ] BIOS/UEFI detecta todos os componentes
- [ ] Temperaturas verificadas nos primeiros 15 min de uso

---

## 10. Referências e Leituras Complementares

### 📚 Material Acadêmico

- TANENBAUM, Andrew S.; AUSTIN, Todd. **Organização Estruturada de Computadores**. 6. ed. Pearson, 2013.
- STALLINGS, William. **Arquitetura e Organização de Computadores**. 10. ed. Pearson, 2017.
- MORIMOTO, Carlos E. **Hardware, o Guia Definitivo**. GDH Press, 2010.

### 🛠️ Ferramentas Online

| Ferramenta | URL | Uso |
|---|---|---|
| Intel ARK | ark.intel.com | Especificações de CPUs Intel |
| AMD Products | amd.com/pt/products | Especificações AMD |
| PCPartPicker | pcpartpicker.com | Verificação de compatibilidade |
| CPU-Z | cpuid.com | Info detalhada do hardware |
| CrystalDiskInfo | crystalmark.info | Saúde de HDs e SSDs |

### 🏆 Atividades Práticas Sugeridas

**Atividade 1 — Inventário de Hardware:** Instale o CPU-Z e documente todos os componentes de um computador de laboratório. Entregável: relatório com capturas de tela e análise.

**Atividade 2 — Manutenção Preventiva:** Realize limpeza interna completa com registro fotográfico antes/depois. Meça temperaturas antes e após a manutenção.

**Atividade 3 — Diagnóstico de Falhas:** O professor induzirá falhas propositais (RAM mal encaixada, cabo SATA desconectado). Identifique, formule hipóteses e documente o processo de troubleshooting.

---

> **📌 Nota Importante:** Este material é de uso didático. Em ambientes corporativos, consulte sempre a política de manutenção da organização. A garantia de equipamentos pode ser invalidada por manutenção não autorizada.

---

*Material desenvolvido para a disciplina de Infraestrutura de TI — Bacharelado em Sistemas de Informação | 2026*
