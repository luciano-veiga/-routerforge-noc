# ⚡ RouterForge NOC

### Gerador de Configuração MikroTik com Failover Automático

[![Live Demo](https://img.shields.io/badge/DEMO-Acessar%20Agora-00e676?style=for-the-badge&logo=github)](https://luciano-veiga.github.io/mikrotik-failover-generator/)
[![Free](https://img.shields.io/badge/USO-100%25%20Gratuito-00b8d9?style=for-the-badge)](https://luciano-veiga.github.io/mikrotik-failover-generator/)
[![RouterOS](https://img.shields.io/badge/RouterOS-v7%20Ready-ff6d00?style=for-the-badge)](https://luciano-veiga.github.io/mikrotik-failover-generator/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-lucianoveiga--ti-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/lucianoveiga-ti)

---

## Interface

Tema visual inspirado no **WinBox** (o utilitário oficial de gerenciamento MikroTik): barra de título, menu, árvore de navegação lateral e painéis no estilo clássico do Windows/RouterOS.

![RouterForge NOC - Tema WinBox](docs/screenshot-winbox-theme.png)

---

## O que é?

**RouterForge NOC** é uma ferramenta web gratuita que gera scripts `.rsc` prontos para MikroTik com configuração completa de **failover automático** entre até 3 links WAN — sem precisar decorar sintaxe, sem erros de digitação, sem perda de tempo.

Você preenche o formulário. A ferramenta entrega o script. Você cola no terminal. Pronto.

---

## Demo ao vivo

> Acesse diretamente pelo navegador, sem instalar nada: **[https://luciano-veiga.github.io/mikrotik-failover-generator/](https://luciano-veiga.github.io/mikrotik-failover-generator/)**

---

## O que a ferramenta gera?

Ao clicar em **Gerar Configuração**, o script `.rsc` produzido inclui:

- Address-list da rede LAN
- VLANs (se configuradas)
- Clientes PPPoE, DHCP ou IP Fixo por link
- Rotas recursivas com `check-gateway=ping` e distâncias automáticas (1, 2, 3)
- NAT Masquerade para todos os links WAN
- Regras de Firewall Filter com FastTrack
- DHCP Server com pool calculado automaticamente
- Netwatch com scripts de log para cada link
- QoS (Simple Queue) opcional por link
- Hardening básico: desabilita FTP, Telnet, SSH, WWW, API
- NTP com servidores brasileiros (`a.ntp.br`, `b.ntp.br`)
- Identity e timezone configurados (`America/Sao_Paulo`)

---

## Funcionalidades do formulário

| Recurso             | Detalhe                                                               |
| ------------------- | --------------------------------------------------------------------- |
| Interface WAN       | Dropdown com Ethernet, SFP, Wireless, LTE, Bridge + campo livre       |
| Tipo de conexão     | PPPoE, DHCP Client ou IP Fixo (Static)                                |
| VLAN por link       | ID 1-4094, criada automaticamente sobre a interface                   |
| IP de Monitoramento | Cloudflare, Google, Quad9, OpenDNS ou IP personalizado                |
| Operadora           | Campo de texto livre — digite o nome de qualquer operadora            |
| Backup-2            | Terceiro link opcional, adicionado dinamicamente                      |
| LAN                 | Rede CIDR com gateway e pool DHCP calculados automaticamente          |
| QoS                 | Simple Queue com download e upload separados                          |
| Download            | Exporta `.rsc` (importável direto no RouterOS) ou `.txt`              |

---

## Como usar

**1.** Acesse a ferramenta pelo link da demo acima

**2.** Preencha os dados de cada link WAN (Principal obrigatório, Backup-1 obrigatório, Backup-2 opcional)

**3.** Configure a rede LAN e, se quiser, habilite o QoS

**4.** Clique em **Gerar Configuração**

**5.** Faça o download do `.rsc` e importe no MikroTik:

```
# Via terminal Winbox / SSH
/import file-name=nome-do-arquivo.rsc
```

---

## Estrutura do repositório

```
mikrotik-failover-generator/
├── index.html       # Aplicação completa (single file, sem dependências externas)
├── docs/
│   └── screenshot-winbox-theme.png
└── README.md        # Este arquivo
```
> Toda a lógica roda no navegador. Nenhum dado é enviado para servidor.
> Zero dependências de backend. Zero cookies. Zero rastreamento.

---

## Tecnologias

- HTML5 + CSS3 puro (sem frameworks)
- JavaScript vanilla
- Fontes do sistema (Segoe UI / Tahoma) — sem dependências externas de fontes
- Visual inspirado no WinBox, o utilitário oficial de gerenciamento MikroTik

---

## Compatibilidade

| RouterOS          | Suporte                            |
| ----------------- | ---------------------------------- |
| v7.x              | Completo                           |
| v6.49 (long-term) | Compatível na maioria dos comandos |
| v6 < 6.49         | Não garantido                      |

---

## Contribuindo

Encontrou um bug ou quer sugerir uma operadora, interface ou funcionalidade?

Abra uma [Issue](https://github.com/luciano-veiga/mikrotik-failover-generator/issues) ou envie um [Pull Request](https://github.com/luciano-veiga/mikrotik-failover-generator/pulls). Toda contribuição é bem-vinda.

---

## Licença

Este projeto é **gratuito e de uso livre**. Pode usar, copiar, modificar e distribuir à vontade — créditos são sempre apreciados, mas não obrigatórios.

---

Desenvolvido por **Luciano Veiga**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-lucianoveiga--ti-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/lucianoveiga-ti) [![GitHub](https://img.shields.io/badge/GitHub-luciano--veiga-333?style=flat-square&logo=github)](https://github.com/luciano-veiga)

*Network Infrastructure & Cloud Manager — 20+ anos em redes, ISP e AWS*
