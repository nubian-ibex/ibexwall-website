---
title: "amivuln: quais CVEs afetam este Linux"
description: "A amivuln verifica um pacote, um arquivo, um contêiner ou um host Linux inteiro em busca de CVEs conhecidos, considerando os backports da distribuição. Livre, de código aberto, sem telemetria."
updated: 2026-12-27
---

O número da versão não diz se você está vulnerável: as distribuições corrigem falhas de segurança sem mudar a versão do projeto original. A amivuln consulta os dados de segurança da própria distribuição, por isso não aponta o que já foi corrigido e mostra o que ainda não tem correção.

<div class="cta"><a class="btn" href="/amivuln/pt/installation.html">Instalar a amivuln</a> <a class="btn ghost" href="https://github.com/nubian-ibex/amivuln">Código no GitHub</a></div>

## Um comando

```console
$ amivuln pcre2 --format detail
pcre2 10.47-1.fc44.1 (Fedora 44)
  CRITICAL 0   HIGH 8   MEDIUM 0   LOW 0   KEV 0   EPSS max 0.00
  Fixed in: 10.49-1.fc44  (dnf upgrade pcre2)
  Affected:
    CVE-2026-103111  HIGH   fix: 10.49-1.fc44  EPSS 0.00
    ...
result: complete
```

## O que você recebe

- **Backports considerados.** Quem decide é o status da distribuição, nunca um intervalo de versões do projeto original.
- **CVEs em aberto aparecem.** Quando a distribuição lista um CVE ainda sem correção, ele é informado assim.
- **Sem falso "tudo certo".** Se uma fonte de dados falha, o resultado diz que está incompleto e o comando termina com erro.
- **Prioridades.** CISA KEV e EPSS mostram o que está sendo explorado e quais atualizações removem mais risco.
- **Hosts, contêineres e listas.** Pacotes instalados, contêineres podman e docker, SBOMs, listas de pacotes, bancos offline.
- **Feita para automação.** JSON com schema publicado, SARIF, CycloneDX, OpenVEX, códigos de saída estáveis e uma GitHub Action.
- **Privada.** Sem conta e sem telemetria. Para consultar um pacote, só o ecossistema, o nome e a versão são enviados.

## Distribuições suportadas

Fedora, Arch Linux, Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, Debian, Ubuntu, Alpine, openSUSE e Gentoo. O que cada uma oferece varia: os resultados do Fedora, do RHEL 10 e do Rocky Linux 10 são um limite inferior, e os do AlmaLinux 10 são sempre incompletos. [Veja os detalhes da sua distribuição](/amivuln/pt/sources.html).

## Qual é a precisão

Medido em 27/12/2026 em curl, OpenSSL e glibc ou musl, contra um gabarito montado a partir dos avisos dos projetos originais e dos pacotes-fonte das distribuições. É uma amostra pequena, não uma afirmação sobre todos os pacotes.

| Imagens | amivuln: encontrados, falsos, perdidos | Grype | Trivy |
| --- | --- | --- | --- |
| Debian 12.0 e Rocky Linux 9.3 (218 CVEs) | 214, 57, 4 | 214, 57, 4 | 187, 56, 31 |
| Ubuntu 24.04, Alpine 3.22 e AlmaLinux 9.5 (329 CVEs) | 267, 98, 62 | 315, 97, 14 | 242, 74, 87 |

No segundo conjunto a amivuln ainda perde mais CVEs que o Grype, principalmente porque o Alpine não lista CVEs que ainda não têm correção; a saída informa isso. Os números de Ubuntu e AlmaLinux são das correções publicadas na amivuln 1.10.2, os de Alpine, da 1.10.0. [Método, números e limites](/amivuln/benchmark.html).

O projeto tem um único mantenedor e ainda não passou por uma revisão de segurança independente.

## Documentação

- [Início rápido](/amivuln/pt/quickstart.html)
- [Guia de uso](/amivuln/pt/guide.html)
- [Referência de comandos](/amivuln/pt/reference.html)
- [Fontes de dados](/amivuln/pt/sources.html)
- [Schema JSON](/amivuln/pt/json-schema.html)
- [Falsos positivos e outras dúvidas](/amivuln/pt/faq.html)

## Projeto

- [Releases](https://github.com/nubian-ibex/amivuln/releases): binários estáticos e pacotes .deb, .rpm, .apk e Arch, com checksums e atestações
- [GitHub Action](https://github.com/nubian-ibex/amivuln-action)
- [Roadmap](/amivuln/roadmap.html)
- [Relatar uma vulnerabilidade na amivuln](https://github.com/nubian-ibex/amivuln/security/policy)

A amivuln é software livre, sob a licença MIT ou Apache-2.0.
