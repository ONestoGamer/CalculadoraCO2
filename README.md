<div align="center">

# 🌿 EcoTrip — Calculadora de Emissão de CO₂

Aplicação web para estimar e comparar as emissões de dióxido de carbono geradas por diferentes meios de transporte.

![HTML5](https://img.shields.io/badge/HTML5-Estrutura-E34F26?style=for-the-badge\&logo=html5\&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Estilização-1572B6?style=for-the-badge\&logo=css3\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Lógica-F7DF1E?style=for-the-badge\&logo=javascript\&logoColor=000)
![Acessibilidade](https://img.shields.io/badge/Acessibilidade-HTML_Semântico-005A9C?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Protótipo_funcional-success?style=for-the-badge)

</div>

---

## 📌 Sobre o projeto

A **EcoTrip** é uma calculadora web de emissões de CO₂ desenvolvida para estimar o impacto ambiental de viagens realizadas com diferentes meios de transporte.

O usuário informa:

* cidade de origem;
* cidade de destino;
* distância percorrida;
* meio de transporte utilizado.

A aplicação calcula a quantidade estimada de CO₂ emitida durante o trajeto e apresenta comparações entre diferentes opções de transporte.

O projeto possui finalidade educacional e busca demonstrar como programação, sustentabilidade e visualização de dados podem ser combinadas em uma aplicação web simples.

---

## 🎯 Objetivos

Os principais objetivos do projeto são:

* estimar emissões de CO₂ por viagem;
* comparar meios de transporte;
* incentivar escolhas de menor impacto ambiental;
* praticar HTML semântico;
* aplicar acessibilidade em formulários;
* organizar CSS com convenção BEM;
* modularizar a lógica JavaScript;
* trabalhar com dados de rotas;
* realizar cálculos e comparações;
* apresentar resultados de forma clara.

---

## ✨ Funcionalidades

A aplicação permite:

* selecionar cidade de origem;
* selecionar cidade de destino;
* preencher a distância automaticamente;
* inserir a distância manualmente;
* escolher o meio de transporte;
* calcular a emissão estimada;
* comparar todos os meios disponíveis;
* calcular a economia em relação ao carro;
* estimar créditos de carbono;
* estimar o valor dos créditos;
* exibir resultados em cards;
* ordenar os transportes pela menor emissão.

---

## 🚲 Meios de transporte

Os meios atualmente disponíveis são:

| Transporte | Identificador |
| ---------- | ------------- |
| Bicicleta  | `bicycle`     |
| Carro      | `car`         |
| Ônibus     | `bus`         |
| Caminhão   | `truck`       |

---

## 🧮 Como o cálculo funciona

A emissão é calculada utilizando:

```text
Emissão de CO₂ = Distância × Fator de emissão
```

Exemplo conceitual:

```text
Distância: 100 km
Fator do carro: 0,12 kg de CO₂ por km

Emissão:
100 × 0,12 = 12 kg de CO₂
```

A função principal recebe a distância e o meio de transporte:

```javascript
calculateEmission(distanceKm, transportMode)
```

O resultado é arredondado para duas casas decimais.

---

## 📊 Fatores utilizados

A configuração atual do projeto utiliza os seguintes valores:

| Transporte | Fator utilizado |
| ---------- | --------------: |
| Bicicleta  |     0 kg CO₂/km |
| Carro      |  0,12 kg CO₂/km |
| Ônibus     | 0,089 kg CO₂/km |
| Caminhão   |  0,96 kg CO₂/km |

Esses valores estão centralizados no arquivo:

```text
Calculadora_EcoTrip/js/config.js
```

> Os fatores possuem caráter demonstrativo. Para uso científico, institucional ou comercial, devem ser substituídos por dados documentados de fontes confiáveis e adequados ao contexto analisado.

---

## 🔄 Fluxo da aplicação

```mermaid
flowchart TD
    A[Usuário informa origem] --> B[Usuário informa destino]
    B --> C{Rota cadastrada?}
    C -->|Sim| D[Preencher distância]
    C -->|Não| E[Solicitar distância manual]
    D --> F[Selecionar transporte]
    E --> F
    F --> G[Calcular emissão]
    G --> H[Comparar transportes]
    H --> I[Calcular economia]
    I --> J[Estimar créditos de carbono]
    J --> K[Exibir resultados]
```

---

## 🗺️ Rotas e distâncias

As cidades disponíveis são carregadas dinamicamente pelo JavaScript.

O campo de origem e destino utiliza:

```html
<datalist id="cities-list"></datalist>
```

O objeto de configuração consulta o banco local de rotas e preenche o `datalist`.

Quando uma rota é encontrada:

* a distância é preenchida;
* o campo fica somente para leitura;
* uma mensagem de confirmação é apresentada.

Quando a rota não existe:

* o campo é liberado;
* o usuário pode informar a distância;
* a interface comunica que a rota não foi encontrada.

---

## 📈 Comparação entre transportes

A aplicação calcula a emissão de todos os transportes disponíveis e utiliza o carro como referência.

A comparação calcula:

```text
percentual = emissão do transporte ÷ emissão do carro × 100
```

Depois, os resultados são ordenados da menor para a maior emissão.

Isso permite visualizar rapidamente qual alternativa possui menor impacto estimado.

---

## 🌱 Economia de CO₂

A economia é calculada comparando a emissão escolhida com uma emissão de referência:

```text
CO₂ economizado = emissão de referência − emissão atual
```

O percentual de economia é:

```text
percentual = CO₂ economizado ÷ emissão de referência × 100
```

Exemplo:

```text
Emissão do carro: 12 kg
Emissão do ônibus: 8,9 kg

Economia: 3,1 kg de CO₂
```

---

## ♻️ Créditos de carbono

A configuração considera:

```text
1 crédito de carbono = 1.000 kg de CO₂
```

O cálculo utilizado é:

```text
Créditos necessários = emissão em kg ÷ 1.000
```

A aplicação também estima uma faixa de preço em reais utilizando os valores mínimo e máximo configurados.

> Essa estimativa é apenas educacional. O mercado de créditos de carbono possui metodologias, padrões, certificações, preços e regras próprias.

---

## 🧱 Arquitetura do frontend

```mermaid
flowchart LR
    A[index.html] --> B[routes-data.js]
    A --> C[config.js]
    A --> D[calculadora.js]
    A --> E[ui.js]
    A --> F[app.js]

    B --> G[Rotas e cidades]
    C --> H[Fatores e configurações]
    D --> I[Cálculos]
    E --> J[Renderização]
    F --> K[Eventos e inicialização]
```

---

## 🛠️ Tecnologias utilizadas

| Tecnologia         | Aplicação                          |
| ------------------ | ---------------------------------- |
| HTML5              | Estrutura da interface             |
| CSS3               | Layout, responsividade e aparência |
| JavaScript         | Regras, cálculos e interação       |
| Git                | Controle de versão                 |
| GitHub             | Hospedagem do código               |
| GitHub Copilot     | Apoio ao desenvolvimento           |
| Visual Studio Code | Ambiente de desenvolvimento        |

---

## ♿ Acessibilidade

O projeto utiliza algumas práticas importantes:

* HTML semântico;
* elementos `label`;
* associação entre rótulos e campos;
* campos obrigatórios;
* textos auxiliares;
* botões reais;
* seleção de transporte com `radio`;
* organização lógica do formulário.

Uma evolução recomendada é adicionar:

```html
aria-live="polite"
```

diretamente às áreas que recebem resultados dinâmicos.

Exemplo:

```html
<section
    id="results"
    class="results hidden"
    aria-live="polite"
>
</section>
```

---

## 🎨 Organização do CSS

O projeto utiliza classes inspiradas na metodologia BEM.

Exemplos:

```css
.header__title
.form-group__input
.transport-grid__option
.results__card
.results__card--highlight
```

Esse padrão ajuda a:

* identificar componentes;
* reduzir conflitos;
* compreender modificadores;
* manter o CSS organizado;
* facilitar futuras refatorações.

---

## 📁 Estrutura do projeto

```text
CalculadoraCO2/
│
├── Calculadora_EcoTrip/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   ├── routes-data.js
│   │   ├── config.js
│   │   ├── calculadora.js
│   │   ├── ui.js
│   │   └── app.js
│   │
│   ├── index.html
│   └── README.md
│
└── README.md
```

---

## 🚀 Como executar

### Opção 1 — Abrir diretamente

Clone o repositório:

```bash
git clone https://github.com/ONestoDev/CalculadoraCO2.git
```

Acesse a pasta:

```bash
cd CalculadoraCO2/Calculadora_EcoTrip
```

Abra:

```text
index.html
```

---

### Opção 2 — Live Server

No Visual Studio Code:

1. Instale a extensão Live Server.
2. Abra a pasta `Calculadora_EcoTrip`.
3. Clique com o botão direito em `index.html`.
4. Selecione `Open with Live Server`.

---

### Opção 3 — Servidor Python

Dentro da pasta do projeto:

```bash
python -m http.server 8000
```

Acesse no navegador:

```text
http://localhost:8000
```

---

## 🧪 Exemplo de uso

Considere:

```text
Origem: Aracaju
Destino: Maceió
Distância: 280 km
Transporte: Carro
```

Com o fator atual do carro:

```text
280 × 0,12 = 33,6 kg de CO₂
```

Resultado estimado:

```text
Emissão da viagem: 33,6 kg de CO₂
```

O valor real dependerá da distância cadastrada e dos fatores definidos no projeto.

---

## ⚠️ Limitações atuais

A aplicação possui algumas limitações importantes:

* utiliza fatores fixos;
* não considera o modelo do veículo;
* não considera combustível;
* não considera ocupação do veículo;
* não considera trânsito;
* não considera peso da carga;
* não considera trajeto real;
* utiliza um banco local de rotas;
* não possui integração com mapas;
* não possui backend;
* não armazena histórico;
* não possui testes automatizados;
* não apresenta fontes dos fatores utilizados;
* não representa um inventário oficial de carbono.

---

## 🔐 Validação necessária

Antes dos cálculos, a aplicação deve garantir que:

* a distância seja numérica;
* a distância seja maior que zero;
* exista um transporte selecionado;
* o fator de emissão exista;
* origem e destino sejam diferentes;
* campos obrigatórios estejam preenchidos.

Uma validação defensiva para o cálculo seria:

```javascript
calculateEmission(distanceKm, transportMode) {
    const distance = Number(distanceKm);
    const factor = CONFIG.EMISSION_FACTORS[transportMode];

    if (!Number.isFinite(distance) || distance <= 0) {
        throw new Error(
            "A distância deve ser um número maior que zero."
        );
    }

    if (!Number.isFinite(factor)) {
        throw new Error(
            "O meio de transporte informado é inválido."
        );
    }

    return Math.round(distance * factor * 100) / 100;
}
```

---

## 🗺️ Melhorias futuras

O projeto poderá evoluir com:

* integração com API de mapas;
* cálculo automático de rotas;
* seleção do tipo de combustível;
* cadastro do modelo do veículo;
* quantidade de passageiros;
* emissões por pessoa;
* histórico de viagens;
* gráficos;
* exportação de relatórios;
* armazenamento local;
* modo escuro;
* testes unitários;
* testes de interface;
* Progressive Web App;
* publicação no GitHub Pages;
* documentação das fontes;
* fatores de emissão atualizáveis.

---

## 🧪 Testes recomendados

| Cenário                 | Resultado esperado      |
| ----------------------- | ----------------------- |
| Distância positiva      | Emissão calculada       |
| Distância zero          | Erro de validação       |
| Distância negativa      | Erro de validação       |
| Transporte inválido     | Erro de validação       |
| Bicicleta               | Emissão igual a zero    |
| Rota cadastrada         | Distância automática    |
| Rota desconhecida       | Entrada manual liberada |
| Origem igual ao destino | Solicitar correção      |

---

## 📚 Aprendizados desenvolvidos

Durante o projeto foram praticados:

* HTML semântico;
* formulários;
* acessibilidade;
* CSS responsivo;
* metodologia BEM;
* manipulação do DOM;
* eventos;
* objetos JavaScript;
* modularização;
* cálculos;
* arrays;
* ordenação;
* validação;
* modelagem de dados;
* sustentabilidade aplicada à tecnologia.

---

## 🎓 Contexto educacional

Projeto desenvolvido durante estudos e atividades relacionadas a desenvolvimento web, sustentabilidade e uso do GitHub Copilot.

A aplicação possui finalidade educacional e demonstra a construção de uma calculadora ambiental utilizando tecnologias frontend.

---

## 👨‍💻 Autor

Desenvolvido por **Ernesto — ONestoDev**.

[![GitHub](https://img.shields.io/badge/GitHub-ONestoDev-181717?style=for-the-badge\&logo=github)](https://github.com/ONestoDev)

---

## 📄 Licença

Este projeto ainda não possui uma licença definida.

Para permitir reutilização e contribuição de forma clara, adicione um arquivo `LICENSE`, como a licença MIT.
