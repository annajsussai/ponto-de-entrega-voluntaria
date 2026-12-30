<div align="center">
  <img src="./images/logo.png" width="120" height="120" alt="Logo Prefeitura de Itanhaém">
  <h1>Mapa dos Pontos de Entrega Voluntária</h1>
  <p><strong>Prefeitura de Itanhaém • Secretaria de Defesa do Meio Ambiente e Bem-Estar Animal</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/status-ativo-green?style=flat-square" alt="Status">
  <img src="https://img.shields.io/badge/HTML5-e34f26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572b6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-f7df1e?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/Leaflet-199900?style=flat-square&logo=leaflet&logoColor=white" alt="Leaflet">
  <img src="https://img.shields.io/badge/Ano-2026-6f42c1?style=flat-square" alt="Ano 2026">
</div>

<div align="center">
  <p><a href="https://logistica-reversa-itanhaem.netlify.app"><strong>🔗 Acesse o projeto</strong></a></p>
</div>

## 🐱‍💻 Resumo

O **Mapa dos Pontos de Entrega Voluntária (PEV)** é um sistema web de apoio à **logística reversa** em Itanhaém (SP). Direto no navegador, é possível **localizar os pontos de coleta**, ver **quais materiais cada local aceita** e **traçar a rota** até eles.

<div align="center">
  <img src="./images/mapa_e_acessibilidade.png" alt="Mapa interativo e recursos de acessibilidade" width="100%">
</div>

<p align="center"><em>Mapa interativo e recursos de acessibilidade.</em></p>

### Motivação

Materiais que não devem ser descartados no lixo comum precisam de um destino adequado. O projeto reúne em um mapa interativo os locais de entrega, para que a população saiba onde e como fazer o descarte.

## 📃 Funcionalidades

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Funcionalidade</th><th width="70%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Mapa Interativo</strong></td><td>Pontos marcados com pinos coloridos, agrupados por tipo de resíduo.</td></tr>
      <tr><td><strong>Detalhes do Ponto</strong></td><td>Endereço, itens aceitos e botão <code>Como chegar</code>, integrado ao Google Maps.</td></tr>
      <tr><td><strong>Filtros</strong></td><td>Busca combinada por material e bairro, com opção para redefinir.</td></tr>
      <tr><td><strong>Tabela de Categorias</strong></td><td>Guia que indica quais materiais pertencem a cada grupo de descarte.</td></tr>
      <tr><td><strong>Acessibilidade</strong></td><td>Ajuste de fonte (<code>A−</code> / <code>A+</code>), alto contraste, síntese de voz (TTS), VLibras (em desktops) e fonte Atkinson Hyperlegible.</td></tr>
    </tbody>
  </table>
</div>

## Telas do Sistema

<div align="center">
  <table>
    <tr>
      <td align="center" width="50%">
        <strong>Filtro de Medicamentos</strong><br>
        <img src="./images/filtro_medicamentos.png" width="100%" alt="Filtro de pontos que recebem medicamentos"><br>
        <em>Exemplo de busca por tipo de material</em>
      </td>
      <td align="center" width="50%">
        <strong>Categorias</strong><br>
        <img src="./images/categorias.png" width="100%" alt="Categorias de materiais para descarte"><br>
        <em>Materiais de cada grupo de descarte</em>
      </td>
    </tr>
  </table>
</div>

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Tecnologia</th><th width="70%">Uso</th></tr>
    </thead>
    <tbody>
      <tr><td>HTML5</td><td>Estrutura e marcação semântica das páginas.</td></tr>
      <tr><td>CSS3</td><td>Estilização responsiva e modo de alto contraste.</td></tr>
      <tr><td>JavaScript (Vanilla)</td><td>Lógica da aplicação, manipulação do mapa e persistência das preferências de acessibilidade.</td></tr>
      <tr><td>Leaflet</td><td>Mapa interativo e exibição das coordenadas.</td></tr>
      <tr><td>OpenStreetMap / Esri</td><td>Mapas base.</td></tr>
      <tr><td>Nominatim / ArcGIS / Photon</td><td>Geocodificação (conversão de endereços em coordenadas).</td></tr>
      <tr><td>VLibras</td><td>Tradução automática para Libras, ferramenta do governo federal.</td></tr>
    </tbody>
  </table>
</div>

## Interface

- **Layout adaptável:** compatível com celulares, tablets e computadores.
- **Navegação simples:** interface direta, com atualização visual rápida do mapa.
- **Acessibilidade integrada:** recursos de leitura, contraste e tradução em Libras.

## Como Utilizar

1. Acesse o [Mapa dos Pontos de Entrega Voluntária](https://logistica-reversa-itanhaem.netlify.app).
2. Filtre por material ou bairro.
3. Selecione um ponto no mapa para ver os detalhes.
4. Clique em **Como chegar** para traçar a rota.

> **Saiba mais:** consulte a página oficial de [Logística Reversa da Prefeitura de Itanhaém](https://www.itanhaem.sp.gov.br/secretaria-de-defesa-do-meio-ambiente-e-bem-estar-animal/logistica-reversa/).

---

<p align="center"><em>Projeto desenvolvido para a Secretaria de Defesa do Meio Ambiente e Bem-Estar Animal de Itanhaém - SP (2026).</em></p>
