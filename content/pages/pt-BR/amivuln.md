---
title: "amivuln: quais CVEs afetam este Linux"
description: "A amivuln verifica um pacote, um arquivo, um contêiner ou um host Linux inteiro em busca de CVEs conhecidos, considerando os backports da distribuição. Livre, de código aberto, sem telemetria."
updated: 2026-12-28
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

- **Backports considerados.** Quem decide é o status da distribuição. Os dados do projeto original só entram onde ela não diz nada ou fala de outro build (CVEs que o Alpine não corrigiu e falhas trazidas por um rebase no RHEL), e o resultado indica quando.
- **CVEs em aberto aparecem.** Quando a distribuição lista um CVE ainda sem correção, ele é informado assim.
- **Sem falso "tudo certo".** Se uma fonte de dados falha, o resultado diz que está incompleto e o comando termina com erro.
- **Prioridades.** CISA KEV e EPSS mostram o que está sendo explorado e quais atualizações removem mais risco.
- **Hosts, contêineres e listas.** Pacotes instalados, contêineres podman e docker, SBOMs, listas de pacotes, bancos offline.
- **Feita para automação.** JSON com schema publicado, SARIF, CycloneDX, OpenVEX, códigos de saída estáveis e uma GitHub Action.
- **Privada.** Sem conta e sem telemetria. São enviados nomes de pacotes, versões e identificadores de CVEs e avisos, nada que identifique o host.

## Distribuições suportadas

Fedora, Arch Linux, Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, Debian, Ubuntu, Alpine, openSUSE e Gentoo. O que cada uma oferece varia: os resultados do Fedora, do RHEL 10 e do Rocky Linux 10 são um limite inferior, e os do AlmaLinux 10 são sempre incompletos. [Veja os detalhes da sua distribuição](/amivuln/pt/sources.html).

## Qual é a precisão

Medido em 28/12/2026 em curl, OpenSSL e glibc ou musl, em seis distribuições, contra um gabarito montado a partir dos avisos dos projetos originais e dos pacotes-fonte das distribuições. É uma amostra pequena, não uma afirmação sobre todos os pacotes.

| Imagens | amivuln: encontrados, falsos, perdidos | Grype | Trivy |
| --- | --- | --- | --- |
| Debian 12.0, Rocky Linux 9.3, Ubuntu 24.04, Alpine 3.22 e AlmaLinux 9.5 (543 CVEs) | 525, 58, 18 | 525, 154, 18 | 428, 130, 115 |
| Fedora 44 (152 CVEs) | 88, 1, 64 | 42, 0, 110 | sem dados de Fedora |

Duas ressalvas. A redução de falsos positivos em relação ao Grype vem do OpenSSL no Rocky e no AlmaLinux e é em parte consequência do método: a amivuln e o gabarito leem as mesmas faixas de versões do projeto original. E os dados do Alpine sobre curl e OpenSSL têm a mesma origem do gabarito. Esses números são da amivuln 1.12.0. [Método, números e limites](/amivuln/benchmark.html).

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
