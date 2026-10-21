<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=175&color=0:0F172A,55:164E63,100:0891B2&text=Consulta%20de%20CEP&fontColor=FFFFFF&fontSize=34&fontAlignY=38&desc=Integra%C3%A7%C3%A3o%20com%20ViaCEP&descAlignY=61&descSize=15" alt="Capa do projeto Consulta de CEP" width="100%" />

![Tecnologias](https://img.shields.io/badge/Java%2017%20e%20Gson-0F172A?style=flat-square) ![Idioma](https://img.shields.io/badge/documentação-pt--BR-0891B2?style=flat-square) ![Tipo](https://img.shields.io/badge/projeto-de%20estudo-334155?style=flat-square)

</div>

# Consulta de CEP com Java

Aplicação de console que consulta um CEP na API ViaCEP, exibe o endereço retornado e grava os dados em um arquivo JSON com o nome do CEP.

## Fluxo da aplicação

1. Solicita um CEP no terminal;
2. Faz uma requisição HTTP para o ViaCEP;
3. Converte a resposta JSON em um record Java;
4. Exibe os dados do endereço;
5. Salva o resultado em um arquivo como `01001-000.json`.

É necessária conexão com a internet para consultar a API.

## Tecnologias e conceitos

- Java 17 ou superior;
- `HttpClient` da biblioteca padrão do Java;
- Gson 2.10.1 para ler e escrever JSON;
- Records, exceções e gravação de arquivos.

## Como configurar e executar no IntelliJ IDEA

O projeto não usa Maven ou Gradle. O arquivo `desafios.iml` referencia o Gson em `Downloads/gson-2.10.1.jar` no diretório do usuário; esse caminho é específico da máquina e pode precisar de ajuste.

1. Instale o JDK 17 ou superior e abra o repositório no IntelliJ IDEA.
2. Baixe o arquivo `gson-2.10.1.jar` (versão 2.10.1) do Gson.
3. No IntelliJ, abra **File → Project Structure → Modules → Dependencies**.
4. Clique em **+ → JARs or Directories**, selecione o arquivo Gson baixado e confirme.
5. Marque `src` como **Sources Root**, se ainda não estiver reconhecido.
6. Abra `src/Principal.java` e execute a classe `Principal`.

Após informar um CEP, o programa imprime o endereço e cria o arquivo JSON no diretório de trabalho configurado pela IDE.

## Estrutura

```text
.
├── src/
│   ├── ConsultaCep.java
│   ├── Endereco.java
│   ├── GeradorDeArquivo.java
│   └── Principal.java
├── 01001-000.json
└── desafios.iml
```

- `Principal.java`: recebe o CEP e coordena a consulta e a gravação;
- `ConsultaCep.java`: envia a requisição ao ViaCEP;
- `Endereco.java`: representa os dados de endereço retornados;
- `GeradorDeArquivo.java`: serializa o endereço em JSON.

## Observações

- O arquivo JSON é criado no diretório de trabalho da execução; o exemplo acima está versionado como amostra.
- Um CEP inexistente ou uma falha de conexão pode impedir a consulta.

Projeto desenvolvido para praticar consumo de API, JSON e arquivos em Java.
