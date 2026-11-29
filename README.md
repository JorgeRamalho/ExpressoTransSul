# ExpressoTransSul

Portal para consultar passagens de ônibus, horários e embarques no Sul do Brasil.

🌐 **Site:** [https://expressotranssul.vercel.app/](https://expressotranssul.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/ExpressoTransSul](https://github.com/JorgeRamalho/ExpressoTransSul)

## Sobre

O ExpressoTransSul reúne, em um só site, a busca de passagens entre cidades do Rio Grande do Sul, de Santa Catarina e do Paraná. O passageiro compara linhas regulares e a Linha Direta, vê preço e duração, escolhe assento e acompanha o embarque nos terminais. O cadastro confere CPF e CEP e guarda a conta numa API local.

## Funcionalidades

- Busca de passagens e horários por origem, destino, data e número de passageiros, em viagem de ida ou de ida e volta
- Resultados com preço, duração e tipo de poltrona (convencional, semi-leito e leito), com filtro entre linha regular e Linha Direta
- Reserva de assento no mapa do ônibus, com confirmação na própria tela
- Painel de embarques por terminal, com situação de embarque, chegada, atraso, cancelamento ou confirmação
- Promoções com cupom para copiar, inclusive o cupom da primeira viagem
- Cadastro de passageiro com validação de CPF, consulta de CEP (ViaCEP e BrasilAPI) e entrada na área do cliente
- Páginas de 18 companhias, terminais rodoviários, destinos e sugestões de viagem no Sul
- Página do aplicativo com os mesmos fluxos do portal: passagens, reservas, horários, embarques e promoções

## Tecnologias

- HTML, CSS e JavaScript
- React e TypeScript
- Vite e React Router
- Node.js e Express
- Lucide React

## Como executar

É preciso ter o Node.js instalado.

```bash
git clone https://github.com/JorgeRamalho/ExpressoTransSul.git
cd ExpressoTransSul
npm install
npm run dev:full
```

O site abre em `http://127.0.0.1:5173` e a API local em `http://127.0.0.1:3001`.

Para abrir só a interface, sem a API de cadastro e login, use `npm run dev`.

## Estrutura do projeto

Há material extra na pasta [`docs/`](docs/).

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Entrada do site |
| `src/` | Interface em React e TypeScript |
| `server/` | API em Node.js (cadastro, login, CPF e CEP) |
| `public/` | Imagens e arquivos estáticos |
| `docs/` | Documentação extra |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
