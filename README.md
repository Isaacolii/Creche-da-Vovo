# Creche da Vovó

Landing page de um projeto social de Barbalha (CE) que acolhe idosos e apoia pessoas em tratamento contra o câncer.

## Sobre

O site apresenta o trabalho voluntário do projeto e convida pessoas, empresas, paróquias e escolas a apoiar. Seções da página:

| Seção | Conteúdo |
|---|---|
| Início | Apresentação do projeto |
| Sobre | História e propósito da Creche da Vovó |
| Oficinas | Artesanato, colagem, ímãs com material reciclado e outras atividades de convivência |
| Atividades | Visitas mensais à oncologia, acompanhamento domiciliar e distribuição de cestas básicas e fraldas |
| Como apoiar | Doações de material e apoio às famílias em tratamento |
| Contato | Formas de contato e botão flutuante de WhatsApp |

## Tecnologias

Next.js · React · TypeScript · Tailwind CSS · shadcn/ui · Framer Motion · Lucide

## Como executar

```bash
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000).

## Estrutura

```
app/
  page.tsx                 página única, montada por seções
  components/landing/      Header, Hero, Sobre, Oficinas, Atividades, Como apoiar, Contato, Rodapé, WhatsApp
  components/ui/           botão e animação de entrada
public/images/             fotos das atividades do projeto
```

## Autor

Isaac Oliveira — [github.com/Isaacolii](https://github.com/Isaacolii)
