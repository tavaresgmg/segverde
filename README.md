# SegVerde

Protótipo em React para acompanhar a origem de um lote agrícola. A equipe conquistou o **3º lugar no Desafio AgroStartup 2025**.

[Abrir a demonstração](https://tavaresgmg.github.io/segverde/) · [Ver a premiação](https://gtechgo.com/sobre/#momentos) · [Execução local](#execução-local)

[![Telas da fazenda, da lista de lotes e do histórico de um lote de tomate](docs/images/overview.webp)](https://tavaresgmg.github.io/segverde/)

## Experimente no celular

1. Abra a [fazenda de demonstração](https://tavaresgmg.github.io/segverde/) e confira os lotes ativos.
2. Em **Lotes**, abra **Tomate Santa Clara** para acompanhar as atividades em ordem cronológica.
3. Volte ao início e abra **Novo Lote** para explorar o cadastro. O caderno de campo reúne os registros de manejo.

O protótipo usa [dados de exemplo](src/data/mockData.js). Os indicadores, as respostas do assistente e os registros de blockchain são simulações. O aplicativo não certifica a origem ou a conformidade de produtos reais.

## Guia do código

| Parte | Implementação |
| --- | --- |
| Navegação | [MainApp.js](src/components/MainApp.js) seleciona a tela atual. |
| Estado | [AppContext.js](src/contexts/AppContext.js) compartilha dados e ações entre as telas. |
| Histórico | [DetalheLoteScreen.js](src/screens/DetalheLoteScreen.js) mostra os registros de cada lote. |
| Cadastro | [NovoLoteScreen.js](src/screens/NovoLoteScreen.js) organiza o formulário em etapas. |
| PWA | [service-worker.js](src/service-worker.js) configura o cache com Workbox. |

## Execução local

Com Node.js e npm instalados, execute os comandos abaixo.

```sh
git clone https://github.com/tavaresgmg/segverde.git
cd segverde
npm ci
npm start
```

Use `npm test` para abrir o executor de testes e `npm run build` para gerar a versão estática na pasta `build/`.

[Experiência em dispositivos móveis](MOBILE_EXPERIENCE.md) · [Ícones](ICONES_SEGVERDE.md) · [Guilherme Tavares](https://github.com/tavaresgmg)
