# 📱 Página de Venda - iPhone 13 Pro

Uma página moderna e interativa de apresentação e venda do iPhone 13 Pro, inspirada no design da Apple.

## 🎯 Sobre o Projeto

Este projeto é uma landed page responsiva e funcional para a apresentação do iPhone 13 Pro. A página inclui navegação estilizada, seleção de cores/modelos com transição suave de imagens e seções informativas sobre o produto.

## ✨ Características

- ✅ Design responsivo e moderno
- ✅ Seletor interativo de cores/modelos do iPhone
- ✅ Transições suaves entre imagens
- ✅ Navegação estilo Apple
- ✅ Faixa promocional com informações de pagamento
- ✅ Interface limpa e intuitiva
- ✅ Código clean e bem organizado

## 📁 Estrutura do Projeto

```
Pagina-Venda-Iphone/
├── index.html           # Página principal HTML
├── readme.md            # Este arquivo
├── img/                 # Pasta com imagens
│   ├── Apple-logo.png
│   ├── logo_apple.svg
│   └── iphone_*.jpg
├── styles/
│   └── styles.css       # Estilos CSS
└── scripits/
    └── index.js         # JavaScript para interatividade
```

## 🛠️ Tecnologias Utilizadas

- **HTML5** - Estrutura semântica
- **CSS3** - Estilos e animações
- **JavaScript (Vanilla)** - Interatividade e seleção de modelos

## 🎮 Como Usar

1. Clone ou baixe este repositório
2. Abra o arquivo `index.html` em seu navegador
3. Navegue pela página e clique nos seletores de cores para visualizar diferentes modelos
4. Use os links de navegação para explorar diferentes seções

### Funcionalidades Interativas

- **Seletor de Cores**: Clique nas opções de cores para trocar a imagem do iPhone
- **Navegação**: Menu superior com links para diferentes seções da Apple
- **Promoção**: Faixa destacada com informações de pagamento parcelado
- **Responsividade**: A página adapta-se a diferentes tamanhos de tela

## 📝 Detalhes da Implementação

### JavaScript

O arquivo `index.js` implementa a funcionalidade de seleção de cores:

- Detecta cliques nos botões de seleção
- Remove a classe 'selected' do botão anterior
- Adiciona a classe 'selected' ao novo botão
- Aplica efeito de transição na imagem
- Carrega a imagem correspondente ao modelo selecionado

### CSS

- Design inspirado na Apple Store
- Paleta de cores: tons cinzas e brancos
- Animações suaves com `transition`
- Grid/Flexbox para layout responsivo

## 🎨 Seções da Página

1. **Header** - Logo Apple e navegação principal
2. **Sub-menu** - Links específicos do iPhone 13 Pro
3. **Faixa Promocional** - Informações de oferta
4. **Conteúdo Principal** - Imagem do produto e seletor de cores
5. **Detalhes** - Informações técnicas e especificações

## 📱 Compatibilidade

- ✅ Chrome (versão recente)
- ✅ Firefox (versão recente)
- ✅ Safari (versão recente)
- ✅ Edge (versão recente)
- ✅ Dispositivos móveis

## 👨‍💻 Autor

Projeto desenvolvido como prática de desenvolvimento web front-end.

## 📄 Licença

Este projeto é de código aberto e pode ser utilizado livremente com fins educacionais.

---

**Nota:** As imagens especificadas (`iphone_*.jpg`) devem estar na pasta `img/` para que a funcionalidade de seleção de cores funcione corretamente.
