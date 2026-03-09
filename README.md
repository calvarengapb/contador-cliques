# contador-de-cliques

Projeto de contador de cliques desenvolvido com React, como parte do Desafio do Projeto de Certificação 1 da Trilha 3 do curso DEVStart do SENAI.

Este projeto implementa um contador visual simples que exibe um rótulo "Contador", o número contado e um botão "Clique Aqui".

## Pré-requisitos

- **Node.js** (versão 14 ou superior)
- **npm** (gerenciador de pacotes do Node.js)

## Instruções de Uso

1. Clone este repositório:
   ```bash
   git clone https://github.com/calvarengapb/contador-cliques.git
   ```

2. Navegue até o diretório do projeto:
   ```bash
   cd contador-cliques
   ```

3. Instale as dependências:
   ```bash
   npm install
   ```

4. Inicie o servidor de desenvolvimento:
   ```bash
   npm start
   ```

5. Abra o navegador e acesse `http://localhost:3000` (ou a porta que for exibida)

## Funcionalidade

O contador utiliza React com estado:

- Exibe um rótulo com o texto "Contador"
- Mostra o número atual contado
- Possui um botão "Clique Aqui" que incrementa o contador a cada pressionamento

## Funcionamento

O componente `Contador` utiliza o hook `useState` para gerenciar o estado do contador.

## Autor

Desenvolvido por Carlos Augusto Alvarenga Aparecido para o curso DEVStart SENAI

## Licença

Este projeto é desenvolvido como parte do curso DEVStart SENAI e está licenciado sob a [Apache 2.0](LICENSE).
