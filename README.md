# Ferraz PDV

Frente de caixa (PDV) web feita com React, TypeScript e Vite. **O catálogo é de demonstração** (`src/data/products.ts`); não há integração com backend. O histórico de vendas fica no `localStorage` do navegador.

## Funcionalidades (v2 — redesign)
Cabeçalho com status do caixa (abrir/fechar), operador e relógio; catálogo com ícones por categoria; carrinho com desconto em % ou R$ (nunca negativo); checkout com resumo e proteção contra clique duplo; toasts; histórico com indicadores, filtros, ordenação, paginação e detalhes; carrinho em painel deslizante no mobile.

**Cadastro manual:** rota `/produtos` para criar produtos (nome, categoria, preço, estoque) com validação e nome único; ficam no `localStorage` e aparecem no caixa. Podem ser removidos; os produtos de demonstração não.

**Contas:** tela de login/cadastro; senha guardada só como hash PBKDF2-SHA256 com salt; vendas, produtos e estado do caixa separados por usuário (`ferraz-pdv:<userId>:*`); dados da versão sem login são migrados para a primeira conta criada. **Atenção:** a autenticação é local (sem servidor) e serve para demonstração; não protege dados contra quem tem acesso ao navegador.

## Funcionalidades base
- Catálogo com busca (F2) e filtro por categoria
- Carrinho: adicionar, alterar quantidade, remover, cancelar venda
- Controle de estoque (quantidade nunca passa do disponível)
- Desconto percentual
- Pagamento em dinheiro (com troco), cartão e Pix, com validação
- Atalho F4 para finalizar; Esc fecha o pagamento
- Histórico de vendas persistido (rota `/vendas`)
- Estados de carregamento, erro (com nova tentativa) e vazio
- Acessibilidade: rótulos, foco visível, `role="dialog"`, `aria-live`, `prefers-reduced-motion`
- Layout responsivo (carrinho abaixo dos produtos em telas estreitas)

## Como executar
```bash
npm install
npm run dev      # http://localhost:5173
npm test         # Vitest + React Testing Library
npm run build    # checagem de tipos + build de produção
```

## Estrutura
```
src/
  App.tsx             carga de produtos, rotas, vendas
  pages/              PdvPage (caixa), SalesPage (histórico)
  components/         ProductGrid, Cart, CheckoutDialog
  lib/                cart (reducer), format (moeda), storage
  data/products.ts    catálogo de demonstração
```

## Publicar no GitHub
```bash
git init && git add . && git commit -m "feat: Ferraz PDV"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/ferraz-pdv.git
git push -u origin main
```

## Limitações conhecidas
Sem backend, autenticação, impressão de cupom ou integração fiscal/TEF. Estoque é derivado do histórico local.
