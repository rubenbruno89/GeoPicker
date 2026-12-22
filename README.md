# 📍 GeoPicker — Sistema de Geolocalização

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![License](https://img.shields.io/badge/Licen%C3%A7a-MIT-blue?style=for-the-badge)

Sistema web simples, moderno e responsivo para **seleção e captura de coordenadas geográficas (Latitude e Longitude)**. Desenvolvido em **arquivo HTML único**, sem necessidade de servidor, build ou chave de API.

Ideal para obter coordenadas rapidamente e integrá-las em ERPs, cadastros de clientes, sistemas de entregas, formulários ou bancos de dados.

---

## 🖼️ Prévia

<!-- Substitua o link abaixo por um print da sua aplicação -->
![Preview do GeoPicker](./preview.png)

---

## ✨ Funcionalidades

- **Seleção interativa no mapa:** clique em qualquer ponto para capturar Latitude e Longitude com 6 casas decimais de precisão.
- **Ajuste fino com pino arrastável:** mova o marcador vermelho para posicionar exatamente no local desejado.
- **4 camadas de visualização:** alterne em tempo real entre **Mapa**, **Satélite**, **Híbrido** (satélite + nomes de ruas/locais) e **Terreno**.
- **Busca por endereço:** pesquise ruas, cidades ou pontos de referência (via Nominatim / OpenStreetMap).
- **Geocodificação reversa:** exibe automaticamente o endereço correspondente ao ponto clicado.
- **Edição manual:** digite ou cole coordenadas diretamente nos campos para centralizar o mapa.
- **Minha Localização (GPS):** utiliza a API de geolocalização do navegador para encontrar sua posição atual.
- **Copiar com 1 clique:** copia `latitude, longitude` direto para a área de transferência.
- **Atalho para Google Maps:** abre o ponto selecionado diretamente no Google Maps em uma nova aba.
- **Zero configuração:** funciona abrindo o arquivo diretamente no navegador, sem chaves de API.

---

## 🛠️ Tecnologias Utilizadas

- **[HTML5](https://developer.mozilla.org/pt-BR/docs/Web/HTML)** & **JavaScript (ES6+)**
- **[Tailwind CSS](https://tailwindcss.com/)** (via CDN) — interface moderna e responsiva
- **[Leaflet.js](https://leafletjs.com/)** — biblioteca open source para mapas interativos
- **[Esri ArcGIS MapServer](https://www.esri.com/)** — camadas de mapa (Ruas, Satélite, Híbrido e Terreno)
- **[Nominatim (OpenStreetMap)](https://nominatim.org/)** — busca de endereços e geocodificação reversa
- **[Font Awesome](https://fontawesome.com/)** — ícones

---

## 🚀 Como Usar

Como o projeto roda em um único arquivo HTML, você não precisa instalar nada.

### Opção 1: Executar localmente
1. Clone o repositório ou baixe o arquivo HTML:
   ```bash
   git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
   ```
2. Abra o arquivo `index.html` (ou `geolocalizacao.html`) diretamente no seu navegador favorito.

### Opção 2: Publicar grátis no GitHub Pages
1. Suba o arquivo renomeado como `index.html` para o seu repositório.
2. Vá em **Settings > Pages**.
3. Em **Branch**, selecione `main` e clique em **Save**.
4. Em poucos instantes seu sistema estará no ar com **HTTPS**!

> ⚠️ **Nota sobre o botão "Minha Localização":** navegadores modernos exigem **HTTPS** ou `localhost` para liberar o acesso ao GPS. Ao abrir via arquivo local (`file://`), alguns navegadores podem bloquear essa função — hospedar no GitHub Pages ou usar a extensão *Live Server* resolve isso automaticamente.

---

## ⚙️ Personalização

Para alterar a localização inicial do mapa (padrão: São Paulo - SP), edite as duas linhas abaixo no bloco `<script>` do arquivo HTML:

```javascript
// Configuração inicial
const initialLat = -23.55052;
const initialLng = -46.633308;
```

---

## 📌 Observações e Créditos

- Os dados de busca e endereços são fornecidos pelo **Nominatim / OpenStreetMap**. Evite disparar requisições em massa para respeitar a [política de uso gratuito](https://operations.osmfoundation.org/policies/nominatim/).
- As imagens de mapa são fornecidas pelos servidores públicos da **Esri / ArcGIS** com atribuição mantida no rodapé do mapa.

---

## 📄 Licença

Este projeto está sob a licença **MIT**. Sinta-se à vontade para usar, modificar e integrar ao seu sistema.

---

Feito com 💙 para facilitar o dia a dia com geolocalização.
