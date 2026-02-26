# 📦 Consulta de CEP com Java

Projeto desenvolvido em Java com o objetivo de consumir uma API externa, manipular dados em JSON e gerar um arquivo local com as informações obtidas.

## 🚀 Objetivo

Criar uma aplicação que:

- Recebe um CEP digitado pelo usuário
- Consome a API pública ViaCEP
- Converte a resposta JSON em um objeto Java
- Exibe os dados do endereço no console
- Gera um arquivo `.json` com as informações
- Trata possíveis erros durante a execução

---

## 🛠 Tecnologias Utilizadas

- Java 17+
- HttpClient (java.net.http)
- Gson
- API ViaCEP

---

## 📚 Conceitos Aplicados

- Consumo de API REST
- Requisições HTTP com HttpClient
- Desserialização de JSON com Gson
- Serialização de objetos para JSON
- Uso de `record`
- Tratamento de exceções (`try/catch`)
- Escrita de arquivos com FileWriter
- Separação de responsabilidades (boas práticas de POO)

---

## 📂 Estrutura do Projeto

- `Principal` → Responsável pela interação com o usuário
- `ConsultaCep` → Realiza a requisição HTTP à API
- `Endereco` → Record que representa os dados do endereço
- `GeradorDeArquivo` → Responsável por gerar o arquivo JSON

---

## ▶ Como Executar

1. Clone o repositório
2. Adicione a dependência do Gson ao projeto
3. Execute a classe `Principal`
4. Digite um CEP válido
5. O arquivo `.json` será gerado na raiz do projeto

---

## 💡 Aprendizados

Este desafio consolidou conhecimentos em integração com APIs externas, manipulação de JSON, tratamento de erros e organização de código em Java.

---

Desenvolvido por Elito 🚀
