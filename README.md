# 🍔 Soft Burger – Cardápio Online

Cardápio online de hamburgueria com carrinho de compras e envio do pedido pelo WhatsApp. Feito com HTML, **Tailwind CSS** e JavaScript puro.

🔗 **Acesse:** [hamburgueria-wine.vercel.app](https://hamburgueria-wine.vercel.app)

## 📸 Telas

| Computador | Celular |
|---|---|
| ![Cardápio no computador](docs/cardapio.png) | ![Cardápio no celular](docs/celular.png) |

## ✨ Funcionalidades

- Cardápio de hambúrgueres e bebidas com foto, descrição e preço
- **Carrinho** em janela modal: adicionar itens, somar quantidades, remover e ver o total
- Validação do endereço de entrega antes de finalizar
- **Horário de funcionamento**: o selo do horário fica verde quando a loja está aberta (18h às 22h) e vermelho quando está fechada, e pedidos fora do horário são bloqueados com um aviso (Toastify)
- **Pedido pelo WhatsApp**: monta a mensagem com os itens, quantidades e endereço e abre a conversa
- Layout responsivo, do celular ao computador

## ▶️ Como rodar

Abra o `index.html` no navegador. Para recompilar o CSS do Tailwind:

```bash
npm install
npx tailwindcss -i ./styles/style.css -o ./styles/output.css --watch
```

## 🛠️ Tecnologias

HTML · Tailwind CSS · JavaScript · Toastify · Vercel
