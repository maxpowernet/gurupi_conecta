# 🏙️ Conecta Gurupi

> Laboratório urbano digital que aproxima poder público, universidades e empresas para resolver problemas da cidade.

🔗 **No ar:** https://gurupi-conecta.vercel.app

O Conecta parte de uma ideia simples: a prefeitura publica os desafios da cidade, os estudantes propõem soluções e as empresas apoiam as melhores. Cada público tem o seu portal, e um painel mostra os indicadores de Gurupi. É um protótipo navegável, com **dados de demonstração**.

## 📸 Telas

> Prints feitos com o projeto rodando localmente. Os números são de demonstração.

**Página inicial**

![Página inicial](docs/screenshots/01-inicio.png)

<table>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/02-poder-publico.png" alt="Portal do Poder Público: desafios e demandas da cidade"><br><sub>Portal do Poder Público: desafios e demandas da cidade</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/03-academico.png" alt="Portal do Observatório Acadêmico: demandas e envio de soluções"><br><sub>Portal do Observatório Acadêmico: demandas e envio de soluções</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/screenshots/04-empresarial.png" alt="Portal do Hub Empresarial: patrocínio e talentos"><br><sub>Portal do Hub Empresarial: patrocínio e talentos</sub></td>
<td width="50%" valign="top"><img src="docs/screenshots/05-gurupi-inteligente.png" alt="Gurupi Inteligente: painel de indicadores"><br><sub>Gurupi Inteligente: painel de indicadores</sub></td>
</tr>
</table>

<table>
<tr>
<td align="center" valign="top"><img src="docs/screenshots/06-celular.png" alt="No celular" width="210"><br><sub>No celular</sub></td>
</tr>
</table>

## ✨ Funcionalidades

- **Poder Público:** publica desafios, acompanha indicadores e consulta o mapa de dados.
- **Observatório Acadêmico:** filtra demandas por tipo e área e envia TCCs, projetos e pesquisas.
- **Hub Empresarial:** avalia projetos, patrocina ideias e encontra talentos.
- **Gurupi Inteligente:** indicadores de educação, saúde e segurança, com modo escuro.

## 🛠️ Tecnologias

| Camada | Tecnologia |
|---|---|
| Interface | React 19, Tailwind CSS |
| Animações | Framer Motion |
| Rotas | React Router 7 |
| Base | Create React App |

## 🚀 Como rodar

Pré-requisito: Node.js 18 ou superior.

```bash
git clone https://github.com/maxpowernet/gurupi_conecta.git
cd gurupi_conecta
npm install
npm start
```

A página abre em `http://localhost:3000`.

| Comando | O que faz |
|---|---|
| `npm start` | Servidor de desenvolvimento |
| `npm run build` | Versão de produção na pasta `build/` |
| `npm test` | Testes |

## 🗄️ Dados

Não usa banco de dados. As informações são exemplos escritos no próprio código.

## 📁 Estrutura

```text
gurupi_conecta/src/
├── pages/            portais e painel Gurupi Inteligente
├── components/
│   ├── portal/       poder público
│   ├── academico/
│   └── empresarial/
└── assets/
```

## 🔗 Projetos relacionados

- [`gurupi-digi-hub`](https://github.com/maxpowernet/gurupi-digi-hub): cópia deste projeto, com o mesmo código.

## 👤 Autor

Desenvolvido por **[Max Eldon](https://github.com/maxpowernet)**.
