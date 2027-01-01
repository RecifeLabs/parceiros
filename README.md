# Recife Labs — parceiros e conteúdo

Este repositório reúne páginas estáticas de projetos parceiros e conteúdo editorial da [Recife Labs](https://labs.recife.br). As páginas são feitas com HTML e CSS, sem etapa de build.

## Conteúdo

### Nuvem de Algodão

Landing page do parceiro Nuvem de Algodão, com informações sobre serviços, orçamento e contato:

- [Página do projeto](./nuvem-de-algodao/index.html)
- [Site da Nuvem de Algodão](https://nuvemdealgodaope.com.br)
- [Instagram](https://www.instagram.com/nuvemdealgodaope/)

### Série de newsletters e posts para LinkedIn

O [catálogo de episódios](./postagens-linkedin/index.html) apresenta dez histórias sobre desafios de tecnologia em empresas. Cada card abre uma página com a ilustração, o conteúdo da newsletter e o texto preparado para publicação no LinkedIn.

| Episódio | Tema | Página |
| --- | --- | --- |
| 01 | Limite de armazenamento e e-mails devolvidos | [Abrir](./postagens-linkedin/01-email-travado-15gb.html) |
| 02 | Backup e proteção de dados | [Abrir](./postagens-linkedin/02-perda-de-arquivos-sem-backup.html) |
| 03 | E-mail pessoal e profissionalismo | [Abrir](./postagens-linkedin/03-email-gratuito-pessoal-profissionalismo.html) |
| 04 | Desempenho e disponibilidade do site | [Abrir](./postagens-linkedin/04-site-lento-fora-do-ar.html) |
| 05 | Atendimento por WhatsApp e CRM | [Abrir](./postagens-linkedin/05-atendimento-manual-whatsapp.html) |
| 06 | Planilhas descentralizadas | [Abrir](./postagens-linkedin/06-planilhas-descentralizadas-erro.html) |
| 07 | Phishing, senhas e gestão de acessos | [Abrir](./postagens-linkedin/07-phishing-senhas-fracas.html) |
| 08 | Renovação de domínio | [Abrir](./postagens-linkedin/08-dominio-vencido-site-email-parados.html) |
| 09 | Acessos de ex-colaboradores | [Abrir](./postagens-linkedin/09-ex-funcionario-com-acesso.html) |
| 10 | Integração entre WhatsApp, planilhas e ERP | [Abrir](./postagens-linkedin/10-falta-de-integracao-vendas-erp.html) |

As páginas dos episódios incluem links para voltar ao catálogo e avançar ou retornar na série. O botão de compartilhamento abre o LinkedIn usando a URL da página atual.

## SEO e identidade visual

O catálogo e cada episódio têm título e descrição próprios, URL canônica, metadados Open Graph e Twitter Card e dados estruturados JSON-LD. O catálogo descreve os dez episódios como uma coleção; cada página individual descreve seu artigo.

A logo oficial da Recife Labs é servida localmente em WebP e funciona como link para o site da Recife Labs. As imagens dos cards são carregadas sob demanda.

As URLs canônicas da série usam o caminho `https://labs.recife.br/parceiros/postagens-linkedin/`. A publicação precisa servir os arquivos nesse endereço para que os links canônicos e o compartilhamento público apontem para páginas acessíveis.

## Visualização local

Na raiz do repositório, inicie um servidor estático:

```bash
python3 -m http.server 8000
```

Depois, abra `http://localhost:8000/postagens-linkedin/` no navegador. A navegação entre páginas funciona localmente; para compartilhar publicamente no LinkedIn, use a versão publicada no domínio.

## Adicionar um episódio

1. Crie a página HTML e a imagem do episódio dentro de `postagens-linkedin/`.
2. Adicione um card correspondente em `postagens-linkedin/index.html`.
3. Atualize os links de episódio anterior/próximo e o indicador de posição da série nas páginas.
4. Inclua título, descrição, URL canônica, metadados sociais e dados estruturados próprios.
5. Confirme que a nova página e seus assets estão disponíveis no endereço público da série.

## Estrutura

```text
.
├── LICENSE
├── README.md
├── nuvem-de-algodao/
│   ├── index.html
│   └── nuvemdealgodaope-logo.png
└── postagens-linkedin/
    ├── index.html
    ├── recife-labs-logo.webp
    ├── 01–10: páginas HTML dos episódios
    └── 01–10: imagens dos episódios
```
