# garmin-watchfaces
Adoro esportes e tenho um relógio garmin para consultar métricas, o único problema era que eu não achava mostradores de relógio estéticos e funcionais. Resolvi fazer meus próprios com programação em Monkey C.
# Garmin Watchfaces — Design, Monkey C & Monetização

Coleção de mostradores (watchfaces) comerciais desenvolvidos para smartwatches Garmin usando **Monkey C**, **Connect IQ SDK** e monetização via **KiezelPay** — do conceito visual à publicação em loja, passando por compatibilidade multi-dispositivo e proteção de telas AMOLED.

> **Nota sobre o código-fonte:** como ambos os aplicativos são produtos comerciais pagos com verificação de licença via KiezelPay, o código de produção e os arquivos de assinatura permanecem em repositório privado. Este repositório reúne a documentação de produto, especificações técnicas e o processo de desenvolvimento assistido por IA.

---

## 1. Clean Geometry (anteriormente Bauhaus)

<img width="681" height="678" alt="Captura de tela 2026-12-03 110527" src="https://github.com/user-attachments/assets/1bf64fc3-31b6-4ceb-a931-e7c1f3395d61" />


Mostrador híbrido minimalista inspirado na estética Bauhaus, com paleta em tom creme e leitura rápida para customização direto no pulso.

- **Loja oficial:** [Clean Geometry na Garmin Connect IQ Store](https://apps.garmin.com/apps/995fdc37-6f93-4ff4-bfcb-a65dcd66374d)
- **Modelo comercial:** licença única de **US$ 2,00** via KiezelPay, com período de teste gratuito (**1 dia**).
- **Recursos e detalhes técnicos:**
  - Modos claro e escuro, com exibição híbrida (analógico + digital) e alternância entre **12h e 24h**.
  - Tipografia customizada via **BMFont64**.
  - Indicadores de **bateria** e **frequência cardíaca**.
  - **Proteção contra burn-in** específica para telas AMOLED.
  - Customização direta no relógio e manifesto configurado para **38 modelos Garmin** (incluindo séries Venu, Fenix 8, Forerunner, Epix e Marq).

---

## 2. Frogs are Cool

<img width="351" height="335" alt="Captura de tela 2026-12-01 082711" src="https://github.com/user-attachments/assets/afc8fcdf-715a-46a3-9855-bf68f70e1907" />


Watchface autoral publicado na Connect IQ Store com arte preparada para fundo preto e fluxo completo de licenciamento e teste temporário.

- **Loja oficial:** [Frogs are Cool na Garmin Connect IQ Store](https://apps.garmin.com/apps/31df26e3-0ce1-43a3-ad58-6cb10becefd5)
- **Modelo comercial:** licença única de **US$ 1,49** via KiezelPay, com **18 horas de teste gratuito**.
- **Detalhes técnicos:** desenvolvido inicialmente para o **Venu 3S** e expandido para mais modelos Garmin, com fonte **Caprasimo** e ícones proporcionais de bateria e coração desenhados diretamente no código.

---

## Stack e Uso de IA no Desenvolvimento
- **Ambiente e tecnologias:** VS Code, **Monkey C** (Connect IQ SDK), BMFont64, gestão de manifesto XML 1.0 multi-dispositivo e integração de pagamentos/licenciamento com **KiezelPay** (`KPayClock`).
- **Fluxo assistido por IA:** uso de IA generativa para acelerar a escrita e depuração em Monkey C (linguagem de nicho fora da stack web tradicional), resolver conflitos de XML/manifesto, tipos booleanos, ícones de inicialização e bugs entre modo claro/escuro e formatos 12h/24h, além de estruturar a lógica de proteção AMOLED.
- **Foco de produto:** demonstra o ciclo completo de criação e distribuição — design visual, engenharia adaptada a restrições de hardware/bateria, integração de checkout e publicação na loja da Garmin.
